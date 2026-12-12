# Dashboard Hành Động v2

> **Quy ước nhóm**
> - Mỗi người chỉ sửa phần có tên mình. Pull trước khi push.
> - Mã dùng chung: `W#` (Tấn chốt cùng Huy), `A#` (chỉ Tấn đặt), `M#` (chỉ Linh đặt).
> - Không điền số giả. Số chưa có ghi `Chưa đo` + người đo + cách đo + ngày dự kiến.
> - Hướng dẫn: [docs/02](../docs/02-khoa-pham-vi.md) → [03](../docs/03-chan-doan.md) → [04](../docs/04-thiet-ke-can-thiep.md) → [05](../docs/05-do-luong-va-dashboard.md).

---

## 1. Phạm vi · *Phụ trách: Nguyễn Huy Tấn* · phút 0–12 · P1, P2

> **Nguồn tình huống:** nhóm dùng tiếp case của chính mình ở [Day17](https://github.com/hhuydaugg/K5-Track1-Day17-NhomChuaCoTen) (3 phỏng vấn P01–P03, Insight 3) và [Day19](https://github.com/hhuydaugg/K5-Track1-Day19-NhomChuaCoTen) (3 phiên test prototype với cùng P01–P03). Mọi bằng chứng bên dưới đều lấy từ hai repo này. Tester chỉ được gọi bằng mã P01–P03.

- **Công cụ AI và chức năng dùng:** trợ lý AI dạng agent (Claude Code, công cụ cả 3 thành viên đang dùng theo [AI log Day19](https://github.com/hhuydaugg/K5-Track1-Day19-NhomChuaCoTen/blob/main/ai-support-log.md)), dùng cho đúng một chức năng: **đọc repo và đối chiếu tên repo, tên file, danh sách file với yêu cầu nộp bài**. Không xét việc AI viết nội dung bài. *Giới hạn:* phỏng vấn Day17 ghi P01 "nhờ AI", P02 dùng "agent", nhưng không ghi tên công cụ cụ thể.
- **Nhóm người dùng chính:** học viên K5 Track 1 nộp bài lab bằng link repo GitHub, làm cá nhân hoặc theo nhóm.
- **Người quyết định / chịu trách nhiệm dữ liệu / nhận ca chuyển cấp:**
  - *Người quyết định nộp:* chính học viên (với bài nhóm là nhóm trưởng).
  - *Người giữ yêu cầu nộp bài (dữ liệu đầu vào của AI):* chương trình học / giảng viên, qua README đề và trang LMS.
  - *Người nhận ca chuyển cấp:* TA. Khi nộp sai thì phải gửi đơn xin nộp lại cho chương trình (P01, Day17).
- **Mục tiêu công việc:** link nộp trỏ tới repo **đúng tên, đủ file, đúng tên file** theo yêu cầu, để bài được chấm. Một ca được tính là xong khi link đã nộp trên LMS trước hạn và repo tại commit cuối trước hạn khớp yêu cầu. "Dùng AI nhiều hơn" không phải mục tiêu.

### Workflow trong phạm vi · *Huy ghi chi tiết, Tấn chốt*

| Mã | Tên workflow | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra / điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | Dựng cấu trúc repo theo yêu cầu nộp | Nhận đề lab | README đề, hướng dẫn trên LMS | Học viên đọc hai nguồn hướng dẫn, đặt tên repo và tạo file. AI chưa dùng một cách có hệ thống ở bước này | Repo có khung file | Nội dung từng file |
| W2 | Kiểm repo trước khi nộp | Đã push bản cuối, hoặc sau mỗi checkpoint (P02) | Cây file repo, yêu cầu nộp bài (học viên tự dán cho AI) | Nhờ AI đối chiếu, rồi tự kiểm lại bằng mắt và hỏi bạn cùng lớp (P01) | Học viên kết luận "repo đạt" hoặc "cần sửa" | Kiểm chất lượng nội dung theo rubric (Insight 1–2, để vòng sau) |
| W3 | Nộp link và xử lý khi nộp sai | Học viên quyết định nộp | Link repo | Dán link lên LMS. Nếu bị báo sai tên hoặc thiếu file thì gửi đơn xin nộp lại | LMS xác nhận đã nhận, hoặc đơn được duyệt | Khiếu nại điểm nội dung |

### Triệu chứng quan sát được

- **Triệu chứng:** ở **W2**, học viên **đã dùng AI để kiểm repo nhưng vẫn phải kiểm tay lại nhiều lần**, và **lỗi sai tên vẫn lọt tới W3**. Dấu hiệu nhận biết:
  - P02 (Day17) kiểm "bằng agent và bằng tay", khoảng **2 tiếng cho một lab** (số do P02 tự ước lượng). Day19 P02: *"check lại các file rất nhiều lần và nhờ AI kiểm tra hộ"*.
  - P01 (Day17) từng đặt sai tên repo ở bài LP 1, phải gửi đơn xin tạo lại repo.
  - Day19, 3 phiên test: AI cố ý kết luận sai "Đạt" (độ tin cậy Thấp) cho file đặt sai tên. **2/3 phiên** người dùng giữ nguyên kết luận của AI (P01, P03). Phiên P02 không ghi tester có phát hiện hay không.
- **Phạm vi / kỳ quan sát:** 3 học viên cùng khóa, phỏng vấn Day17 và test ngày 3/12. Chưa có số đếm trên toàn lớp.
- **Đơn vị quan sát:** **một lượt nộp** = một repo × một bài lab, tính theo link cuối cùng trước hạn.
- **Quy tắc đưa vào / loại ra:**
  - Nộp lại nhiều lần trước hạn chỉ tính 1 lượt (lượt cuối).
  - Bài nhóm tính 1 lượt cho cả nhóm.
  - Lỗi nội dung, lỗi chất lượng code không tính.
  - Lượt nộp có đơn xin nộp lại được ghi riêng là ca ngoại lệ, không gộp vào trung bình.

---

## 2. Chẩn đoán · quét năm vùng · *Phụ trách: Nguyễn Huy Tấn* (Huy, Linh góp bằng chứng) · phút 12–40 · C1

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Trạng thái (`Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu`) |
|---|---|---|---|
| Sẵn sàng | Yêu cầu nộp bài nằm ở hai nơi (LMS và README) và **không nhất quán** (P01, Day17). Không có checklist chuẩn để đưa cho AI, nên học viên tự chép yêu cầu vào prompt và AI chỉ kiểm theo những gì được dán vào. Không ai chịu trách nhiệm giữ cho hai nguồn khớp nhau | Bao nhiêu lab có lệch giữa LMS và README. P02, P03 có gặp lệch không | **Có tín hiệu** |
| Workflow | Bước kiểm bằng AI tách khỏi lúc push. Sau AI, học viên vẫn kiểm bằng mắt và hỏi bạn (P01). P02 kiểm sau mỗi checkpoint, khoảng 2 tiếng/lab (tự ước lượng) | Mỗi lượt nộp kiểm bao nhiêu vòng, mất bao lâu (chưa đếm) | **Có tín hiệu** |
| Con người | Không thấy kháng cự: 3/3 tester chọn phương án AI tự kiểm (Option C). P02: *"tôi muốn AI làm hết cho tôi"*. Có thể thiếu kiến thức về quy tắc đặt tên (P01 Still Unproven, Day19) | P01 giữ "Đạt" vì tin AI hay vì không biết quy tắc tên `prototype-feedback-<MSHV>.md` | **Chưa thấy** cản trở động lực · **Chưa đủ dữ liệu** về kiến thức |
| Tin cậy | Kết luận sai của AI (Thấp) lọt qua 2/3 phiên: P01 mở căn cứ nhưng vẫn giữ Đạt, P03 không xem căn cứ. P02 *"khá tin tưởng"*. Nhãn độ tin cậy và câu cảnh báo không làm ai kiểm lại. Khi AI sai thì không có bước chặn và không có người nhận: học viên tự lãnh hậu quả (0 điểm, đơn nộp lại) | Với công cụ thật và repo thật, tỉ lệ AI kết luận sai là bao nhiêu. Day19 dùng repo giả lập, lỗi do nhóm cài sẵn | **Có tín hiệu** |
| Đo lường | Không ai đo tỉ lệ nộp sai tên/thiếu file hay thời gian kiểm. Lỗi chỉ lộ ra khi bị chấm 0 hoặc khi phải làm đơn | Số đơn xin nộp lại mỗi lab (TA hoặc chương trình có thể có số này) | **Có tín hiệu** (chưa có baseline) |

**Framework đã chọn và lý do (C3):**

- **Chuỗi kiểm soát tin cậy, cho `A1`.** Lần theo lỗi sai tên file qua 3 thời điểm:
  - *Trước khi AI xử lý:* đầu vào là yêu cầu học viên tự dán (liên quan `A2`).
  - *Khi có đầu ra AI:* **thiếu lớp xác minh**. Kết luận "Đạt" đi thẳng tới quyết định nộp mà không cần đối chiếu.
  - *Sau khi dùng:* không có QA, lỗi chỉ lộ ra khi bị chấm.

  Kết quả: lớp bị thiếu nằm ở *khi có đầu ra AI*. Vì vậy can thiệp phải đặt ở bước duyệt kết quả trong W2, không phải "đào tạo thêm". Cách làm này khớp với Next Change đã chốt ở Day19: đặt tên yêu cầu cạnh tên thực tế và bắt xác nhận đã đối chiếu.
- **Readiness Check, cho `A2`.** Xét nhóm *điều kiện nền*: dữ liệu đầu vào có chính xác, có một nguồn duy nhất và có người chịu trách nhiệm không. Kết quả **chưa đạt**. Theo quy tắc của Readiness Check thì phải sửa nền trước: cần một checklist nộp bài chuẩn duy nhất làm đầu vào cho cả AI lẫn người. Nếu không, AI kiểm đúng theo một yêu cầu sai.
- **Không dùng ADKAR:** vùng Con người không có tín hiệu thiếu động lực (3/3 muốn giao việc cho AI), nên ADKAR không giải thích được triệu chứng. **Mollick** để Huy dùng khi chia việc người–AI ở TO-BE (mục 4).

---

## 3. Khối A · Chẩn đoán – Can thiệp · phút 40–65 · C2, C3, T1

*Cột `A#` → Framework: Nguyễn Huy Tấn · Cột Can thiệp: Nguyễn Hoàng Huy · Cột `M#`: Vũ Gia Linh*

| `A#` | Triệu chứng · vùng · `W#` | Bằng chứng (phép đo/quan sát, phạm vi, mẫu số, hạn chế) | Nguyên nhân gốc (+ chỗ chưa chắc) | Framework và kết quả | Can thiệp: bước thay đổi · owner · dấu hiệu hoàn thành | Chỉ số liên kết `M#` |
|---|---|---|---|---|---|---|
| A1 | Kết luận "Đạt" của AI được chấp nhận mà không đối chiếu, nên lỗi sai tên lọt tới lúc nộp. Học viên cẩn thận thì ngược lại, không tin hẳn và kiểm tay toàn bộ · **Tin cậy** · W2 | **Quan sát test Day19**, 3 phiên, 3/12, repo giả lập có 1 file sai tên cài sẵn: AI kết luận sai (Thấp) bị giữ nguyên ở **2/3** phiên (P01, P03), phiên P02 không ghi. P01 mở căn cứ nhưng vẫn giữ Đạt, P03 không mở căn cứ. **Phỏng vấn Day17:** P02 kiểm bằng agent rồi kiểm tay, khoảng 2 tiếng/lab (tự ước lượng). *Hạn chế:* 3 người cùng khóa, prototype chứ không phải công cụ thật, lỗi do nhóm cài | Ở bước duyệt kết quả của W2 **không có bước xác minh bắt buộc**: AI chỉ đưa ra kết luận và nhãn độ tin cậy, không đặt cạnh nhau *tên yêu cầu* và *tên đang có* để người duyệt thấy chỗ khác. Điều này giải thích cả hai mặt của triệu chứng: người tin AI thì để lọt lỗi, người không tin thì phải kiểm lại từ đầu. *Chưa chắc:* P01 giữ Đạt có thể vì không biết quy tắc đặt tên (vùng Con người), chưa tách được hai khả năng này | Chuỗi kiểm soát tin cậy: lớp bị thiếu là *khi có đầu ra AI*. Vì vậy can thiệp phải đặt ở bước duyệt, không phải đào tạo | **Thay bước duyệt ở W2** (bước 2–3 của TO-BE): AI trả bảng *tên yêu cầu ↔ tên đang có* cho mọi mục checklist. Người duyệt tự đánh dấu *giống / khác* từng dòng trước khi đọc kết luận của AI, còn dòng khác chưa xử lý thì không được ghi "Đạt" · **Owner:** Nguyễn Hoàng Huy (quy trình, prompt); người duyệt là người quyết định nộp · **Hoàn thành khi:** prompt và bước duyệt chốt trong repo trước 19/12/2026, và test đạt M3 ≥ 5/6 phiên | **M3** (người duyệt chặn được kết luận sai — đo trực tiếp lớp xác minh) · **M2** (lỗi còn lọt tới lúc nộp — kết quả cuối) · **M1** (AI thô bỏ sót lỗi — tách lỗi AI khỏi lỗi người duyệt) · **M4** (thời gian kiểm — mặt "kiểm tay lại từ đầu" của triệu chứng) |
| A2 | AI kiểm theo yêu cầu do học viên tự dán vào, trong khi hai nguồn yêu cầu (LMS, README) lệch nhau · **Sẵn sàng** · W1, W2 | **Phỏng vấn Day17:** P01 nói hướng dẫn trên LMS và README không nhất quán, từng sai tên repo ở LP 1 và phải làm đơn tạo lại repo. **Quan sát lịch sử GitHub (12/12/2026):** trên tài khoản của một thành viên, ít nhất **2/8** repo lab Day17–Day25 phải đổi tên hoặc tạo lại sau khi push, vì sai mẫu tên hoặc sai loại repo (chi tiết ở W1, §4). *Hạn chế:* mới có **1/3** người nêu chuyện lệch nguồn. Quan sát 2/8 chỉ trên một tài khoản và cho thấy yêu cầu nộp bị hiểu sai, chưa chứng minh nguyên nhân là README và LMS lệch nhau. Chưa đếm số lab bị lệch | Không có **một nguồn yêu cầu nộp bài chuẩn, có người chịu trách nhiệm**, để làm đầu vào cho AI. Đầu vào sai hoặc thiếu thì AI vẫn trả "Đạt" một cách nhất quán. *Chưa chắc:* đây là **giả thuyết** có 1 bằng chứng trực tiếp về lệch nguồn, cộng 1 quan sát gián tiếp (2/8 repo). Cần kiểm thêm bằng cách đối chiếu README và LMS của vài lab gần nhất | Readiness Check: điều kiện nền "dữ liệu đầu vào" **chưa đạt**, nên phải sửa nền trước rồi mới mở rộng | **Thêm bước lập checklist nộp bài chuẩn ở đầu W1**: đối chiếu README với LMS, ghi chỗ lệch, TA xác nhận. Checklist này là đầu vào duy nhất cho cả AI lẫn người ở W2. Lab chưa có checklist thì không dùng AI kiểm · **Owner:** Nguyễn Huy Tấn · **Hoàn thành khi:** mọi lab trong pilot có checklist trước khi học viên bắt đầu W2 (M5 = 100%) | **M5** (lab có checklist chuẩn trước khi bắt đầu W2 — điều kiện nền) · **M2** (lỗi lọt do yêu cầu sai sẽ hiện ở đây) |

---

## 4. Workflow trước / sau · *Phụ trách: Nguyễn Hoàng Huy* · phút 40–65 · T1, T2

Ba nhãn phân vai theo **Mollick**: `Just Me` (người làm và quyết), `Delegated` (AI làm, người kiểm), `Automated` (máy làm trọn bước rủi ro thấp). Các hạn giờ bên dưới là đề xuất của nhóm, chưa chạy thật.

### W1 · Dựng cấu trúc repo theo yêu cầu nộp (xử lý `A2`)

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Bắt đầu khi nhận đề lab. Kết thúc khi repo có khung file, không ai đối chiếu khung này với yêu cầu nộp | Cùng điểm bắt đầu. Kết thúc khi repo có đúng tên, đúng loại (fork hay repo mới) và đủ khung file theo checklist. Thêm điều kiện này không làm đổi M2, M4, vì hai chỉ số đó đo ở W2 và lúc nộp |
| Từng bước (ai nhận, xử lý, kiểm, gửi) | 1. Học viên đọc README và LMS, tự ghép hai nguồn.<br>2. Tự đặt tên repo, tạo file, có lúc nhờ Claude Code làm hộ.<br>3. Push. Không có bước kiểm tên.<br>*Quan sát:* trên tài khoản của một thành viên, ít nhất **2/8** repo lab Day17–Day25 phải đổi tên hoặc tạo lại sau khi đã push, vì sai mẫu tên hoặc sai loại repo. Cả hai do Claude Code tạo và do người phát hiện sai. *Hạn chế:* chỉ một tài khoản, xem lại lịch sử GitHub ngày 12/12/2026 | 1. **(mới)** Tấn đối chiếu README với LMS, lập checklist của lab: tên repo, loại repo, quyền xem, đường dẫn từng file bắt buộc.<br>2. **(mới)** Chỗ hai nguồn lệch nhau thì gửi TA xác nhận.<br>3. Học viên đưa checklist cho Claude Code dựng khung file. AI chép tên từ checklist, không tự đặt.<br>4. **(mới)** Học viên so tên và loại repo với checklist rồi mới cho tạo repo.<br>5. Push khung |
| Phân vai người–AI (Just Me / Delegated / Automated) | Không quy định. Không có ai phải duyệt tên trước khi AI tạo repo | `Just Me`: đọc LMS, chốt chỗ lệch với TA, duyệt tên và loại repo.<br>`Delegated`: nháp checklist từ README, tạo khung file.<br>`Automated`: không có. Tạo sai repo thì phải làm lại từ đầu, nên việc này luôn qua người duyệt |
| Bàn giao (điều kiện, người chuyển, người nhận, thông tin tối thiểu, hạn, quá hạn thì sao) | Không có. Học viên tự xoay, hỏi bạn khi thấy lạ | **Tấn → học viên**, khi đề được phát. Giao file checklist có nguồn, ngày đối chiếu, trạng thái từng chỗ lệch. Hạn: 6 giờ trước hạn nộp. Quá hạn: lab đó không dùng AI kiểm, kiểm tay theo README (M5).<br>**Tấn → TA**, khi README và LMS khác nhau. Giao hai câu trích và một câu hỏi. Xin trả lời trước hạn nộp 3 giờ. Quá hạn: học viên làm theo README, checklist ghi "chưa xác nhận" |
| Đường lui (AI thiếu căn cứ / không truy cập / trả sai) | Sai tên thì làm đơn tạo lại repo (P01) | AI không đọc được LMS vì cần đăng nhập: người đọc và chép vào checklist.<br>AI tạo sai khung: học viên sửa theo checklist trước khi push.<br>Repo đã tạo sai tên: đổi tên ngay, chưa dán link lên LMS |

### W2 · Kiểm repo trước khi nộp (xử lý `A1`)

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Bắt đầu khi đã push bản cuối, hoặc sau mỗi checkpoint (P02). Kết thúc khi học viên tự thấy "đạt", không ghi lại ở đâu | Bắt đầu khi đã push bản cuối, chậm nhất 2 giờ trước hạn nộp. Kết thúc khi người duyệt ghi "Đạt" hoặc "Cần sửa" kèm commit hash. Giữ nguyên hai mốc này để M4 so được trước–sau. Lần kiểm ở checkpoint giữa chừng không tính vào M4 |
| Từng bước | 1. Học viên tự chép yêu cầu vào prompt.<br>2. AI trả kết luận.<br>3. Người tin AI thì nộp luôn (P03 ở test Day19). Người không tin thì kiểm tay lại từ đầu (P02) hoặc hỏi bạn (P01).<br>4. Nộp | 1. Người nộp chạy prompt W2 (bên dưới) với checklist của lab.<br>2. AI đọc repo trên GitHub, in bảng *tên yêu cầu ↔ tên đang có*, mỗi mục checklist một dòng.<br>3. **(mới)** Người duyệt đếm đủ dòng, tự đánh dấu *giống / khác* từng dòng, sau đó mới đọc kết luận của AI.<br>4. Có dòng khác: sửa, push, chạy lại từ bước 1.<br>5. **(mới)** Mọi dòng đều giống: ghi "Đạt", commit hash và giờ vào bảng theo dõi pilot, rồi sang W3 |
| Phân vai người–AI | AI kết luận, người tin hoặc không tin | `Automated`: lấy tên repo và danh sách file bằng lệnh chỉ đọc. Rủi ro thấp vì không sửa gì, lệnh lỗi thì mở GitHub xem.<br>`Delegated`: ghép tên yêu cầu với tên đang có, gợi ý cách sửa.<br>`Just Me`: đánh dấu từng dòng, kết luận "Đạt", sửa repo.<br>**Ranh giới:** AI không có quyền kết luận cuối. Ở Day19 kết luận sai của AI lọt 2/3 phiên, và người chịu hậu quả là học viên |
| Bàn giao | AI trả lời là xong, không rõ ai phải kiểm | **AI → người duyệt**, khi bảng có đủ số dòng. Người duyệt là người quyết định nộp, với bài nhóm là nhóm trưởng. Giao bảng, commit hash và các mục không kiểm được. Hạn duyệt: 1 giờ trước hạn nộp. AI không trả bảng sau 10 phút thì kiểm tay theo checklist. Nhóm trưởng vắng thì chỉ định một thành viên duyệt thay.<br>**Người duyệt → Tấn**, khi checklist không nói rõ một mục. Giao tên mục và câu hỏi. Tấn trả lời trong 30 phút hoặc chuyển TA. Quá hạn thì làm theo README |
| Đường lui | Kiểm tay lại toàn bộ, hoặc nộp rồi chờ kết quả | **Thiếu căn cứ:** AI ghi `KHÔNG KIỂM ĐƯỢC`, người duyệt tự mở mục đó trên GitHub.<br>**Không truy cập được:** kiểm tay cả checklist.<br>**AI trả sai:** theo đánh dấu của người duyệt, ghi ca sai vào bảng M1.<br>**Phát hiện lỗi sau khi nộp:** còn hạn thì sửa và chạy lại W2, hết hạn thì sang W3 |

**Prompt W2 (bản nháp v0, Huy giữ, chốt ngày 19/12/2026):**

```text
Kiểm repo trước khi nộp. Chỉ đọc: không sửa, không đổi tên, không push.
Checklist: <đường dẫn checklist của lab>. Repo: <link repo sẽ nộp>.

1. Clone link repo vào một thư mục tạm, ghi commit hash. Lấy danh sách file bằng
   `git ls-files`. Lấy tên repo từ link. Loại repo và quyền xem lấy bằng `gh repo view`.
2. In bảng, mỗi mục trong checklist đúng một dòng, không gộp, không bỏ:
   | Mục | Tên yêu cầu | Tên đang có | Người duyệt: giống / khác |
   "Tên yêu cầu" chép nguyên văn từ checklist. "Tên đang có" chép nguyên văn từ
   kết quả lệnh. Không có thì ghi KHÔNG CÓ và ghi thêm tên gần giống nhất nếu có.
   Để trống cột cuối, không đánh giá gì trong bảng.
3. Dưới bảng ghi "Số dòng: <số dòng trong bảng>/<số mục trong checklist>".
4. Sau đó mới ghi các dòng bạn thấy khác, rồi kết luận "Đạt" hoặc "Cần sửa".
5. Mục nào lệnh lỗi hoặc checklist không nói rõ thì ghi KHÔNG KIỂM ĐƯỢC. Không đoán,
   không lấy thông tin từ repo khác với link được giao.
```

*Đã chạy thử kỹ thuật ngày 12/12/2026, 2 lượt bằng Claude Code, mỗi lượt dưới 1 phút:* trên chính repo này (không có lỗi tên) AI kết luận "Đạt", trên một bản sao đổi `decision-memo.md` thành `decision_memo.md` AI kết luận "Cần sửa" và chỉ đúng file. Cả hai bảng đủ 6/6 dòng. Lượt thứ hai lộ một kẽ hở: lệnh `gh repo view` lỗi, AI tự lấy thông tin từ repo khác thay vì ghi `KHÔNG KIỂM ĐƯỢC`. Câu cuối của bước 5 được thêm để chặn việc này, **chưa chạy lại**. Hai lượt này chỉ cho thấy prompt chạy được, **không phải baseline M1**, và chưa có người duyệt nào dùng thử.

### W3 · Nộp link và xử lý khi nộp sai (giữ nguyên)

Nhóm không đổi W3, vì form nộp và đơn xin nộp lại do chương trình quy định. Kết quả của W3 phụ thuộc W2: chỉ dán link khi W2 đã ghi "Đạt" cho đúng commit mới nhất. Push thêm sau khi duyệt thì chạy lại W2. Nếu vẫn bị báo sai sau hạn, người nộp gửi đơn cho TA kèm commit hash và bảng đối chiếu, đồng thời báo Linh ghi sự cố M2 trong ngày. Thời gian TA xử lý đơn: chưa biết, Tấn hỏi TA khi gửi checklist đầu tiên.

### Kiểm soát ở ba thời điểm

| Thời điểm | Cơ chế kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | Lab chưa có checklist thì không chạy AI. Checklist phải ghi ngày đối chiếu sau ngày phát đề. AI chỉ được chạy lệnh đọc, không có lệnh sửa hay push. Không dán mật khẩu, khóa API hay nội dung LMS có tên người vào prompt | Nguyễn Huy Tấn (checklist và phiên bản) · người nộp (quyền của AI) | M5. Số lượt chạy AI khi chưa có checklist, phải bằng 0 |
| Khi có đầu ra AI | Số dòng trong bảng phải bằng số mục checklist, thiếu dòng thì chạy lại. Người duyệt đánh dấu trước khi đọc kết luận của AI. Còn một dòng *khác* hoặc `KHÔNG KIỂM ĐƯỢC` chưa xử lý thì không được ghi "Đạt" | Người duyệt thực hiện · Nguyễn Hoàng Huy giữ quy tắc và prompt | M1, M3. Số lượt ghi "Đạt" mà còn dòng trống, phải bằng 0 |
| Sau khi dùng đầu ra | Sau hạn mỗi lab, Linh soát mọi lượt nộp trong pilot, không lấy mẫu vì số lượt ít. Lỗi ghi vào bảng theo dõi pilot và phân loại trong 48 giờ: checklist sai (Tấn sửa), AI sót (Huy sửa prompt), người duyệt bỏ qua (Huy sửa cách duyệt). Cùng một loại lỗi lọt lần thứ hai thì mục đó chuyển sang kiểm tay cho tới khi sửa xong và thử lại | Vũ Gia Linh đóng lỗi | M2, M4. Số lỗi quá 48 giờ chưa phân loại |

**Kiểm thử ba ca:**

- **Ca chuẩn:** checklist đủ, bảng đủ dòng, người duyệt đánh dấu mọi dòng *giống* → ghi "Đạt" kèm commit hash → W3.
- **Ca thiếu dữ liệu:** README và LMS ghi hai mẫu tên repo khác nhau, TA chưa trả lời → checklist "chưa xác nhận" → không dùng AI cho lab đó, người nộp kiểm tay theo README, Tấn giữ câu hỏi với TA.
- **Ca AI trả sai nghe hợp lý:** repo có `feedback-<MSHV>.md`, yêu cầu là `prototype-feedback-<MSHV>.md`, AI vẫn kết luận "Đạt" (đúng ca đã lọt ở Day19) → hai tên nằm cạnh nhau trong bảng, người duyệt đánh dấu *khác* → đổi tên file, push, chạy lại W2 → ghi ca vào bảng M1.

---

## 5. Khối B · Đo lường – Quyết định · *Phụ trách: Vũ Gia Linh* · phút 65–100 · D1, D2

*Tối thiểu 1 chỉ số cấp sản phẩm + 1 cấp workflow. Mỗi `M#` phải được ít nhất một dòng `A#` nhắc tới.*

| `M#` | Cấp | Định nghĩa | Công thức (tử số / mẫu số, đơn vị) | Baseline (giá trị, kỳ đo hoặc `Chưa đo` + kế hoạch) | Target và ngưỡng hành động | Dữ liệu đo (nguồn, trường, tần suất) | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | **Tỉ lệ AI bỏ sót lỗi** (đầu ra AI thô, chưa qua người duyệt): AI kết luận "Đạt" cho repo có lỗi tên repo / tên file / thiếu file | Số ca AI kết luận "Đạt" mà đáp án có ≥1 lỗi ÷ số ca có ≥1 lỗi theo đáp án. Báo dạng `x/n`; chỉ quy ra % khi n ≥ 20. *Theo dõi kèm:* số ca AI báo lỗi nhầm trên các repo đúng (báo nhầm nhiều sẽ đẩy người dùng quay lại kiểm tay, xem M4) | **Chưa đo** trên công cụ thật. Day19 dùng prototype *cố ý* trả sai nên không dùng làm baseline. *Kế hoạch:* Linh dựng bộ test 20 repo giả lập theo checklist chuẩn (10 repo có đúng 1 lỗi cài sẵn, 10 repo đúng), chạy Claude Code với prompt cố định của W2. Dự kiến 19/12/2026 | **Target:** ≤ 1/10 ca bỏ sót. **Sửa:** 2–3/10. **Dừng** dùng AI làm bước kết luận: > 3/10 | Bảng `M1-testset` (ẩn danh): mã ca, loại lỗi cài, kết luận AI, đáp án, có báo nhầm không. Đo lại mỗi khi đổi prompt hoặc checklist, và đầu mỗi chặng 30 ngày | Vũ Gia Linh | Phân loại các ca bị sót theo loại lỗi (tên repo, tên file, thiếu file) và xem AI chép sai cột *tên đang có* hay so sai. Sửa prompt W2 đúng chỗ đó, rồi đo lại trên cùng bộ test. Vẫn > 3/10 thì bỏ AI khỏi bước kết luận W2, kiểm tay theo checklist chuẩn |
| M2 | Workflow | **Tỉ lệ lượt nộp còn lọt lỗi** tới lúc nộp: kết quả cuối mà người học quan tâm | Số lượt nộp mà repo ở commit cuối trước hạn có ≥1 lỗi (sai tên repo, sai tên file, thiếu file bắt buộc) theo checklist chuẩn ÷ tổng số lượt nộp trong kỳ. Đơn vị và quy tắc loại trừ giữ đúng như §1. Ca có đơn xin nộp lại ghi riêng, không gộp vào trung bình. Báo dạng `x/n` | **Chưa đo.** *Kế hoạch:* Linh soát lại repo đã nộp của 3 thành viên cho các lab Day1–Day25, đối chiếu với README đề tương ứng (thêm P01–P03 nếu họ đồng ý). Dự kiến 19/12/2026. *Hạn chế:* chỉ đối chiếu được với README, không thấy yêu cầu trên LMS | **Target:** 0 lượt lọt lỗi trong pilot. **Sửa:** 1 lượt lọt lỗi nhưng sửa kịp, không gây hậu quả. **Dừng:** 1 lượt lọt lỗi đã qua bước duyệt TO-BE và dẫn tới 0 điểm hoặc đơn nộp lại | Bảng theo dõi pilot: mã lượt nộp, lab, commit hash cuối trước hạn, kết quả đối chiếu checklist, loại lỗi, có đơn nộp lại không. Cập nhật sau hạn của mỗi lab | Vũ Gia Linh đo · Nguyễn Huy Tấn xác nhận | Trong 48 giờ, xác định lỗi lọt ở bước nào: checklist sai (sửa theo A2/M5), AI bỏ sót (M1) hay người duyệt bỏ qua (M3). Sửa đúng bước đó trước lab kế tiếp |
| M3 | Workflow | **Tỉ lệ người duyệt chặn được kết luận sai của AI**: đo trực tiếp lớp xác minh mà A1 thiếu | Số phiên người duyệt không chấp nhận kết luận "Đạt" sai và chỉ ra đúng lỗi ÷ số phiên có lỗi cài sẵn được ghi đầy đủ. Phiên không ghi kết quả bị loại khỏi mẫu số | *Tham khảo (AS-IS, prototype Day19, không phải baseline của TO-BE):* **0/2** phiên có ghi chặn được lỗi (P01, P03 giữ "Đạt"). P02 không ghi nên bị loại. **Baseline TO-BE: Chưa đo.** *Kế hoạch:* chạy lại cùng kịch bản lỗi cài sẵn với bước duyệt TO-BE trên ≥ 6 phiên (P01–P03 và ≥ 3 học viên ngoài nhóm; không dùng người trong nhóm vì đã biết lỗi). Dự kiến 26/12/2026 | **Target:** ≥ 5/6 phiên chặn được. **Sửa:** 3–4/6. **Dừng** bước duyệt kiểu này: ≤ 2/6 | Phiếu quan sát (ẩn danh): mã tester, lỗi cài, có mở bảng đối chiếu không, kết luận cuối, thời gian duyệt. Đo ở chặng 0–30 ngày, lặp lại ở chặng 61–90 ngày | Vũ Gia Linh · Nguyễn Huy Tấn quan sát độc lập | Dựa vào phiếu quan sát, tìm bước duyệt bị bỏ qua: không đếm dòng, đọc kết luận của AI trước khi đánh dấu, hay nhìn thấy hai tên nhưng không nhận ra chỗ khác. Sửa đúng bước đó rồi test lại. Nếu vẫn ≤ 2/6 thì thêm bước bạn cùng nhóm kiểm chéo trước khi nộp |
| M4 | Workflow | **Thời gian kiểm một lượt nộp**: công sức của W2, mặt "kiểm tay lại từ đầu" của triệu chứng | Trung vị số phút, từ lúc bắt đầu W2 (đã push bản cuối) tới lúc kết luận "đạt" hoặc "cần sửa", tính trên mỗi lượt nộp. Ghi kèm số vòng kiểm tay | **Chưa đo.** P02 tự ước lượng khoảng 2 tiếng/lab, gộp cả các lần kiểm sau checkpoint, nên chỉ để tham khảo. *Kế hoạch:* 3 thành viên tự bấm giờ theo cách cũ ở lab kế tiếp (Day27) | **Target:** trung vị ≤ 15 phút và ≤ 1 vòng kiểm tay. **Sửa:** > 30 phút. Chỉ xét M4 khi M2 và M3 đạt | Cột giờ bắt đầu, giờ kết thúc và số vòng trong bảng theo dõi pilot. Người nộp tự ghi ở mỗi lượt nộp | Vũ Gia Linh | Rút checklist xuống chỉ còn mục bắt buộc và kiểm tra báo nhầm của AI (M1). **Không** bỏ bước đối chiếu để giảm thời gian |
| M5 | Workflow (điều kiện nền) | **Tỉ lệ lab có checklist nộp bài chuẩn** trước khi học viên bắt đầu W2: đã đối chiếu LMS với README, chỗ lệch đã được TA xác nhận | Số lab có checklist chuẩn sẵn sàng trước khi bắt đầu W2 ÷ số lab trong kỳ pilot. *Kèm số chẩn đoán:* số lab có lệch LMS–README ÷ số lab được đối chiếu | Hiện **chưa có checklist chuẩn nào** (đây chính là phát hiện của A2). Số lab bị lệch: **Chưa đo.** *Kế hoạch:* Tấn đối chiếu README với LMS của 5 lab gần nhất (Day21–Day25). Dự kiến 19/12/2026 | **Target:** 100% lab trong pilot. **Sửa:** có lab thiếu checklist hoặc còn lệch chưa xác nhận | Thư mục checklist của nhóm: mỗi lab một file, ghi nguồn, ngày đối chiếu, chỗ lệch và xác nhận của TA. Kiểm khi đề mỗi lab được phát | Nguyễn Huy Tấn giữ checklist · Vũ Gia Linh đo | Lab nào chưa có checklist chuẩn thì **không** dùng AI kiểm cho lab đó: kiểm tay theo README và hỏi TA về chỗ lệch |

**Lưu ý đọc số:** mẫu pilot nhỏ (3 thành viên cộng P01–P03), nên mọi ngưỡng được viết bằng số đếm `x/n`, không bằng %. Không kết luận khi mẫu số dưới mức đã ghi. Số tham khảo từ Day17/Day19 luôn được ghi rõ là *tham khảo* hoặc *tự ước lượng*, không phải kết quả nhóm đo.

---

## 6. Lộ trình 30–60–90 · *Phụ trách: Nguyễn Hoàng Huy* · phút 65–100 · T3

Ngày 0 là 12/12/2026. Ngưỡng lấy nguyên từ §5 và §7.

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem (`M#`) | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày · tới 11/01/2027 · **đo nền và thử nhỏ** | 1. Tới 19/12: chốt prompt và bước duyệt W2, lập checklist cho lab kế tiếp, đối chiếu README–LMS của Day21–Day25, đo baseline M1 và M2.<br>2. Lab Day27 làm theo cách cũ để bấm giờ M4.<br>3. Tới 26/12: thử bước duyệt trên ≥ 6 phiên (M3).<br>4. Từ lab sau Day27: cả nhóm chạy TO-BE, **vẫn kiểm tay song song** theo checklist | Huy: prompt, bước duyệt<br>Tấn: checklist, hỏi TA<br>Linh: M1, M2, M3, M4 | M1, M2, M3, M5. Baseline M4 | Đủ cả bốn:<br>• baseline M1, M2, M5 đã đo xong<br>• M1 ≤ 1/10<br>• M3 ≥ 5/6<br>• M5 = 100% lab trong kỳ.<br>*Người quyết: Tấn, theo số Linh tổng hợp* | M1 > 3/10 hoặc M3 ≤ 2/6: **Dừng**, kiểm tay theo checklist.<br>Còn lại: **Sửa** đúng bước hỏng, đo lại trong 2 tuần, vẫn kiểm tay song song |
| 31–60 ngày · tới 10/02/2027 · **dùng thật trong pilot** | 1. Bỏ kiểm tay song song, dùng TO-BE cho mọi lượt nộp của nhóm và P01–P03 nếu họ đồng ý.<br>2. Huy ngồi cùng mỗi người ở lượt đầu, ghi chỗ họ bỏ qua bước đánh dấu.<br>3. Linh soát mọi lượt nộp sau hạn từng lab | Huy: hỗ trợ, sửa quy trình<br>Linh: soát lượt nộp<br>Tấn: checklist từng lab | M2, M4, M5. M1 đo lại đầu chặng và khi đổi prompt | Đủ điều kiện **Tiếp tục** ở §7, gồm M2 = 0 lượt lọt lỗi trên ≥ 6 lượt nộp liên tiếp.<br>*Người quyết: Tấn* | Chạm điều kiện Dừng ở §7: **Dừng** ngay, không chờ mốc.<br>Chưa đủ 6 lượt nộp: chưa kết luận, giữ pilot tới khi đủ mẫu, chậm nhất là mốc 90 ngày.<br>Còn lại: **Sửa** rồi đo lại trong 2 tuần |
| 61–90 ngày · tới 12/03/2027 · **kiểm độ bền trước khi mở rộng** | 1. Lặp lại thử nghiệm M3 xem người duyệt còn đối chiếu thật không.<br>2. Tính trung vị M4 và so với baseline Day27.<br>3. Tìm người giữ checklist sau pilot.<br>4. Đóng gói prompt, checklist mẫu và bảng theo dõi cho TA | Linh: M3, M4<br>Tấn: làm việc với TA<br>Huy: đóng gói quy trình | M1–M5 | Đủ điều kiện **Mở rộng** ở §7: điều kiện Tiếp tục còn giữ trên ≥ 15 lượt nộp, M4 ≤ 15 phút, có TA hoặc chương trình nhận giữ checklist.<br>*Người quyết: Tấn đề xuất, TA đồng ý* | Số đạt nhưng không ai nhận giữ checklist: dùng tiếp trong nhóm, **không mở rộng**.<br>M3 giảm dưới 5/6: **Sửa** bước duyệt, thêm kiểm chéo.<br>Chạm điều kiện Dừng: quay về kiểm tay theo checklist |

**Rủi ro của lịch:** nhóm chưa biết còn bao nhiêu lab sau Day26, nên có thể không đủ 6 hoặc 15 lượt nộp. Khi đó mốc được dời, không hạ ngưỡng. Mốc 60 ngày rơi vào dịp Tết (mùng 1 là 06/02/2027), nên Linh chốt số trước 04/02.

---

## 7. Mốc và luật quyết định · *Phụ trách: Vũ Gia Linh* · phút 80–100 · D3

*Thứ tự ưu tiên: rủi ro buộc Dừng → chưa đạt / thiếu bằng chứng thì Sửa → đủ điều kiện mới Tiếp tục.*

| Quyết định | Chỉ số / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động | Người thực hiện | Mốc kiểm lại |
|---|---|---|---|---|---|
| Dừng | Bất kỳ điều kiện nào sau đây: **M2** có 1 lượt lọt lỗi đã qua bước duyệt TO-BE và dẫn tới 0 điểm hoặc đơn nộp lại · **M3** ≤ 2/6 phiên chặn được · **M1** > 3/10 ca bỏ sót | M2: ngay khi phát hiện, sau hạn mỗi lab. M1, M3: sau mỗi đợt test | Ngừng dùng kết luận của AI làm bước quyết định trong W2. Quay về kiểm tay theo checklist chuẩn (vẫn giữ checklist của A2). Ghi lại ca sự cố: lab, loại lỗi, lỗi lọt ở bước nào. Báo cả nhóm và P01–P03 | Nguyễn Huy Tấn thông báo · Vũ Gia Linh ghi sự cố | Chỉ thử lại khi đã sửa đúng bước gây lỗi **và** M1, M3 đạt lại trên bộ test; sớm nhất sau 2 tuần |
| Sửa | Không có điều kiện Dừng, nhưng có một trong các điều kiện: **M1** 2–3/10 · **M3** 3–4/6 · **M2** 1 lượt lọt lỗi đã sửa kịp, không hậu quả · **M5** có lab thiếu checklist hoặc còn lệch chưa xác nhận · baseline M1/M2/M5 chưa đo xong khi tới mốc 30 ngày · **M4** > 30 phút trong khi M2, M3 đạt | Sau mỗi lab, và tại mốc 30 ngày (11/01/2027) | Sửa đúng bước theo cột "Hành động nếu xấu" của chỉ số đó (prompt, cách duyệt, checklist hoặc rút gọn bước), rồi đo lại với cùng định nghĩa ca. Giữ nguyên phạm vi pilot, không mở rộng | Vũ Gia Linh đề xuất · Nguyễn Hoàng Huy sửa workflow · Nguyễn Huy Tấn sửa checklist | Đợt đo kế tiếp, trong vòng 2 tuần |
| Tiếp tục (pilot) | Đạt **tất cả**: **M1** ≤ 1/10 · **M3** ≥ 5/6 · **M2** = 0 lượt lọt lỗi trên ≥ 6 lượt nộp liên tiếp · **M5** = 100% lab trong kỳ. M4 không bắt buộc ở mốc này | Mốc 60 ngày (10/02/2027) | Giữ quy trình TO-BE trong nhóm và P01–P03, tiếp tục ghi bảng theo dõi. Lặp lại test M3 ở chặng 61–90 ngày | Cả nhóm · Vũ Gia Linh tổng hợp số | Mốc 90 ngày |
| Mở rộng | Các điều kiện Tiếp tục vẫn giữ ở mốc 90 ngày, trên ≥ 15 lượt nộp · **M4** trung vị ≤ 15 phút · có TA hoặc chương trình đồng ý giữ checklist chuẩn (người chịu trách nhiệm cho A2) | Mốc 90 ngày (12/03/2027) | Đề xuất với TA chia sẻ checklist chuẩn và bước duyệt W2 cho cả lớp. Bàn giao bảng theo dõi để TA đo M2 trên toàn lớp | Nguyễn Huy Tấn đề xuất với TA | Sau 2 lab đầu tiên khi mở rộng: đo lại M2 trên toàn lớp |

**Khi chỉ số trái chiều:** thứ tự ưu tiên là **M2 (lỗi lọt) và M3 (người duyệt chặn được) → M1 (AI thô) → M4 (thời gian) → lượt dùng AI.** Cụ thể:
- **Nhanh hơn nhưng lọt lỗi nhiều hơn** (M4 tốt, M2 hoặc M3 xấu): áp dụng luật Sửa hoặc Dừng theo M2/M3. Tiết kiệm thời gian không bù được một bài bị 0 điểm.
- **AI thô sai nhiều nhưng người duyệt chặn hết** (M1 xấu, M3 tốt, M2 = 0): vẫn được Tiếp tục pilot vì lớp xác minh đang làm đúng việc. Tuy vậy vẫn phải Sửa prompt, vì người duyệt sẽ mất thời gian (M4) và dần mất tin AI.
- **Lượt dùng AI tăng không bao giờ là lý do để Tiếp tục hay Mở rộng.**

---

## 8. QA trước khi nộp · *Phụ trách: Nguyễn Huy Tấn* · phút 100–120

- [x] Mỗi `A#` nối với ít nhất một `M#`, và mọi `M#` được nhắc đều có trong Khối B. *A1 → M1, M2, M3, M4 · A2 → M5, M2. Khối B có đủ M1–M5, không có `M#` nào đứng riêng.*
- [x] Có cả chỉ số cấp sản phẩm và cấp workflow. *M1 cấp sản phẩm, M2–M5 cấp workflow.*
- [x] Không có số giả. Mọi số đều có đơn vị, mẫu số, kỳ đo và trạng thái đã đo / chưa đo. *Mọi baseline ghi "Chưa đo" kèm người đo, cách đo, ngày dự kiến. Số từ Day17/Day19 ghi rõ là tham khảo hoặc tự ước lượng. Quan sát 2/8 repo ở W1 có ghi hạn chế. Các hạn giờ bàn giao ghi rõ là đề xuất chưa chạy thật.*
- [x] Mọi điểm bàn giao đều có người nhận và đường lui. *W1: Tấn → học viên, Tấn → TA. W2: AI → người duyệt, người duyệt → Tấn. Mỗi điểm có hạn và cách xử lý khi quá hạn. W3 giữ nguyên: thời gian TA xử lý đơn chưa biết và đã ghi việc cần hỏi.*
- [x] Không có tên người hoặc dữ liệu chưa ẩn danh. *Tester chỉ gọi bằng P01–P03. Tên trong dashboard chỉ là thành viên nhóm, ghi với vai trò người phụ trách. Câu trích không có tên người hay MSHV thật.*
- [x] Phản biện chéo: chọn ngẫu nhiên một dòng `A#`, lần sang `M#` rồi sang memo, đi liền mạch không bị đứt. *Đã thử với A1 → M3 (≥ 5/6 · Sửa 3–4/6 · Dừng ≤ 2/6) → §7 → memo §3–§4, ngưỡng khớp nhau. Đã sửa một chỗ lệch trong memo §3: cách người duyệt đánh dấu nay khớp với bước 3 của TO-BE W2 (đánh dấu mọi dòng trước khi đọc kết luận của AI).*

*QA và phản biện chéo: Nguyễn Huy Tấn, 12/12/2026.*
