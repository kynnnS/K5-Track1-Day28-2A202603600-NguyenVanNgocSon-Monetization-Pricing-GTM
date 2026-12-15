# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Có. Quy trình đề xuất chỉ cho phép báo học phí theo bảng còn hiệu lực và xác nhận chỗ khi có mã lịch. Thiếu nguồn hoặc phụ huynh phản đối thì chuyển người. Nếu báo sai, trưởng ca dừng chủ đề, đính chính với gia đình và yêu cầu startup rà log, hoàn phí cuộc sai, kiểm thử lại trước khi bật.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Đề xuất cấm dùng tin nhắn, số điện thoại phụ huynh và thông tin học sinh để huấn luyện. Chưa xác minh điều khoản lưu giữ của nhà cung cấp mô hình. Trước khi dùng dữ liệu thật, cần ký thỏa thuận, che định danh và giới hạn quyền đọc cho người trực cùng QA.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Đề xuất để trung tâm sở hữu tài khoản OA và fanpage, đồng bộ lịch và nhật ký chuyển ca vào kho do trung tâm quản lý. Khi ngừng dịch vụ, quản trị viên xuất CSV, thu hồi quyền tích hợp và yêu cầu xác nhận xóa bản sao. Chưa diễn tập phục hồi hoặc chốt hạn xóa bản sao lưu.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Trưởng QA kiểm lại 70% theo quy tắc 24 giờ, tách ca im lặng và ca đúng trước 18/12/2026. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Trưởng vận hành chốt quyền dừng, trách nhiệm đính chính và điều khoản dữ liệu trước 19/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Trưởng kỹ thuật thử khóa báo giá sai, chuyển người và phục hồi CSV trước 21/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Đề bài A: bảng Excel cho chi phí 1.820,66đ/cuộc và biên 68,34%. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Trưởng dữ liệu dựng cảnh báo containment và thời gian phản hồi trước 22/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản mẫu dưới đây tách lịch ngoài giờ, học phí và tốc độ phản hồi, chưa có dữ liệu thực đo. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Lịch học thử đặt ngoài giờ | 81 lịch | Cho biết nhu cầu cần trực tối |
| Học phí kỳ vọng từ nhóm này | 145.800.000đ | Ước tính quy mô cơ hội, chưa phải tiền thu thêm |
| Tin nhắn tối được AI trả lời trong 1 phút | 90% | Theo dõi nguy cơ mất khách khi chờ |
| Tư vấn viên trả lời trong 1 phút cùng khung giờ | 60% | So tốc độ ở ca có lượng tin tương đương |

Đề bài A: 180 lịch × 45% = 81 lịch, nhân 30% × 6.000.000đ = 145.800.000đ. Giả định: tỷ trọng lịch và tỷ lệ đăng ký giống toàn tháng vì chưa có dữ liệu theo ca · sẽ đo bằng ghép giờ đặt lịch với biên lai.

Giả định: 90% và 60% là kịch bản minh họa vì người trực có thể phải xếp hàng xử lý nhiều cuộc · sẽ đo bằng dấu thời gian tin đến và câu trả lời có nội dung đầu tiên, loại tin chào tự động. Giả định: các hạn trên ưu tiên kiểm lỗi trước khi mở thử · sẽ đo bằng biên bản nghiệm thu.
