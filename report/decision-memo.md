# Memo quyết định

> *Người viết: Vũ Gia Linh · Người đối chiếu với dashboard: Nguyễn Hoàng Huy · Người phản biện chéo: Nguyễn Huy Tấn* · phút 100–120 · M1, M2
> Phạm vi, mã `A#`/`M#`, ngưỡng và kết luận phải khớp [dashboard-v2.md](dashboard-v2.md). Hướng dẫn: [docs/06](../docs/06-memo-va-nop-bai.md).

## Quyết định: **Sửa**

**Sửa** — *đây là đề xuất có điều kiện vì chưa đo.* Nhóm không giữ cách làm hiện tại, tức là tin kết luận "Đạt" của AI rồi tự kiểm tay lại. Nhóm cũng không dừng dùng AI. Nhóm sửa hai chỗ, đầu vào và bước duyệt, rồi chạy pilot 30 ngày trong nhóm và P01–P03. Các chỉ số M1–M5 đều chưa có baseline thật, nên memo này **không** tuyên bố can thiệp đã hiệu quả.

## 1. Triệu chứng và nguyên nhân

Học viên K5 Track 1 nộp lab bằng link GitHub bị ảnh hưởng ở **W2 · Kiểm repo trước khi nộp**, và lỗi lan sang **W3 · Nộp link**. Họ đã nhờ AI kiểm nhưng vẫn phải kiểm tay nhiều lần, mà lỗi sai tên vẫn lọt tới lúc nộp. Nhóm xử lý hai nguyên nhân gốc:

- **A1 (Tin cậy):** bước duyệt kết quả của W2 không có xác minh bắt buộc. AI chỉ đưa kết luận và nhãn độ tin cậy, không đặt *tên yêu cầu* cạnh *tên đang có*. Người tin AI thì để lọt lỗi, người không tin thì kiểm lại từ đầu.
- **A2 (Sẵn sàng):** không có một nguồn yêu cầu nộp bài chuẩn, có người chịu trách nhiệm. AI kiểm theo yêu cầu do học viên tự dán, trong khi LMS và README có lúc lệch nhau.

## 2. Bằng chứng và framework

- **Test prototype Day19** (3 phiên, ngày 3/12, repo giả lập có 1 file sai tên cài sẵn): AI cố ý kết luận sai "Đạt". Kết luận này bị giữ nguyên ở **2/3** phiên (P01, P03), phiên P02 không ghi. Tính trên các phiên có ghi thì người duyệt chặn được **0/2** (số tham khảo cho M3, không phải baseline).
- **Phỏng vấn Day17:** P02 kiểm bằng agent rồi kiểm tay, khoảng 2 tiếng/lab (tự ước lượng). P01 nói LMS và README không nhất quán, từng phải làm đơn tạo lại repo (1/3 người nêu).
- *Hạn chế:* chỉ có 3 người cùng khóa, dùng prototype chứ không phải công cụ thật, lỗi do nhóm cài sẵn. A2 mới là giả thuyết: 1 bằng chứng trực tiếp (P01) và 1 quan sát gián tiếp (2/8 repo lab phải đổi tên hoặc tạo lại trên một tài khoản).

**Chuỗi kiểm soát tin cậy** chỉ ra lớp bị thiếu nằm ở *khi có đầu ra AI*. Vì vậy can thiệp đặt ở bước duyệt chứ không phải đào tạo thêm, và nhóm đo trực tiếp lớp đó bằng M3 thay vì chỉ đếm lượt dùng. **Readiness Check** cho thấy điều kiện "dữ liệu đầu vào" chưa đạt. Vì vậy checklist chuẩn (M5) là điều kiện phải có trước. Lab nào chưa có checklist thì không dùng AI kiểm cho lab đó.

## 3. Can thiệp chính

1. **Checklist nộp bài chuẩn cho mỗi lab** (xử lý A2). Người phụ trách: Nguyễn Huy Tấn. Mỗi checklist đối chiếu LMS với README, ghi rõ chỗ lệch và có TA xác nhận, rồi được dùng làm đầu vào duy nhất cho cả AI lẫn người. *Hoàn thành khi:* mọi lab trong pilot có checklist trước khi học viên bắt đầu W2 (M5 = 100%).
2. **Bước duyệt có đối chiếu ở W2** (xử lý A1). Người phụ trách: Nguyễn Hoàng Huy, chi tiết TO-BE ở §4 của dashboard. AI phải trả bảng *tên yêu cầu ↔ tên đang có* cho từng mục của checklist. Người duyệt tự đánh dấu *giống / khác* cho mọi dòng trước khi đọc kết luận của AI. Còn dòng *khác* chưa xử lý thì không được ghi "Đạt". *Hoàn thành khi:* quy trình và prompt được chốt, và test M3 đạt ≥ 5/6 phiên.

