# Nhiệm vụ 3 · Thiết kế can thiệp

**Phút 40–65.** Ra được workflow trước/sau, phân công người–AI, điểm kiểm soát, tuyến bàn giao và lộ trình 30–60–90 ngày. Phần này hoàn thiện **Khối A**.

## 1. Nối nguyên nhân với một thay đổi cụ thể

Với từng nguyên nhân `A1`, `A2`, ghi **thay đổi tại bước nào, ai thực hiện, điều kiện coi là hoàn thành, chỉ số nào sẽ phản ánh thay đổi**. Một nguyên nhân có thể cần nhiều hành động, nhưng hãy chỉ rõ hành động chính. Nếu biện pháp không xử lý được nguyên nhân nào, bỏ khỏi kế hoạch hoặc ghi rõ nó là việc hỗ trợ, không phải giải pháp chính. Tránh “đào tạo thêm” hay “tối ưu AI” mà không chỉ rõ người, bước và đích.

## 2. Vẽ AS-IS và TO-BE theo cùng đơn vị công việc

Có thể dùng bảng hoặc sơ đồ. Với mỗi workflow trong phạm vi, cho thấy cùng một tình huống đi qua quy trình trước và sau như thế nào; nếu chưa thay đổi một workflow, nói rõ vì sao và tác động phụ thuộc vào đâu.

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Sự kiện nhận việc, tiêu chuẩn hoàn thành | Giữ cùng điểm gốc để đo được trước/sau hoặc giải thích vì sao đổi |
| Từng bước | Ai nhận, xử lý, kiểm tra và gửi đầu ra | Bước nào thay đổi, nơi AI hỗ trợ, người quyết định đầu ra cuối |
| Bàn giao | Chuyển khi nào, chuyển qua đâu | Điều kiện kích hoạt, người chuyển, người nhận, thông tin tối thiểu, thời hạn và phương án quá hạn |
| Đường lui | Đang xử lý ngoại lệ thế nào | AI không đủ căn cứ, không truy cập hoặc trả sai thì dùng cách gì để vẫn hoàn tất an toàn |

Khi giao việc cho AI, tách rõ **tạo nháp** với **phê duyệt**. Với bước tự động hóa, nêu điều kiện rủi ro thấp, quy tắc kiểm tra và cách quay lui. Với quyết định có tác động lớn hoặc ngoại lệ, chốt ai có thẩm quyền và ai chịu trách nhiệm; không giao mặc định cho AI.

## 3. Đặt kiểm soát ở ba thời điểm

| Thời điểm | Thiết kế cần ghi | Câu hỏi để kiểm tra |
|---|---|---|
| **Trước khi AI xử lý** | Giới hạn phạm vi, dữ liệu đầu vào được phép, quyền đọc, dữ liệu và tài liệu còn hiệu lực | Ai theo dõi quyền và phiên bản? Không đủ dữ liệu thì có chặn trước không? |
| **Khi có đầu ra AI** | Điều kiện chất lượng, cách xác minh, khi nào từ chối hoặc chuyển người | Nếu một câu nghe hợp lý nhưng không có căn cứ, công việc đi tiếp hay bị chặn? |
| **Sau khi dùng đầu ra** | QA theo mẫu, kênh báo lỗi, người xử lý, thời hạn và cách thu hồi/cập nhật | Ai đóng lỗi? Lỗi giống nhau xảy ra lần nữa thì tắt bước nào, xử lý thủ công ra sao? |

Mỗi kiểm soát phải có người chịu trách nhiệm và dấu hiệu theo dõi. Nhóm không cần triển khai hệ thống trong lab; cần mô tả cơ chế đủ rõ để một đội khác có thể thử lại.

## 4. Lộ trình 30–60–90 ngày

Ngày 30/60/90 là mốc triển khai đề xuất, **không phải hạn nộp lab**. Tại mỗi mốc ghi: việc phải xong, nhóm/người phụ trách, dữ liệu cần xem, điều kiện qua mốc và việc làm nếu không qua.

| Chặng | Trọng tâm | Hỏi tại mốc đánh giá |
|---|---|---|
| **0–30 ngày** | Khóa phạm vi, đo baseline, xác nhận quyền và kiểm soát, thử nhỏ nếu đủ nền | Vấn đề có thật và đo được chưa? Có đủ điều kiện pilot không? |
| **31–60 ngày** | Kiểm chất lượng đầu ra và hành vi trong công việc, hỗ trợ tại chỗ, sửa điểm vướng | Chất lượng có đủ dùng? Người dùng có làm theo luồng mới? Nếu xấu thì giữ pilot để sửa hay dừng? |
| **61–90 ngày** | So kết quả nghiệp vụ với mục tiêu, chốt người vận hành và rủi ro trước khi mở rộng | Giá trị đã đạt? Có duy trì được? Chỉ mở rộng khi bằng chứng và kiểm soát cùng đạt. |

**Xong khi:** người khác đọc đúng được bước AI làm, ai nhận việc tiếp theo và trường hợp phải chuyển/dừng; mọi biện pháp nối với `A1` hoặc `A2`; mỗi mốc có điều kiện và người quyết định.

**Bị kẹt:** lần lượt đi qua ba ca: ca chuẩn, ca thiếu dữ liệu và ca AI trả sai nghe hợp lý. Chỗ nào nhóm không thống nhất ai xử lý thì bổ sung vai trò và đường lui ở đó.

**Bước tiếp:** [Nhiệm vụ 4 · Đo lường và dashboard](05-do-luong-va-dashboard.md).
