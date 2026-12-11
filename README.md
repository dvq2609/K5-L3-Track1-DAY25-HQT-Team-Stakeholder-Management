# Day 25 · Team & Stakeholder Management

**Lab K5 về quản lý stakeholder và tổ chức đội ngũ AI.** Nhóm sử dụng dự án của mình để xác định ai quyết định, ai dùng sản phẩm, ai chịu trách nhiệm khi AI gặp sự cố và team cần bổ sung vai trò nào.

> Nhóm commit **mọi file hoặc ảnh sản phẩm vào repo trên GitHub**, sau đó **mỗi cá nhân nộp link repo trên LMS**. Buổi này không yêu cầu trình bày. Quy cách từng bài có trong bảng bên dưới.

**Hình thức: bài nhóm.** Trưởng nhóm fork repo đề bài về GitHub và dùng fork đó cho cả nhóm. Điền đầy đủ thành viên và phần việc trong [TEAM.md](TEAM.md).

**Quy mô nhóm gợi ý** · Nếu lập nhóm mới, nên có **3–5 người**. Với 4 người, nhóm có thể chia đầu việc theo bốn checkpoint rồi cùng rà bài. Nếu đã có nhóm dự án, tiếp tục làm cùng nhóm đó. Đây là gợi ý tổ chức cho buổi lab.

## Mục tiêu

- Phân loại stakeholder theo mức ảnh hưởng và quan tâm, rồi chọn cách làm việc phù hợp với từng người quan trọng.
- Đề xuất một quyết định bằng pitch kết luận trước và phân rõ trách nhiệm bằng RACI.
- Chọn cấu trúc đội ngũ phù hợp với giai đoạn dự án và xếp thứ tự bổ sung ba vị trí.
- Dựa trên tình trạng và bằng chứng hiện có để chốt 2–3 việc cải thiện trong 30 ngày.

## Chuẩn bị dự án của nhóm

| Thông tin | Nhóm điền |
| --- | --- |
| Tên nhóm | TaiLab |
| Dự án và việc AI hỗ trợ | Trợ lý AI phân loại và đề xuất chuyển tuyến yêu cầu hỗ trợ cơ sở vật chất tại trường cao đẳng; nhân viên vẫn quyết định xử lý. |
| Người dùng trực tiếp và người có quyền quyết định | Nhân viên tiếp nhận yêu cầu; Trưởng phòng vận hành đề xuất pilot, Giám đốc trung tâm cho phép pilot và quyết định dùng chính thức. |
| Giai đoạn hiện tại | Ý tưởng / thiết kế pilot; chưa có hệ thống hoặc dữ liệu đo thực tế. |
| Vấn đề cần xử lý tiếp | Xác minh quyền dùng dữ liệu yêu cầu đã ẩn danh và đặt tiêu chí đạt trước khi chạy pilot có người giám sát. |
| Thành viên và đóng góp | [Thông tin nhóm](TEAM.md) |

> **Phạm vi dữ liệu:** Dự án đang ở giai đoạn ý tưởng/thiết kế pilot, chưa có kết quả vận hành. Các ngưỡng và chỉ số trong bài là tiêu chí đề xuất để nhóm kiểm chứng, không phải kết quả đã đo.

Ghi số liệu đã đo kèm nguồn hoặc bối cảnh đo. Với điều chưa xác minh, ghi rõ nội dung cần xác minh và cách thực hiện. Mở [hướng dẫn thực hành](docs/huong-dan-thuc-hanh.md) để làm từng bước và dùng [bài mẫu xuyên suốt](docs/vi-du-xuyen-suot.md) khi cần xem một đầu ra đã điền.

## Lịch thực hành và sản phẩm

Setup lúc **11:00 trưa, giờ Việt Nam (UTC+7)**. Bốn bài chính chạy từ 11:05 đến 12:35, sau đó có 10 phút tổng kết. [Xem lịch chi tiết từng bước](CHECKPOINTS.md)

