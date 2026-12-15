# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng chú thích khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI quản lý tin nhắn tuyển sinh. | Phần mềm | Giám đốc trung tâm | Phí chatbot hiện dùng |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn cho trung tâm tiếng Anh cả ngày, ưu tiên ca tối, trả lời câu hỏi thường gặp và đặt lịch học thử. | Nhân sự | Giám đốc trung tâm | Lương tư vấn viên ca tối |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Giám đốc có thể so phí với giờ trực thực sự giảm trên bảng phân ca. Ngân sách phần mềm đã có chatbot cạnh tranh, còn ca tối có khoản lương rõ ràng để đối chiếu.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời ngay khi phụ huynh hỏi học phí và giữ chỗ học thử, nhất là 18h–23h và cuối tuần (Đề bài A: 45% hội thoại). |
| 2. Hôm nay ai làm | Đề bài A: hai tư vấn viên ca tối. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề bài A: 2 × 9.000.000đ = 18.000.000đ/tháng. Khách có thể bỏ đi khi tin nhắn tối không ai trả lời, chưa biết số mất thực tế. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm duyệt ngân sách nhân sự và lịch trực. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Tra học phí, lịch khai giảng và hướng dẫn kiểm tra trình độ | Sản phẩm nhận | Chỉ theo tài liệu đã duyệt |
| Đặt lịch học thử | Sản phẩm nhận | Chỉ xác nhận khi lịch trả về mã đặt chỗ |
| Ca khó, khiếu nại, ngoại lệ hoặc yêu cầu gặp người | Vẫn để người | Chuyển kèm lịch sử cho tư vấn viên trung tâm |

## Định nghĩa một job

- Một job là: Một hội thoại có mã duy nhất được AI trả lời đúng phạm vi và đóng, không có người tham gia hay sự kiện chuyển người, không có tin hỏi lại từ cùng khách trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có, tư vấn viên bớt một cuộc cần xử lý. |
| Đếm tự động được không? Đếm bằng gì? | Đối soát mã cuộc, mã khách, người gửi, nguồn trả lời, trạng thái đóng và thời điểm nhắn lại trên Zalo OA hoặc fanpage với nhật ký chuyển ca. |
| Viết thành câu chặt được không? | Chỉ xuất hóa đơn sau cửa sổ chờ, loại ca sai khi QA phát hiện và khấu trừ nếu đã thu. |

Giả định: chờ 24 giờ vì phụ huynh có thể quay lại tối hôm sau · sẽ đo bằng phân bố thời gian hỏi lại. Đề bài A: mô hình tính cả 3.000 cuộc, không chỉ ca tối. Cần kiểm tra quyền duyệt chi và giờ công giảm qua phỏng vấn giám đốc.
