# Nhiệm vụ 5 · Memo, phản biện và nộp bài

**Phút 100–120.** Tạo `report/decision-memo.md`, tự soát với dashboard v2 và kiểm tra tệp trước khi nộp. Dashboard vẫn là nơi lưu phần phân tích chi tiết; memo là văn bản ngắn để người quyết định đọc nhanh.

## Viết memo theo năm ý

Mở đầu bằng **Tiếp tục / Sửa / Dừng**, và nói rõ đây là kết luận theo dữ liệu đã đo hay đề xuất có điều kiện. Sau đó viết đủ các ý, có thể gộp thành vài đoạn ngắn:

| Ý | Cần có | Dấu hiệu cần sửa |
|---|---|---|
| 1 · Triệu chứng và nguyên nhân | Ai và workflow nào bị ảnh hưởng, nguyên nhân gốc nào đang xử lý | Mô tả chung “AI chưa hiệu quả”, không chỉ ra quy trình hoặc nguyên nhân |
| 2 · Bằng chứng và framework | Bằng chứng đi trước; giải thích framework đã giúp hiểu hoặc thay đổi điều gì | Chỉ liệt kê tên framework hoặc nhắc một tỷ lệ không biết đo trên bao nhiêu ca |
| 3 · Can thiệp chính | Thay đổi cụ thể tại một bước; người phụ trách và điều kiện hoàn thành | Can thiệp không khớp dòng `A#` nào trong dashboard |
| 4 · Quyết định và căn cứ | Dẫn mã `M#`/mốc đánh giá, so giá trị thực với ngưỡng; nếu chưa đo, nêu điều kiện và giới hạn | Chốt mở rộng chỉ vì tỷ lệ sử dụng cao, dù chất lượng chưa đạt hoặc không có dữ liệu |
| 5 · Việc tiếp theo | Ai làm gì, khi nào, kiểm lại bằng gì, lúc nào thay đổi quyết định | Chỉ ghi “theo dõi thêm”, không biết ai phải thực hiện |

Nếu có nhiều chỉ số trái chiều, chọn một lý do chính để giải thích kết luận và nêu chỉ số nào không phủ định được lý do đó. Nếu nguy cơ chưa kiểm soát, nói rõ phạm vi dừng, đường lui và điều kiện thử lại; không để quyết định “dừng” nghĩa là kết thúc mà không có trách nhiệm bàn giao.

## Phản biện chéo trước khi chốt

Dành vài phút để một người **không viết dashboard** chọn ngẫu nhiên một dòng `A#` và lần sang `M#` rồi đến memo. Khi phản biện, mở đúng dòng trong dashboard hoặc memo; không cần làm slide.

1. Điều gì khiến bạn biết đây là nguyên nhân chứ không chỉ là triệu chứng?
2. Nếu không có quyền dùng một loại dữ liệu hoặc AI trả sai, ca đi đâu và ai duyệt?
3. Ghi rõ ngưỡng nào sẽ làm bạn đổi quyết định. Ngưỡng đó đo trên mẫu nào và vào lúc nào?
4. Nếu kết quả nhanh hơn nhưng phải làm lại nhiều hơn, xử lý ra sao?

## Nộp đúng phiên bản

- [ ] Có hai sản phẩm hoàn chỉnh: dashboard v2 và memo, cùng mô tả một phạm vi và một quyết định.
- [ ] Với từng số dùng để kết luận, kiểm đơn vị, mẫu số, kỳ đo và trạng thái đã đo/chưa đo.
- [ ] Tất cả chuyển cấp quan trọng có người nhận, hành động và cách quay lui.
- [ ] [TEAM.md](../TEAM.md) nằm ở thư mục gốc của fork; danh sách có nhóm trưởng và mọi thành viên, đủ họ tên, MSSV, vai trò và đóng góp. Nhóm trưởng nộp một link fork chung; không nộp repo riêng.
- [ ] Tệp mở được và không có thông tin không được phép công bố.
- [ ] Rà [checklist tự kiểm](../RUBRIC.md), rồi kiểm tra tên repo, quyền xem, link và hạn theo [hướng dẫn nộp bài](../SUBMISSION.md).

**Xong khi:** người đọc memo trả lời được “quyết định gì, vì sao, ai làm gì tiếp” mà không cần hỏi nhóm; người chấm mở được dashboard và đối chiếu quyết định với bằng chứng.
