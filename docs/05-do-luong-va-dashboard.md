# Nhiệm vụ 4 · Đo lường và hoàn thiện dashboard

**Phút 65–80:** có dashboard v1 và tự hỏi chỉ số có dẫn đến quyết định không. **Phút 80–100:** sửa thành v2 và nối hai khối trước khi viết memo. Bài này dùng bảng Markdown hoặc bảng tính đơn giản; không cần dựng giao diện.

## Khối A · Chẩn đoán và can thiệp

| Thứ tự trường | Cần viết | Tự kiểm |
|---|---|---|
| `A#`, triệu chứng, vùng, workflow | Quan sát thấy việc gì, thuộc vùng và bước nào (`W#`) | Người đọc có biết phải mở workflow nào không? |
| Bằng chứng và nguyên nhân gốc | Ít nhất một căn cứ kiểm được, nguyên nhân giải thích được căn cứ, ghi chỗ chưa chắc | Nếu bỏ tên framework, còn thấy vì sao nhóm chọn nguyên nhân này không? |
| Framework và can thiệp | Lý do chọn khung; thay đổi nào, người phụ trách, dấu hiệu hoàn thành | Can thiệp có thay đúng bước gây nghẽn không? |
| Chỉ số liên kết | Ít nhất một mã `M#` của Khối B cho mỗi dòng `A#` | Chỉ số đổi tốt có cho biết can thiệp đang giúp ích không? |

## Khối B · Đo lường và quyết định

**Mức tối thiểu:** ít nhất 1 chỉ số cấp sản phẩm và 1 chỉ số cấp workflow. Mỗi chỉ số có **baseline, target, dữ liệu đo, owner và hành động khi xấu**. Thêm mã `M#`, công thức, kỳ đo và ngưỡng để người khác đo lại được.

| Trường | Cách điền và lỗi cần tránh |
|---|---|
| Cấp và định nghĩa | **Cấp sản phẩm** đo kết quả trực tiếp của hệ thống AI, như tỷ lệ đầu ra đạt kiểm tra theo tiêu chí xác định. **Cấp workflow** đo cách công việc vận hành hoặc kết quả của nó, như thời gian từ nhận đến hoàn thành hoặc tỷ lệ ca phải làm lại. Không dùng hai tên khác nhau cho cùng một phép đo. |
| Công thức và đơn vị | Với tỷ lệ, viết tử số/mẫu số và ca được tính. Với thời gian, ghi điểm bắt đầu/kết thúc và dùng trung vị hay trung bình. Không để mẫu số bằng 0 biến thành kết quả 0%. |
| Baseline | Ghi giá trị đo trước thay đổi, phạm vi và kỳ đo. Nếu chưa có, ghi `Chưa đo`, người đo, cách lấy mẫu và ngày dự kiến. Không dùng 0 như giá trị thay trống. |
| Target và ngưỡng | Ghi mức cần đạt, mốc so sánh, chiều tốt/xấu và ngưỡng kích hoạt hành động. Mục tiêu kỳ vọng không phải kết quả đã xảy ra. |
| Dữ liệu đo | Nêu hệ thống/bảng ghi hoặc cách quan sát, trường dữ liệu và tần suất. Đây là cách tái kiểm chỉ số, không phải mục liệt kê tài liệu tham khảo. Không đưa log thô chứa dữ liệu nhạy cảm. |
| Owner và hành động nếu xấu | Chỉ rõ vai trò ra tay và việc có thể làm ngay: kiểm lỗi, thu hẹp phạm vi, đổi tuyến hoặc tạm dùng cách cũ. “Tiếp tục theo dõi” một mình không phải hành động khắc phục. |

### Đừng biến dashboard thành bảng lượt dùng

Lượt mở AI có ích để biết công cụ có được tiếp cận. Thêm chỉ số chất lượng, công sức, làm lại hoặc kết quả nghiệp vụ để biết thay đổi có tạo giá trị. Có thể rà theo năm tầng: **sử dụng, hành vi, năng suất, chất lượng/tin cậy, giá trị**. Không bắt buộc đo đủ cả năm; ưu tiên những tầng cần cho quyết định của nhóm.

### So sánh trước và sau đúng cách

- Giữ cùng định nghĩa ca, bước bắt đầu/kết thúc và quy tắc loại trừ giữa các kỳ. Nếu cơ cấu ca thay đổi, tách theo nhóm hoặc ghi hạn chế thay vì gộp và kết luận vội.
- Ghi số ca, kỳ quan sát và điều kiện hợp lệ trước khi xem số. Không chọn lại mẫu theo hướng dễ đạt mục tiêu. Nếu có ca ngoại lệ quan trọng, theo dõi riêng để không bị số trung bình che mất.
- Phân biệt **đầu ra AI thô** với **đầu ra đã được người kiểm tra**. Một hệ thống có nhiều lỗi nhưng được người chặn hết sẽ cho hai kết quả khác nhau; cả hai đều có ý nghĩa.
- Chỉ báo cáo kết quả đo khi đã đo. Nếu lab dừng ở thiết kế pilot, viết trạng thái chưa đo, điều kiện ra quyết định và ngày/người đo tiếp; kết luận khi đó là đề xuất có điều kiện, không phải kết quả pilot.

## Chốt mốc quyết định

Viết quy tắc cho **Tiếp tục / Sửa / Dừng** theo thứ tự ưu tiên: điều kiện rủi ro buộc dừng; kết quả dưới mục tiêu hoặc bằng chứng chưa đủ cần sửa/đo lại; điều kiện đủ mới tiếp tục, và tiếp tục trong pilot khác với mở rộng. Mỗi quy tắc cần chỉ số hoặc sự cố kích hoạt, kỳ đo hoặc thời điểm kích hoạt, hành động, người thực hiện và mốc kiểm tra lại. Khi chỉ số mâu thuẫn, nói rõ ngưỡng chất lượng/rủi ro nào được ưu tiên hơn chỉ số sử dụng hay tốc độ.

## Checkpoint phút 80 và trước khi viết memo

- [ ] Mỗi dòng A nối một hoặc nhiều mã M, mã nào được nhắc cũng có trong bảng đo.
- [ ] Có đủ hai cấp chỉ số. Có thể chỉ ra cách đo và hành động cho một dòng bất kỳ.
- [ ] Nếu số xấu, biết đề xuất gì; nếu chưa có dữ liệu, biết đo gì và không tuyên bố pilot thành công.
- [ ] Dashboard v2 có đủ workflow, lộ trình và hai khối.
- [ ] Chỉ sử dụng dữ liệu được phép dùng và chia sẻ. Ghi rõ đâu là số liệu tham khảo, đâu là kết quả nhóm tự đo. Không trình bày số liệu tham khảo hoặc giả lập như kết quả đo thực tế của nhóm.

**Bước tiếp:** [Nhiệm vụ 5 · Memo và nộp bài](06-memo-va-nop-bai.md).
