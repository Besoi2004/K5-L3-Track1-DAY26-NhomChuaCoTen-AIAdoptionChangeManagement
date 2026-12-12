# Nhiệm vụ 2 · Chẩn đoán và chọn framework

**Phút 12–40.** Cuối chặng phải có 1–2 nguyên nhân gốc có bằng chứng, đủ để bắt đầu điền Khối A của dashboard.

## Quét cả năm vùng trước khi chọn nguyên nhân

Với mỗi vùng, ghi **tín hiệu đã thấy**, **điều chưa biết**, và đánh dấu `Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu`. Không đánh dấu “không vấn đề” chỉ vì chưa xem dữ liệu.

| Vùng | Câu hỏi chẩn đoán | Dấu vết nên kiểm tra |
|---|---|---|
| **Sẵn sàng** | Có vấn đề và mục tiêu đo được không? Dữ liệu cập nhật, phân quyền đúng và có người vận hành không? | Quyền truy cập, ngày cập nhật, người chịu trách nhiệm, giới hạn chính sách, baseline hiện có |
| **Workflow** | AI ở đúng bước công việc hay bị tách ra? Có nhập lại thông tin hoặc phải đổi công cụ nhiều lần không? | Quan sát một ca từ đầu đến cuối, vị trí bước tra cứu, số bước làm lại, điểm bàn giao |
| **Con người** | Chưa hiểu vì sao đổi, không muốn dùng, chưa biết cách hay chưa làm được trong ca thật? | Hỏi nhiều vai trò, quan sát thao tác và lý do bỏ qua, phân biệt không muốn với không được cấp quyền |
| **Tin cậy** | Ai phát hiện đầu ra sai? Có xác minh, báo lỗi, chuyển người và xử lý lỗi lặp không? | Lỗi qua QA, khả năng truy về căn cứ, ca chuyển cấp, phản hồi được xử lý hay bị bỏ lửng |
| **Đo lường** | Đang đo mức dùng hay chất lượng/kết quả? Có so sánh được trước và sau không? | Trường dữ liệu, đơn vị đo, mẫu số, tiêu chuẩn hoàn thành và mốc chốt quyết định |

## Từ quan sát sang 1–2 nguyên nhân gốc

1. Ghi nguyên văn ý chính của **triệu chứng**, tách khỏi phần diễn giải.
2. Với mỗi nhận định nguyên nhân, tìm ít nhất một bằng chứng: log/dữ liệu sử dụng, quan sát workflow, phỏng vấn ngắn, kết quả QA hoặc tình huống đã được ghi nhận và có căn cứ kiểm chứng. Với quan sát hay phỏng vấn, ghi vai trò và bối cảnh, không ghi tên cá nhân nếu không cần.
3. Kèm bằng chứng cần có **mô tả phép đo hoặc quan sát, thời điểm/phạm vi, đơn vị hoặc mẫu số nếu có, và hạn chế**. Chỉ cần giữ kết quả đã ẩn danh hoặc tóm tắt đủ để kiểm tra, không cần mục tài liệu tham khảo riêng.
4. Hỏi còn cách giải thích nào khác. Nếu chưa phân biệt được, đặt cách kiểm lại hoặc đánh dấu là giả thuyết. Đừng biến một ca đơn lẻ thành kết luận về cả đội.
5. Chọn 1–2 nguyên nhân có tác động lớn, liên quan trực tiếp đến triệu chứng và có thể can thiệp. Đặt mã `A1`, `A2` để nối với can thiệp và chỉ số sau này.

## Chọn công cụ theo câu hỏi cần giải

| Công cụ | Khi dùng | Cách dùng trong bài |
|---|---|---|
| **Readiness Check** | Chưa rõ có đủ điều kiện pilot hoặc mở rộng | Kiểm ba nhóm: mục tiêu, điều kiện nền, khả năng duy trì. Với mỗi nhóm ghi đạt/chưa đạt và căn cứ. Chưa rõ use case hoặc có rủi ro không kiểm soát thì sửa nền trước; có thể pilot trong phạm vi nhỏ khi thiếu hụt xử lý được; chỉ cân nhắc scale nếu pilot đạt ngưỡng và có người vận hành. |
| **Mollick** | Chưa rõ việc nào người giữ, việc nào giao AI và việc nào có thể tự động | Gắn từng bước với `Just Me` (người làm/duyệt), `Delegated` (AI làm, người kiểm), hoặc `Automated` (AI thực hiện trọn bước rủi ro thấp, có tiêu chí và đường lui). Giải thích ít nhất một ranh giới trách nhiệm. |
| **ADKAR** | Người dùng không đổi hoặc không giữ được hành vi | Tách theo nhóm người dùng; xem Awareness, Desire, Knowledge, Ability, Reinforcement theo đúng thứ tự. Nếu dùng thang 1–5, ghi căn cứ từng mức và ưu tiên bậc đầu tiên từ 3 trở xuống. Chưa có dữ liệu thì ghi chưa chấm. Can thiệp đúng bậc trước khi chấm lại; đào tạo không tự giải quyết việc người dùng không muốn dùng hay không thể dùng trong ca thật. |
| **Chuỗi kiểm soát tin cậy** | Lỗi không được chặn hoặc chuyển đúng người | Theo dấu lỗi từ trước, trong và sau khi AI tạo đầu ra; xác định lớp kiểm soát nào đang thiếu, ai chịu trách nhiệm và đo được bằng gì. |
| **Chỉ số và mốc quyết định** | Công cụ có hoạt động nhưng chưa biết có tạo giá trị | Chọn chỉ số ở cấp sản phẩm và workflow; xác định ngưỡng, kỳ đo và hành động. Xem [Nhiệm vụ 4](05-do-luong-va-dashboard.md). |

Chỉ chọn công cụ phù hợp. Không bắt buộc làm đủ Readiness Check, Mollick và ADKAR. Một câu “đã áp dụng framework” không phải bằng chứng; phải chỉ ra nó giúp **giải thích nguyên nhân** hoặc **thay đổi thiết kế** ra sao.

## Checkpoint phút 40

- [ ] Đã quét đủ năm vùng và đánh dấu rõ chỗ chưa có dữ liệu.
- [ ] Mỗi nguyên nhân có ít nhất một bằng chứng liên quan và không lặp lại nguyên văn triệu chứng.
- [ ] Đã chọn công cụ phân tích, giải thích vì sao chọn và biết nó dẫn tới việc gì cần thay đổi.

**Bị kẹt:** nếu chưa chứng minh được nguyên nhân, giữ lại nhận định như giả thuyết và thiết kế cách kiểm tra. Không thêm một framework chỉ để lấp chỗ thiếu dữ liệu.

**Bước tiếp:** [Nhiệm vụ 3 · Thiết kế can thiệp](04-thiet-ke-can-thiep.md).