| Mốc | Bài và cách làm | Sản phẩm nộp | Điểm |
| --- | --- | --- | ---: |
| 11:05–11:25 | [1. Stakeholder](report/team/01-stakeholder.md) · 5 phút cá nhân, 15 phút nhóm | 1 ảnh hoặc 1 trang gồm ma trận bốn nhóm và chiến lược cho người quan trọng | 20 |
| 11:25–11:55 | [2. Pitch + RACI](report/team/02-pitch-raci.md) · 15 phút nhóm, 5 phút cá nhân, 10 phút nhóm | Mối lo, pitch chính tối đa nửa trang, phản biện và câu trả lời, RACI 5–6 dòng | 25 |
| 11:55–12:15 | [3. Thiết kế AI team](report/team/03-ai-team.md) · 20 phút nhóm | 1 trang hoặc 1 slide gồm sơ đồ team và thứ tự bổ sung ba vị trí | 25 |
| 12:15–12:35 | [4. Team Health & Growth Plan](report/team/04-team-health-growth.md) · 15 phút nhóm, 5 phút viết | 1 trang gồm hiện trạng, 2–3 điều cần cải thiện và việc làm trong 30 ngày | 20 |
| Cả buổi | Tham gia và đóng góp, gồm bài tập nhỏ | Theo hoạt động trong buổi | 10 |
| | **Tổng** | | **100** |

## Làm theo thứ tự

1. **Lập bản đồ stakeholder.** Mỗi người liệt kê ít nhất sáu stakeholder. Nhóm thống nhất vị trí trong ma trận, thái độ và được/mất. Chọn hai Champion và hai người thận trọng hoặc Blocker nếu xác định được. Ghi mối lo, hành động và thời điểm cho từng người ưu tiên.
2. **Chốt một đề xuất và người chịu trách nhiệm.** Chọn một stakeholder chính rồi viết theo thứ tự kết luận → lý do → bằng chứng → việc cần quyết định. Chuẩn bị một câu trả lời phản biện. Mỗi người viết thêm một pitch ba câu cho stakeholder khác. RACI phải có dòng tạm dừng hệ thống và xin quyết định dùng chính thức, mỗi dòng đúng một A và ít nhất một R.
3. **Vẽ đội ngũ quanh nhu cầu dự án.** Chọn tập trung, nhúng hoặc kết hợp. Nêu riêng loại team theo Team Topologies và mục tiêu team sở hữu. Ghi vai trò đã có, vai trò còn thiếu ở hiện tại và trong sáu tháng. Với ba vị trí ưu tiên, ghi cách bổ sung và lý do xếp thứ tự.
4. **Lập kế hoạch Team Health.** Dựa trên tình trạng và bằng chứng hiện có để chọn một năng lực cần nâng cho một vai trò và một vị trí cần tuyển hoặc hỗ trợ. Chốt 2–3 việc trong 30 ngày.

## Tra cứu trong repo

| Cần làm gì | Mở ở đâu |
| --- | --- |
| Tra khái niệm, cách điền và câu hỏi tự kiểm | [Mục lục tài liệu](docs/README.md) |
| Xem bốn bài cùng áp dụng trên một tình huống | [Ví dụ agent tóm tắt báo cáo](docs/vi-du-xuyen-suot.md) |
| Canh thời gian từng bước | [CHECKPOINTS.md](CHECKPOINTS.md) |
| Ghi pitch cá nhân trong lúc làm | [Tai](report/working/TranHuuTai_2A202603944.md) · [Hiếu](report/working/NguyenNgocHieu_2A202603502.md) · [Quyến](report/working/DongVanQuyen_2A202603769.md) |
| Kiểm tra nguyên tắc, điểm và cách nộp | [RULES.md](RULES.md) · [RUBRIC.md](RUBRIC.md) · [SUBMISSION.md](SUBMISSION.md) |

## Nộp link GitHub trên LMS

Trưởng nhóm đặt tên fork theo mẫu `K5-<Level/Lop>-Track1-DAY25-<TenNhom>-Team-Stakeholder-Management`, rồi đẩy bài lên GitHub. **Mỗi cá nhân** tự dán link fork đó vào **Lab Submission của Day 25** trước **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**; key coach có thể gia hạn tối đa 48 giờ. [Mẫu link và hướng dẫn nộp](SUBMISSION.md#nộp-trên-github-và-lms)

## Trước khi gửi

- [x] Bài 1 có bốn ô ma trận và chiến lược với hành động cụ thể.
- [x] Bài 2 có mối lo, pitch vừa giới hạn, phản biện và hai dòng RACI bắt buộc.
- [x] Bài 3 có sơ đồ, khoảng trống vai trò và thứ tự ba vị trí.
- [x] Bài 4 có hiện trạng, các điểm cần cải thiện và kế hoạch 30 ngày gói trong một trang.
- [x] Mọi file hoặc ảnh sản phẩm đã nằm trong repo.
- [x] Đã điền đầy đủ TEAM.md và đẩy commit cuối.
- [x] Mỗi cá nhân đã tự nộp link fork của trưởng nhóm trên LMS trước hạn.
