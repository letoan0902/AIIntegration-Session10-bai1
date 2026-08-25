# Bài 1: Chọn phương án triển khai Langfuse cho hệ thống ngân hàng

Khi trợ lý ảo RikkeiPay xử lý hàng ngàn lượt hội thoại mỗi ngày, hệ thống giám sát LLM sẽ ghi lại toàn bộ các vết gọi, và bản thân dữ liệu vết đó chính là dữ liệu nhạy cảm: nội dung trao đổi của khách hàng, chi tiết giao dịch được nhắc đến trong từng câu trả lời. Vì vậy chọn kiến trúc lưu vết cho Langfuse không đơn thuần là chuyện hạ tầng, mà quyết định trực tiếp cả mức độ an toàn thông tin lẫn chi phí vận hành dài hạn. Sau khi cân nhắc ba phương án self-host bằng Docker, tôi chọn phương án B và trình bày lập luận dưới đây.

## 1. Bảng so sánh ba phương án

Ba phương án được đặt lên bàn cân: A chạy Langfuse tối giản chỉ với PostgreSQL để tiết kiệm RAM cho máy dev; B chạy đầy đủ PostgreSQL và ClickHouse trong một cụm Docker Compose; C cũng dùng Docker Compose nhưng trỏ PostgreSQL ra hạ tầng bên ngoài (AWS RDS hoặc server vật lý riêng) với kỳ vọng an toàn và dễ sao lưu hơn.

| Tiêu chí | A: chỉ PostgreSQL | B: PostgreSQL + ClickHouse | C: PostgreSQL external |
|---|---|---|---|
| Bảo mật dữ liệu | Dữ liệu nằm trọn trong nội bộ, nhưng trace và metadata dồn chung một database, khó phân tầng kiểm soát truy cập | Toàn bộ metadata lẫn trace đều trong hạ tầng tự chủ của ngân hàng, tách tầng rõ ràng, không dữ liệu nào rời hệ thống | Metadata được RDS bảo vệ, nhưng trace hội thoại nhạy cảm nhất vẫn ở container local; kênh nối ra ngoài mở thêm bề mặt tấn công |
| Chi phí và tài nguyên (CPU, RAM, storage) | Nhẹ nhất, bớt được 2-4 GB RAM; đổi lại storage phình nhanh vì Postgres không nén theo cột | Tốn thêm khoảng 2-4 GB RAM cho ClickHouse; bù lại nén cột mạnh và TTL giúp tiết kiệm storage khi trace lên hàng triệu dòng | Tài nguyên local tương đương B, cộng thêm hóa đơn RDS hằng tháng |
| Độ phức tạp triển khai | Trông đơn giản nhất nhưng bản Langfuse hiện hành không hỗ trợ, phải lùi về dòng v2 cũ | Một file docker-compose dựng trọn cụm; nâng cấp bằng cách pull image mới | Phức tạp nhất: mạng từ Docker ra database ngoài, secret, SSL, security group |
| Sao lưu và phục hồi | Chỉ phải dump một database, nhưng file dump phình nhanh, phục hồi chậm dần | Tự quản backup cả hai database theo lịch; dựng lại cụm nhanh từ image và volume | RDS tự động backup metadata, nhưng khối trace quan trọng nhất không được hưởng cơ chế nào tương tự |

## 2. Phương án được chọn: B

Lý do đầu tiên khiến tôi chọn B là nó khớp với chính kiến trúc mà Langfuse phiên bản hiện hành (v3) được thiết kế xoay quanh. Langfuse tách hai loại dữ liệu theo đúng bản chất của chúng: PostgreSQL giữ phần metadata giao dịch nhẹ như user, project, API key, prompt; còn ClickHouse, một OLAP database lưu trữ theo cột, đảm nhận khối telemetry đồ sộ. Với hàng ngàn lượt gọi mỗi ngày, RikkeiPay sẽ tích lũy hàng triệu span chỉ sau vài tháng; đến lúc đó những truy vấn thống kê như chi phí token theo ngày hay latency percentile chỉ có columnar store mới trả lời nổi trong mili giây, còn row-store sẽ phải quét bảng. Bản v3 thậm chí coi ClickHouse là thành phần bắt buộc, nên B cũng là phương án duy nhất chạy đúng dòng phiên bản đang được phát triển tiếp.

Về ràng buộc quan trọng nhất là an toàn thông tin khách hàng, B đáp ứng trọn vẹn: cả metadata lẫn trace đều nằm trong hạ tầng do ngân hàng tự chủ, không một byte hội thoại nào phải gửi ra cloud bên ngoài.

