# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.
>
> **Bối cảnh nhóm:** PM / AI Builder là đầu mối hiện tại. Các vai trò nghiệp vụ, IT và bảo mật cần phối hợp với nhóm trước khi pilot.

- **Giai đoạn dự án:** Ý tưởng, chuẩn bị pilot có giám sát; chưa có tích hợp vận hành.
- **Kiến trúc:** **Kết hợp** — một đầu mối AI nhỏ giữ cách đánh giá, bảo mật và phiên bản dùng chung; người làm giải pháp phối hợp sát với vận hành để hiểu luồng yêu cầu. Phù hợp giai đoạn đầu vì cần thử nhanh nhưng không nên tách AI khỏi người dùng. Hạn chế cần quản lý: phụ thuộc một người và thiếu chuyên môn kiểm soát dữ liệu.
- **Loại team theo Team Topologies:** **Stream-aligned** — sở hữu luồng giá trị từ lúc nhận yêu cầu đến khi nhân viên xác nhận chuyển đúng bộ phận. Đầu ra là gợi ý phân loại có thể kiểm tra; team chịu trách nhiệm về chất lượng đánh giá, giám sát, đường lui thủ công và phản hồi, không chịu trách nhiệm tự quyết định xử lý yêu cầu.

## Sơ đồ và vai trò

```text
Trưởng phòng vận hành (thiếu trong nhóm; chủ quy trình / C)
                  │ xác nhận nhãn, luồng và tiêu chí
                  v
Tran Huu Tai (hiện có trong bài; PM + AI Builder)
        ├──> Bộ phân loại gợi ý ──> Nhân viên tiếp nhận (thiếu; kiểm tra / quyết định)
        └──> Đo lường, giám sát và đường lui thủ công
                  ^
                  │ rà soát trước khi dùng dữ liệu/tích hợp
Cán bộ bảo mật + IT (thiếu; tham vấn / phê duyệt theo thẩm quyền)
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / AI Builder | Có; Tai đang kiêm nhiệm | Cần có; giảm phụ thuộc một người bằng tài liệu và người dự phòng | Chốt phạm vi, dựng prototype, đánh giá và báo cáo |
| Chủ quy trình vận hành | Thiếu trong nhóm; cần stakeholder phối hợp | Cần có người đại diện thường xuyên | Xác nhận nhãn, ngoại lệ, người giám sát và tiêu chí nghiệp vụ |
| Nhân viên tiếp nhận / kiểm thử | Thiếu trong nhóm | Cần có 1–2 người dùng pilot và hướng dẫn sử dụng | Kiểm tra mọi gợi ý trong pilot, phản hồi lỗi và quyết định chuyển tuyến |
| Bảo mật / quyền riêng tư | Thiếu | Cần tham vấn trước pilot; duy trì rà soát khi mở rộng | Duyệt dữ liệu, quyền truy cập, lưu trữ và xử lý sự cố |
| Kỹ sư triển khai / dữ liệu | Thiếu | Cần có nếu pilot chứng minh giá trị và tiến tới tích hợp | Tự động hóa pipeline an toàn, logging và theo dõi chất lượng |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Điều phối viên triển khai / chuyên viên vận hành (trước pilot) | Hợp tác bán thời gian với đơn vị vận hành | Xác nhận quy trình và ngoại lệ trước khi viết tiêu chí; bảo đảm thiết kế bám sát luồng vận hành. |
| 2 | Chuyên viên bảo mật và quyền riêng tư (trước khi dùng dữ liệu) | Thuê ngoài hoặc nhờ bộ phận nội bộ rà soát | Rủi ro dữ liệu là điều kiện chặn pilot, nên cần rà soát trước khi nạp dữ liệu thật. |
| 3 | Kỹ sư dữ liệu / MLOps (khi mở rộng, trong 6 tháng) | Tự tuyển nếu pilot đạt, nếu không thuê ngoài theo phạm vi | Thiết lập phiên bản, logging, giám sát và đường lui đáng tin cậy; chưa cần tuyển toàn thời gian khi chưa chứng minh nhu cầu. |
