# Bài 2 · Pitch kết luận trước và RACI

> **Tình trạng dự án:** Chưa có dữ liệu vận hành. Quy mô, thời lượng và ngưỡng dưới đây là đề xuất để kiểm chứng, không phải kết quả đã đạt.

## Stakeholder chính

- Người / vai trò: Giám đốc trung tâm dịch vụ sinh viên (stakeholder được đề nghị quyết định việc cho phép pilot).
- Mối lo chính: Gợi ý sai mức độ khẩn cấp hoặc chuyển nhầm có thể làm chậm yêu cầu và ảnh hưởng an toàn; chưa có số liệu chứng minh lợi ích.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Cho phép pilot 2 tuần ở chế độ shadow mode: AI chỉ gợi ý nhóm và nơi nhận, nhân viên tiếp nhận quyết định mọi lần chuyển; chưa tự động đóng hoặc xử lý yêu cầu.
- **Lý do:** Giới hạn này cho phép kiểm tra tính hữu ích mà không giao quyết định khẩn cấp cho AI; có thể dừng ngay và quay về quy trình thủ công.
- **Bằng chứng:** Chưa có số liệu thực tế. Trước pilot, đánh giá trên 50 yêu cầu lịch sử đã ẩn danh và được duyệt; trong pilot đo tỷ lệ khớp nhóm/chuyển tuyến với nhân viên, số lỗi nghiêm trọng, thời gian phân loại và tỷ lệ nhân viên bỏ qua gợi ý. Ngưỡng sơ bộ để thảo luận (chưa được stakeholder duyệt): khớp ít nhất 90%, không bỏ sót yêu cầu nghiêm trọng trong bộ kiểm thử và giảm ít nhất 20% trung vị thời gian phân loại; nếu không đạt thì không mở rộng.
- **Việc cần quyết định:** Giám đốc cho phép pilot giới hạn sau khi cán bộ bảo mật duyệt dữ liệu và Trưởng phòng vận hành xác nhận người giám sát, tiêu chí đạt/dừng. Chỉ xin quyết định dùng chính thức sau khi có kết quả và phê duyệt riêng.

**Phản biện có khả năng gặp:** Nếu AI gán yêu cầu rò rỉ điện hoặc sự cố an toàn thành yêu cầu thông thường thì sao?

**Câu trả lời:** Không cho AI tự chuyển yêu cầu trong pilot. Nhân viên vẫn xem mọi yêu cầu; các từ khóa/tình huống khẩn cấp được chuyển thẳng vào hàng chờ ưu tiên do người trực kiểm tra. Chạy trước bộ kiểm thử được vận hành định nghĩa; nếu bỏ sót trường hợp nghiêm trọng, dừng pilot, quay về quy trình thủ công và chỉ khởi động lại sau khi rà soát nguyên nhân.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi, tiêu chí đạt/dừng pilot | Tran Huu Tai (PM/AI Builder) | Tran Huu Tai | Trưởng phòng vận hành, bảo mật | Giám đốc trung tâm |
| Chuẩn bị và ẩn danh bộ kiểm thử | Tran Huu Tai | Tran Huu Tai | Cán bộ bảo mật, nhân viên tiếp nhận | Trưởng phòng vận hành |
| Đánh giá gợi ý và tổng hợp chỉ số pilot | Tran Huu Tai | Tran Huu Tai | Trưởng phòng vận hành, nhân viên tiếp nhận | Giám đốc trung tâm |
| Tạm dừng hệ thống khi có lỗi hoặc rủi ro | Tran Huu Tai | Tran Huu Tai | Trưởng phòng vận hành, IT/bảo mật | Giám đốc trung tâm, nhân viên tiếp nhận |
| Xin quyết định dùng chính thức | Tran Huu Tai (chuẩn bị hồ sơ) | Giám đốc trung tâm (chờ xác nhận thẩm quyền) | Trưởng phòng vận hành, IT/bảo mật | Nhân viên tiếp nhận, sinh viên tham gia pilot |

> RACI là phân công đề xuất cho giai đoạn chuẩn bị; cần xác nhận vai trò với stakeholder trước khi bắt đầu. “Dùng chính thức” cần quyết định riêng, không tự suy ra từ việc cho phép pilot.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/TranHuuTai_2A202603944.md).