Về vận hành, một cụm Docker Compose khép kín cho phép dựng lại toàn bộ hệ thống rất nhanh khi gặp sự cố, còn nâng cấp phiên bản chỉ là thao tác pull image mới, nhờ đó downtime giữ được ở mức thấp. Cái giá phải trả là ClickHouse chiếm thêm khoảng 2-4 GB RAM, nhưng đổi lấy năng lực phân tích tức thời trên dữ liệu vết thì khoản đầu tư này xứng đáng. Chi phí lưu vết cũng nằm trong tầm kiểm soát: ClickHouse nén dữ liệu cột rất mạnh, đồng thời có thể đặt TTL để tự động xóa trace cũ theo đúng chính sách lưu trữ của ngân hàng.

Điểm cuối cùng là đường tiến hóa. Khi hệ thống lên production quy mô lớn, hướng phát triển đúng của B là chuyển cả PostgreSQL lẫn ClickHouse, kèm theo Redis và object storage, sang các dịch vụ managed. Đó là kiểu mở rộng đồng bộ và có kiểm soát, khác hẳn việc đưa ra ngoài nửa vời một tầng dữ liệu như phương án C.

## 3. Rủi ro của phương án A

Rào cản đầu tiên của A mang tính sống còn: bản Langfuse hiện hành không khởi động được nếu thiếu ClickHouse. Chỉ dòng v2 cũ mới cho phép chạy Postgres-only, mà dòng này đã ngừng nhận tính năng mới, nên chọn A đồng nghĩa với tự khóa mình vào một nhánh phần mềm đang dừng phát triển.

Giả sử vẫn chấp nhận chạy theo kiểu v2, vấn đề hiệu năng sẽ đến rất nhanh. Postgres là row-store, sinh ra cho các giao dịch đọc ghi nhỏ lẻ chứ không phải cho quét thống kê; khi bảng trace phình lên hàng chục triệu dòng, các dashboard tổng hợp phải quét bảng ngày càng chậm, và tệ hơn là kéo tụt luôn hiệu năng của phần metadata đang dùng chung database. Hệ thống giám sát khi đó tự nó trở thành điểm nghẽn.

A dùng cho laptop dev thì tạm chấp nhận được, nhưng đưa lên môi trường giám sát thật của ngân hàng thì là một khoản nợ kỹ thuật. Rủi ro lớn nhất nằm ở độ lệch cấu trúc giữa dev và prod: những gì kiểm thử trót lọt trên máy dev không phản ánh cách hệ thống vận hành thật, và lỗi chỉ chịu lộ diện khi đã ở production.

## 4. Rủi ro của phương án C

C nghe rất thuyết phục ở khía cạnh sao lưu, nhưng nhìn kỹ thì nó bảo vệ nhầm tầng dữ liệu. RDS chỉ ôm phần metadata nhẹ gồm vài bảng user, project, cấu hình; trong khi khối dữ liệu vừa nhạy cảm nhất vừa đồ sộ nhất, tức traces và spans chứa nội dung hội thoại giao dịch, vẫn nằm nguyên trong ClickHouse container local và không được hưởng bất kỳ cơ chế backup managed nào.

Đổi lại, C gánh thêm nhiều phức tạp: xuất hiện độ trễ và một điểm hỏng mạng mới giữa Docker network và database bên ngoài, secret phải quản lý cầu kỳ hơn, rồi security group và SSL cho kênh kết nối. Hóa đơn RDS cộng thêm hằng tháng trong khi vấn đề cốt lõi là bảo vệ dữ liệu vết vẫn bỏ ngỏ.

Rủi ro lớn nhất của C vì thế là cảm giác an toàn giả: đội vận hành tưởng mình đã có backup chuẩn doanh nghiệp, nhưng phần dữ liệu quan trọng nhất của hệ thống vẫn mong manh y như trước.

## 5. Kết luận

Với ba ràng buộc an toàn thông tin khách hàng, kiểm soát chi phí lưu vết và giảm downtime, phương án B với PostgreSQL cộng ClickHouse trong một cụm Docker Compose tự chủ là lựa chọn cân bằng và đúng kiến trúc nhất cho RikkeiPay lúc này. Từ bài toán này tôi rút ra hai nguyên tắc chung. Thứ nhất, chọn kiến trúc phải dựa trên loại dữ liệu và giai đoạn trưởng thành của hệ thống: đừng tối giản kiểu A khi dữ liệu đã mang tính analytics, cũng đừng managed hóa nửa vời kiểu C khi chưa đến giai đoạn cần. Thứ hai, sao lưu chỉ có ý nghĩa khi phủ đúng tầng dữ liệu quan trọng nhất; backup thứ dễ backup thay vì thứ cần backup chỉ tạo ra sự yên tâm giả tạo trước sự cố.