## 4. Căn cứ quyết định

Chưa có giá trị thật nào để so với ngưỡng, nên nhóm chọn **Sửa** theo luật §7: *baseline chưa đo xong thì Sửa, chưa được Tiếp tục.* Bằng chứng tham khảo nghiêng về phía cần sửa: người duyệt chặn được 0/2 phiên (M3), so với ngưỡng Dừng là ≤ 2/6. Điều kiện để đổi quyết định:

- **Lên Tiếp tục (pilot)** ở mốc 60 ngày nếu đạt tất cả: M1 ≤ 1/10, M3 ≥ 5/6, M2 = 0 lượt lọt lỗi trên ≥ 6 lượt nộp liên tiếp, M5 = 100%.
- **Chuyển sang Dừng** (quay về kiểm tay theo checklist) ngay khi: M2 có 1 lượt lọt lỗi đã qua bước duyệt TO-BE và gây 0 điểm hoặc đơn nộp lại, hoặc M3 ≤ 2/6, hoặc M1 > 3/10.
- Khi các chỉ số trái chiều, **M2/M3 (lỗi lọt, chặn lỗi) luôn ưu tiên hơn M4 (thời gian)** và hơn lượt dùng AI.

## 5. Việc tiếp theo

| Việc | Người thực hiện | Hạn | Kiểm lại bằng gì | Điều kiện đổi quyết định |
|---|---|---|---|---|
| Đối chiếu README với LMS của Day21–Day25, lập checklist chuẩn cho lab kế tiếp | Nguyễn Huy Tấn | 19/12/2026 | Số chẩn đoán của M5 (số lab lệch / 5) và file checklist có xác nhận của TA | 0/5 lab lệch: hạ A2 xuống mức theo dõi, tập trung vào A1 |
| Soát repo đã nộp Day1–Day25 của 3 thành viên để lấy baseline M2 | Vũ Gia Linh | 19/12/2026 | Bảng theo dõi M2 (`x/n` lượt lọt lỗi) | Baseline = 0 trên toàn bộ mẫu: xem lại triệu chứng ở §1 trước khi pilot |
| Dựng bộ test 20 repo và đo M1 với prompt W2 | Vũ Gia Linh | 19/12/2026 | Bảng `M1-testset` | M1 > 3/10: Dừng dùng AI làm bước kết luận |
| Chốt TO-BE W2 và prompt trả bảng đối chiếu | Nguyễn Hoàng Huy | 19/12/2026 | §4 dashboard đã điền, prompt lưu trong repo | — |
| Test bước duyệt TO-BE trên ≥ 6 phiên (P01–P03 và ≥ 3 học viên ngoài nhóm) | Vũ Gia Linh · Nguyễn Huy Tấn quan sát | 26/12/2026 | Phiếu quan sát M3 | M3 ≤ 2/6: Dừng · 3–4/6: Sửa cách duyệt |
| Họp mốc 30 ngày, áp luật §7 | Cả nhóm · Vũ Gia Linh tổng hợp | 11/01/2027 | Bảng M1–M5 | Theo luật §7 |

---

**Sử dụng AI:** nhóm dùng Claude Code để soạn bản nháp phạm vi, quét năm vùng và nguyên nhân gốc Khối A (§1–§3), Khối B (M1–M5), luật quyết định §7 và memo này, dựa trên phần phạm vi, chẩn đoán và Khối A nhóm đã viết. AI không tạo dữ liệu mới: mọi số trong memo lấy từ Day17/Day19 và được ghi rõ là *tham khảo* hoặc *tự ước lượng*. Mọi baseline đều ghi "Chưa đo". Người viết đã kiểm lại các mẫu số (0/2 phiên ở M3 là do loại P02 vì phiên này không ghi), đối chiếu ngưỡng giữa Khối B, §7 và memo, và chỉnh lại các mốc ngày, người phụ trách theo phân công trong TEAM.md. Phần workflow (§4), cột Can thiệp của Khối A và lộ trình (§6) cũng do Claude Code soạn nháp. Prompt W2 được chạy thử 2 lượt, kết quả và một lỗi phát hiện được ghi ngay dưới prompt ở §4. Ở bước QA (§8 dashboard), AI rà từng mục checklist và lần A1 → M3 → §7 → memo. Người phản biện chéo kiểm lại các chỗ AI chỉ ra, sửa một chỗ lệch về bước duyệt giữa memo §3 và TO-BE W2. Phần INDIVIDUAL trong TEAM.md do từng người tự rà lại, kể cả phần có bản nháp từ AI.
