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
| A1 | Kết luận "Đạt" của AI được chấp nhận mà không đối chiếu, nên lỗi sai tên lọt tới lúc nộp. Học viên cẩn thận thì ngược lại, không tin hẳn và kiểm tay toàn bộ · **Tin cậy** · W2 | **Quan sát test Day19**, 3 phiên, 3/12, repo giả lập có 1 file sai tên cài sẵn: AI kết luận sai (Thấp) bị giữ nguyên ở **2/3** phiên (P01, P03), phiên P02 không ghi. P01 mở căn cứ nhưng vẫn giữ Đạt, P03 không mở căn cứ. **Phỏng vấn Day17:** P02 kiểm bằng agent rồi kiểm tay, khoảng 2 tiếng/lab (tự ước lượng). *Hạn chế:* 3 người cùng khóa, prototype chứ không phải công cụ thật, lỗi do nhóm cài | Ở bước duyệt kết quả của W2 **không có bước xác minh bắt buộc**: AI chỉ đưa ra kết luận và nhãn độ tin cậy, không đặt cạnh nhau *tên yêu cầu* và *tên đang có* để người duyệt thấy chỗ khác. Điều này giải thích cả hai mặt của triệu chứng: người tin AI thì để lọt lỗi, người không tin thì phải kiểm lại từ đầu. *Chưa chắc:* P01 giữ Đạt có thể vì không biết quy tắc đặt tên (vùng Con người), chưa tách được hai khả năng này | Chuỗi kiểm soát tin cậy: lớp bị thiếu là *khi có đầu ra AI*. Vì vậy can thiệp phải đặt ở bước duyệt, không phải đào tạo | … | … |
| A2 | AI kiểm theo yêu cầu do học viên tự dán vào, trong khi hai nguồn yêu cầu (LMS, README) lệch nhau · **Sẵn sàng** · W1, W2 | **Phỏng vấn Day17:** P01 nói hướng dẫn trên LMS và README không nhất quán, từng sai tên repo ở LP 1 và phải làm đơn tạo lại repo. *Hạn chế:* mới có **1/3** người nêu. Chưa đếm số lab bị lệch | Không có **một nguồn yêu cầu nộp bài chuẩn, có người chịu trách nhiệm**, để làm đầu vào cho AI. Đầu vào sai hoặc thiếu thì AI vẫn trả "Đạt" một cách nhất quán. *Chưa chắc:* đây là **giả thuyết** có 1 bằng chứng. Cần kiểm thêm bằng cách đối chiếu README và LMS của vài lab gần nhất | Readiness Check: điều kiện nền "dữ liệu đầu vào" **chưa đạt**, nên phải sửa nền trước rồi mới mở rộng | … | … |

---

## 4. Workflow trước / sau · *Phụ trách: Nguyễn Hoàng Huy* · phút 40–65 · T1, T2

### W1 · …

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | … | … |
| Từng bước (ai nhận, xử lý, kiểm, gửi) | … | … |
| Phân vai người–AI (Just Me / Delegated / Automated) | … | … |
| Bàn giao (điều kiện, người chuyển, người nhận, thông tin tối thiểu, hạn, quá hạn thì sao) | … | … |
| Đường lui (AI thiếu căn cứ / không truy cập / trả sai) | … | … |

### W2 · …

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | … | … |
| Từng bước | … | … |
| Phân vai người–AI | … | … |
| Bàn giao | … | … |
| Đường lui | … | … |

### Kiểm soát ở ba thời điểm

| Thời điểm | Cơ chế kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | … | … | … |
| Khi có đầu ra AI | … | … | … |
| Sau khi dùng đầu ra | … | … | … |

**Kiểm thử ba ca:** ca chuẩn: … · ca thiếu dữ liệu: … · ca AI trả sai nghe hợp lý: …

---

## 5. Khối B · Đo lường – Quyết định · *Phụ trách: Vũ Gia Linh* · phút 65–100 · D1, D2

*Tối thiểu 1 chỉ số cấp sản phẩm + 1 cấp workflow. Mỗi `M#` phải được ít nhất một dòng `A#` nhắc tới.*

| `M#` | Cấp | Định nghĩa | Công thức (tử số / mẫu số, đơn vị) | Baseline (giá trị, kỳ đo hoặc `Chưa đo` + kế hoạch) | Target và ngưỡng hành động | Dữ liệu đo (nguồn, trường, tần suất) | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | … | … | … | … | … | … | … |
| M2 | Workflow | … | … | … | … | … | … | … |

---

## 6. Lộ trình 30–60–90 · *Phụ trách: Nguyễn Hoàng Huy* · phút 65–100 · T3

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem (`M#`) | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | … | … | … | … | … |
| 31–60 ngày | … | … | … | … | … |
| 61–90 ngày | … | … | … | … | … |

---

## 7. Mốc và luật quyết định · *Phụ trách: Vũ Gia Linh* · phút 80–100 · D3

*Thứ tự ưu tiên: rủi ro buộc Dừng → chưa đạt / thiếu bằng chứng thì Sửa → đủ điều kiện mới Tiếp tục.*

| Quyết định | Chỉ số / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động | Người thực hiện | Mốc kiểm lại |
|---|---|---|---|---|---|
| Dừng | … | … | … | … | … |
| Sửa | … | … | … | … | … |
| Tiếp tục (pilot) | … | … | … | … | … |
| Mở rộng | … | … | … | … | … |

**Khi chỉ số trái chiều:** … *(ví dụ: chất lượng/rủi ro ưu tiên hơn tốc độ hay lượt dùng)*

---

## 8. QA trước khi nộp · *Phụ trách: Nguyễn Huy Tấn* · phút 100–120

- [ ] Mỗi `A#` nối với ít nhất một `M#`, và mọi `M#` được nhắc đều có trong Khối B.
- [ ] Có cả chỉ số cấp sản phẩm và cấp workflow.
- [ ] Không có số giả. Mọi số đều có đơn vị, mẫu số, kỳ đo và trạng thái đã đo / chưa đo.
- [ ] Mọi điểm bàn giao đều có người nhận và đường lui.
- [ ] Không có tên người hoặc dữ liệu chưa ẩn danh.
- [ ] Phản biện chéo: chọn ngẫu nhiên một dòng `A#`, lần sang `M#` rồi sang memo, đi liền mạch không bị đứt.
