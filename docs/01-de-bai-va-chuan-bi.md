# Đề bài và chuẩn bị · K5 · L3 · Track 1 · Day26 · AI Adoption & Change Management

**Bài nhóm · 120 phút · mỗi nhóm nộp một repo.** Nhóm trưởng fork repo đề, nhóm cùng hoàn thành bài trên fork và ghi đầy đủ thành viên trong [TEAM.md](../TEAM.md). Nhóm trưởng đại diện nộp link; không cần viết ứng dụng AI để làm lab.

## Đề bài

Một nhóm có thể đã được cấp công cụ AI, thậm chí có nhiều lượt dùng, nhưng công việc vẫn diễn ra như cũ: nhân viên quay lại cách thủ công, kết quả AI phải kiểm tra lại quá nhiều, hoặc không ai chịu trách nhiệm khi AI sai. Chọn một tình huống thật mà nhóm hiểu được quy trình. Nhiệm vụ của bạn là tìm xem điểm nghẽn nằm ở đâu, thiết kế cách làm mới và nêu cách biết thay đổi đó có đáng tiếp tục hay không.

Không chọn bài chỉ vì công cụ nổi tiếng. Hãy chọn một công việc có điểm bắt đầu và kết thúc rõ, một nhóm người dùng cụ thể, và ít nhất một dấu hiệu bạn có thể quan sát hoặc đo. **Được kết luận “Dừng”** nếu rủi ro hoặc bằng chứng không ủng hộ việc tiếp tục. Không cần chứng minh mọi dự án AI đều nên mở rộng.

## Mục tiêu học tập

Sau lab, bạn có thể:

1. Phân biệt **triển khai** (đã cấp công cụ), **sử dụng** (đã có hoạt động) và **adoption** (thói quen làm việc mới có quy trình, trách nhiệm và kết quả đo được).
2. Kiểm tra năm vùng: sẵn sàng, workflow, con người, tin cậy và đo lường; phân biệt triệu chứng với 1–2 nguyên nhân gốc có bằng chứng.
3. Chọn công cụ phân tích phù hợp thay vì áp dụng mọi framework; mô tả workflow trước/sau và ranh giới giữa việc AI làm với quyết định người phải giữ lại.
4. Đặt mốc 30–60–90 ngày, xác định các ngưỡng đo và viết quyết định có hành động cụ thể.

## Chuẩn bị trước buổi

| Chuẩn bị | Cần mang đến lab | Chưa có thì làm gì |
|---|---|---|
| Một tình huống thật | Tên công cụ AI, vai trò người dùng, công việc đang bị vướng | Chọn một quy trình nhóm đang tham gia hoặc đã quan sát trực tiếp, thu hẹp còn một nhóm người dùng |
| Mô tả cách làm hiện tại | Tên bước, người làm, đầu vào/đầu ra, chỗ hay làm lại hoặc chuyển cấp | Hỏi người thực hiện xem một ca điển hình diễn ra thế nào; đánh dấu phần chưa quan sát |
| Dấu vết ban đầu | Một thống kê ẩn danh, ghi chú quan sát, phỏng vấn ngắn hoặc kết quả kiểm tra mẫu được phép dùng | Thiết kế một phép đo nhỏ và ghi giới hạn; không điền số tưởng tượng thay cho số thực |
| Công cụ làm bài | Trình soạn Markdown, bảng tính hoặc công cụ văn bản để nhóm cùng sửa | Có thể làm Markdown trên trình duyệt; không bắt buộc cài Python, có API key hoặc dùng dịch vụ trả phí |

### Phân vai để làm nhanh

- **Điều phối:** giữ phạm vi và giờ, chốt lúc nào đủ bằng chứng để chuyển bước.
- **Workflow:** dựng AS-IS và TO-BE, kiểm tra người nhận việc ở các điểm bàn giao.
- **Bằng chứng và QA:** kiểm khả năng dùng dữ liệu, đánh dấu phần đã đo hoặc chưa đo, hỏi ngược các nhận định thiếu căn cứ.
- **Đo lường và quyết định:** thống nhất mẫu số, ngưỡng và người hành động; rà memo khớp dashboard. Nhóm ít người có thể kiêm vai nhưng mọi người phải giải thích được kết luận.

## Đầu ra cuối buổi

| Sản phẩm | Cần có | Viết ở đâu nếu dùng Markdown |
|---|---|---|
| **Dashboard Hành Động v2** | Phạm vi, **Khối A:** chẩn đoán–can thiệp; **Khối B:** chỉ số–quyết định. Kèm workflow trước/sau, lộ trình 30–60–90 và các mốc ra quyết định. | Tạo `report/dashboard-v2.md` |
| **Memo quyết định ngắn** | Triệu chứng/nguyên nhân, bằng chứng/khung đã dùng, can thiệp chính, quyết định Tiếp tục/Sửa/Dừng và bước tiếp theo có người chịu trách nhiệm. | Tạo `report/decision-memo.md` |

Nộp dashboard và memo dưới dạng Markdown. Có thể dùng bảng rõ ràng thay cho giao diện dashboard. Không yêu cầu website, mã nguồn, biểu đồ hay slide. Nhóm tự thu thập và kiểm tra bằng chứng cho tình huống đã chọn.

**Xong khi:** cả nhóm nói được câu “Công cụ nào, dành cho ai, đang vướng ở bước nào”, biết tệp nào sẽ nộp và không cần xin quyền xem dữ liệu nhạy cảm để làm bài.

**Bước tiếp:** [Nhiệm vụ 1 · Khóa phạm vi](02-khoa-pham-vi.md).
