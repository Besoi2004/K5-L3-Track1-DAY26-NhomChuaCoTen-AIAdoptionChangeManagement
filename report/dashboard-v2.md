# Dashboard Hành Động v2

> **Quy ước nhóm**
> - Mỗi người chỉ sửa phần có tên mình. Pull trước khi push.
> - Mã dùng chung: `W#` (Tấn chốt cùng Huy), `A#` (chỉ Tấn đặt), `M#` (chỉ Linh đặt).
> - Không điền số giả. Số chưa có ghi `Chưa đo` + người đo + cách đo + ngày dự kiến.
> - Hướng dẫn: [docs/02](../docs/02-khoa-pham-vi.md) → [03](../docs/03-chan-doan.md) → [04](../docs/04-thiet-ke-can-thiep.md) → [05](../docs/05-do-luong-va-dashboard.md).

---

## 1. Phạm vi · *Phụ trách: Nguyễn Huy Tấn* · phút 0–12 · P1, P2

- **Công cụ AI và chức năng dùng:** …
- **Nhóm người dùng chính:** …
- **Người quyết định / chịu trách nhiệm dữ liệu / nhận ca chuyển cấp:** …
- **Mục tiêu công việc (khi nào một ca được coi là xong):** …

### Workflow trong phạm vi · *Huy ghi chi tiết, Tấn chốt*

| Mã | Tên workflow | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra / điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | … | … | … | … | … | … |
| W2 | … | … | … | … | … | … |

### Triệu chứng quan sát được

- **Ai, bước nào (`W#`), việc gì đang xảy ra, dấu hiệu nhận biết, phạm vi/kỳ quan sát:** …
- **Đơn vị quan sát (một ca là gì):** …
- **Quy tắc đưa vào / loại ra:** …

---

## 2. Chẩn đoán · quét năm vùng · *Phụ trách: Nguyễn Huy Tấn* (Huy, Linh góp bằng chứng) · phút 12–40 · C1

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Trạng thái (`Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu`) |
|---|---|---|---|
| Sẵn sàng | … | … | … |
| Workflow | … | … | … |
| Con người | … | … | … |
| Tin cậy | … | … | … |
| Đo lường | … | … | … |

**Framework đã chọn và lý do (C3):** … *(chỉ ra nó thay đổi nguyên nhân hoặc thiết kế nào)*

---

## 3. Khối A · Chẩn đoán – Can thiệp · phút 40–65 · C2, C3, T1

*Cột 1–4: Nguyễn Huy Tấn · Cột 5: Nguyễn Hoàng Huy · Cột 6: Nguyễn Gia Linh*

| `A#` | Triệu chứng · vùng · `W#` | Bằng chứng (phép đo/quan sát, phạm vi, mẫu số, hạn chế) | Nguyên nhân gốc (+ chỗ chưa chắc) | Framework và kết quả | Can thiệp: bước thay đổi · owner · dấu hiệu hoàn thành | Chỉ số liên kết `M#` |
|---|---|---|---|---|---|---|
| A1 | … | … | … | … | … | … |
| A2 | … | … | … | … | … | … |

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

## 5. Khối B · Đo lường – Quyết định · *Phụ trách: Nguyễn Gia Linh* · phút 65–100 · D1, D2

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

## 7. Mốc và luật quyết định · *Phụ trách: Nguyễn Gia Linh* · phút 80–100 · D3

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
