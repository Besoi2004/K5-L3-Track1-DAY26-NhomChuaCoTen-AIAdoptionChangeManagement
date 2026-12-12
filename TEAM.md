# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** NhomChuaCoTen
- **Nhóm trưởng:** Nguyễn Huy Tấn

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Huy Tấn | 2A202603925 | Nhóm trưởng · Điều phối + Bằng chứng/QA | Phạm vi (P1, P2), quét năm vùng, nguyên nhân gốc `A#` + bằng chứng + framework (C1–C3); QA số liệu, phản biện chéo, TEAM.md, nộp bài |
| 2 | Nguyễn Hoàng Huy | 2A202603410 | Workflow | Workflow `W#` AS-IS/TO-BE, ranh giới người–AI, kiểm soát và bàn giao, lộ trình 30–60–90 (T1–T3) |
| 3 | Vũ Gia Linh | 2A202603677 | Đo lường + Quyết định | Khối B chỉ số `M#`, luật Tiếp tục/Sửa/Dừng (D1–D3), decision memo (M1–M2) |

## INDIVIDUAL — Đóng góp của từng thành viên

*Mỗi người tự ghi việc thực tế đã làm khi kết thúc buổi, không chép lại phân công.*

### NguyenHuyTan-2A202603925

- **Công việc đã làm:**
  - Dựng khung `report/dashboard-v2.md`, `report/decision-memo.md`, gắn link bài nộp vào README, chia phần phụ trách và quy ước mã chung `W#`/`A#`/`M#` để ba người làm song song mà không sửa đè lên nhau.
  - Chọn dùng tiếp case của nhóm từ Day17/Day19 (P01–P03) và khóa phạm vi vào đúng một chức năng AI: kiểm tên repo, tên file trước khi nộp. Định nghĩa đơn vị quan sát là "một lượt nộp", kèm quy tắc đưa vào và loại ra (§1).
  - Quét năm vùng, lấy bằng chứng từ phỏng vấn Day17 và test Day19. Chọn Chuỗi kiểm soát tin cậy cho `A1`, Readiness Check cho `A2`, và ghi lý do không dùng ADKAR (§2).
  - Viết nguyên nhân gốc `A1`, `A2` trong Khối A, ghi kèm hạn chế của bằng chứng và chỗ chưa chắc (§3).
  - Làm QA §8 và phản biện chéo memo: lần A1 → M3 → §7 → memo, sửa một chỗ trong memo mô tả bước duyệt chưa khớp với TO-BE W2.
  - Dùng Claude Code để soạn nháp các phần trên, rồi tự đối chiếu với repo Day17/Day19.
- **Minh chứng:** commit `6e49b6b`, `7ada1a9` · [dashboard-v2.md](report/dashboard-v2.md) §1, §2, cột `A#` và Framework ở §3, §8.
- **Điều đã học:**
  - Triệu chứng "dùng AI mà vẫn kiểm tay" và "lỗi vẫn lọt" trông như hai vấn đề ngược nhau, nhưng có chung một nguyên nhân: thiếu lớp xác minh ở bước có đầu ra AI. Lần theo chuỗi kiểm soát giúp nhóm đặt can thiệp vào bước duyệt thay vì kết luận vội là "cần đào tạo thêm".
  - Phải kiểm tra điều kiện nền trước: nếu yêu cầu đưa cho AI đã sai thì AI vẫn trả "Đạt" một cách nhất quán, và quy trình duyệt tốt đến đâu cũng không cứu được.
  - Một bằng chứng từ 1/3 người chỉ đủ để đặt giả thuyết. Ghi rõ "chưa chắc" và kế hoạch kiểm thêm thì trung thực hơn, và khiến quyết định "Sửa có điều kiện" có căn cứ hơn.

### NguyenHoangHuy-2A202603410

