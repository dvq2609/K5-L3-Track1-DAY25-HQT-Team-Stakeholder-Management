# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.
>
> **Bối cảnh:** Trợ lý AI phân loại yêu cầu hỗ trợ cơ sở vật chất tại trường cao đẳng. Nhóm lập bản đồ stakeholder theo vai trò và mức ảnh hưởng/quan tâm; các bước tiếp theo sẽ xác nhận quyền hạn, thái độ và yêu cầu cụ thể với những người liên quan.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Giám đốc trung tâm dịch vụ (ủng hộ, ít tham gia hằng ngày); cán bộ phụ trách bảo mật (thận trọng, có quyền chặn dữ liệu). | **Quản lý chặt:** Trưởng phòng vận hành (Champion, quyết định nguồn lực pilot); trưởng nhóm IT (thận trọng, kiểm soát tích hợp). |
| **Ảnh hưởng thấp** | **Theo dõi:** Các khoa chưa tham gia pilot (trung lập; có thể được lợi khi mở rộng, có thể phải đổi quy trình). | **Thông tin đầy đủ:** Nhân viên tiếp nhận (Champion, dùng công cụ; giảm phân loại thủ công nhưng cần kiểm tra gợi ý); sinh viên gửi yêu cầu (trung lập; có thể được chuyển đúng nơi nhanh hơn nhưng chịu tác động nếu phân loại sai). |

## Đánh giá và chiến lược

Ghi ít nhất 6 người; xác định Top 2 Champion và Top 2 người thận trọng hoặc Blocker khi có, và hành động cụ thể cho những người quan trọng. Ghi rõ nhãn Champion hoặc thận trọng / Blocker; người không nằm trong bảng có thể ghi ngắn thái độ và được/mất cạnh tên trong ma trận.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Trưởng phòng vận hành · Champion 1 | Quản lý chặt · ủng hộ có điều kiện | Được: giảm chuyển nhầm; mất: phải bố trí người kiểm tra và xử lý ngoại lệ. | Gợi ý sai làm chậm việc hoặc tăng trách nhiệm nhân viên. | Cùng xác định 5–7 nhóm yêu cầu, luồng chuyển tuyến và trường hợp phải chuyển người; duyệt checklist pilot. | Trước khi lập bộ kiểm thử. |
| Giám đốc trung tâm dịch vụ · Champion 2 | Giữ hài lòng · ủng hộ có điều kiện | Được: có số liệu về tồn đọng; mất: chịu rủi ro danh tiếng nếu yêu cầu khẩn cấp bị bỏ sót. | Không có bằng chứng về lợi ích và cơ chế dừng. | Trình đề cương pilot có giới hạn, tiêu chí dừng và báo cáo tuần; xin quyền cho chạy shadow mode, chưa tự động xử lý. | Trước pilot. |
| Cán bộ phụ trách bảo mật · thận trọng 1 | Giữ hài lòng · thận trọng | Được: luồng dữ liệu được kiểm soát; mất: phải rà soát thêm quyền truy cập và lưu trữ. | Nội dung yêu cầu có thể chứa thông tin định danh hoặc nhạy cảm. | Gửi sơ đồ dữ liệu, quy tắc ẩn danh, thời hạn lưu và danh sách người truy cập; không nạp dữ liệu thật trước khi được duyệt. | Trước khi tạo bộ dữ liệu. |
| Trưởng nhóm IT · thận trọng 2 | Quản lý chặt · thận trọng | Được: quy trình tích hợp có kiểm soát; mất: phát sinh bảo trì và yêu cầu hỗ trợ. | Công cụ ngoài chuẩn, quyền truy cập quá rộng hoặc lỗi không có người xử lý. | Rà soát kiến trúc và phương án chạy thủ công dự phòng; ghi rõ phạm vi pilot không ghi trực tiếp vào hệ thống vận hành. | Trước thử nghiệm có người dùng. |
| Nhân viên tiếp nhận yêu cầu | Thông tin đầy đủ · Champion | Được: giảm thao tác phân loại; mất: phải sửa gợi ý sai và học quy trình mới. | AI có thể gán sai mức khẩn cấp hoặc tăng thao tác kiểm tra. | Mời 1–2 nhân viên tiếp nhận cùng rà bộ tình huống kiểm thử; cho phép sửa/không dùng gợi ý và thu phản hồi. | Trong tuần chuẩn bị pilot. |
| Sinh viên gửi yêu cầu | Thông tin đầy đủ · trung lập | Được: yêu cầu có thể đến đúng bộ phận sớm hơn; mất: chậm xử lý nếu gợi ý sai. | Không biết yêu cầu được dùng thế nào hoặc không có cách báo sai. | Hiển thị thông báo sử dụng dữ liệu, kênh phản hồi và cách yêu cầu người thật xem xét. | Trước pilot có người dùng. |
| Các khoa chưa tham gia | Theo dõi · trung lập | Được: có thể nhận quy trình tốt hơn nếu mở rộng; mất: có thể phải thích nghi với cách phân loại mới. | Bị mở rộng trước khi pilot chứng minh hiệu quả. | Gửi tóm tắt kết quả sau pilot; chưa yêu cầu thay đổi quy trình của họ. | Sau mỗi mốc đánh giá. |