- **Công việc đã làm:**
  - Viết workflow trước/sau cho W1 và W2, nêu lý do giữ nguyên W3: từng bước, phân vai người–AI theo Mollick, bàn giao có người nhận và thời hạn, đường lui, kiểm soát ở ba thời điểm và ba ca kiểm thử (§4).
  - Điền cột Can thiệp của `A1`, `A2` trong Khối A, khớp với người phụ trách và điều kiện hoàn thành trong memo.
  - Viết lộ trình 30–60–90 ngày, dùng đúng ngưỡng M1–M5 của Linh ở §5 và §7 (§6).
  - Soạn prompt W2 trả bảng *tên yêu cầu ↔ tên đang có*, chạy thử 2 lượt (một repo đúng, một repo cài lỗi tên file) và vá một kẽ hở phát hiện được.
  - Dùng Claude Code để soạn nháp các phần trên, chạy thử prompt và đối chiếu ngưỡng giữa memo với dashboard.
- **Minh chứng:** [dashboard-v2.md](report/dashboard-v2.md) cột Can thiệp ở §3, §4, §6 · commit của `hhuydaugg` trong repo nhóm.
- **Điều đã học:**
  - Chia việc cho AI không chỉ là hỏi AI làm được gì, mà là hỏi ai chịu hậu quả khi AI sai. AI lấy danh sách file và lập bảng được, nhưng kết luận "Đạt" phải do người nộp giữ, vì người nộp là người mất điểm.
  - Kết luận đúng chưa có nghĩa là quy trình đúng. Khi chạy thử prompt kiểm repo, AI kết luận đúng cả 2 lượt, nhưng ở một lượt nó tự lấy thông tin từ repo khác khi lệnh bị lỗi. Nếu chỉ nhìn kết luận thì tôi đã bỏ qua lỗi này.

### VuGiaLinh-2A202603677

- **Công việc đã làm:**
  - Đọc phần phạm vi, chẩn đoán và Khối A của Tấn để đặt chỉ số đúng nguyên nhân gốc. Nối A1 với M3, M2, M1, M4 và A2 với M5, M2.
  - Xây Khối B với 5 chỉ số: M1 cấp sản phẩm (tỉ lệ AI thô bỏ sót lỗi), M2–M5 cấp workflow (lỗi lọt tới lúc nộp, người duyệt chặn được kết luận sai, thời gian kiểm, checklist chuẩn). Mỗi chỉ số có công thức `x/n`, kế hoạch đo baseline (ghi rõ "Chưa đo", không dùng số Day19 làm baseline), target, ngưỡng, owner và hành động khi xấu.
  - Viết luật quyết định §7 gồm Dừng / Sửa / Tiếp tục / Mở rộng, có mốc 30–60–90 ngày và thứ tự ưu tiên khi chỉ số trái chiều.
  - Viết decision memo với quyết định "Sửa, có điều kiện vì chưa đo" và bảng việc tiếp theo có người làm, hạn, cách kiểm lại.
  - Dùng Claude Code để soạn nháp các phần trên, sau đó rà lại và push lên repo nhóm.
- **Minh chứng:** commit `d0630a7` · [dashboard-v2.md](report/dashboard-v2.md) cột `M#` Khối A, §5 Khối B, §7 · [decision-memo.md](report/decision-memo.md).
- **Điều đã học:**
  - Lượt dùng AI tăng không chứng minh được cách làm việc đã thay đổi. Cần đo chất lượng đầu ra (lỗi lọt, lỗi bị chặn), không chỉ đo việc có dùng hay không.
  - Phải tách đầu ra AI thô (M1) khỏi đầu ra đã qua người duyệt (M3). Có như vậy mới biết lỗi đến từ AI hay từ bước duyệt.
  - Chưa có dữ liệu thì không được tuyên bố đạt. Ghi "Chưa đo" kèm kế hoạch đo, và quyết định khi đó chỉ là đề xuất có điều kiện.
  - Với mẫu nhỏ nên đặt ngưỡng bằng số đếm `x/n` thay vì %, và chất lượng/rủi ro phải được ưu tiên hơn tốc độ khi chỉ số trái chiều.
