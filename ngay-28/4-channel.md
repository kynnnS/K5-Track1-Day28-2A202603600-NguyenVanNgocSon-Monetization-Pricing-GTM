# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h30 tối thứ Bảy |
| Khách đang làm gì | Phụ huynh vừa xem quảng cáo, hỏi học phí và muốn đặt lịch học thử trước khi chọn nơi khác. |
| Đang nhìn vào app, kênh nào | Zalo OA của trung tâm. |

Giả định: chọn 21h30 vì thuộc khung tối của đề · sẽ đo bằng log tin đến theo giờ.

## Điểm nhúng

- Sản phẩm nằm ở: Hộp thư Zalo OA và fanpage hiện có, kèm nút chuyển tư vấn viên và lịch trống của trung tâm.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.075.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 464,42 | channel, B14 |
| Ngân sách CAC | 99.019.296đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,96 | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 54,77% | channel, B18 |

- Kết luận vùng chết: 464,42 USD/tháng nằm trong khoảng 50–1.000 USD của lab. Khó tự mua vì cần duyệt dữ liệu, nên phải kiểm thời gian thu hồi chi phí bán.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Sales-led
- Lý do bằng số: Đề bài A: bán trực tiếp giữ biên 68,34%, lãi gộp 8.251.608đ/tháng, hoàn 25 triệu sau khoảng 3,03 tháng nếu giữ khách. Ngân sách 12 tháng gấp 3,96 lần CAC. EduManager có 1.200 trung tâm nhưng lấy 30%, biên 54,77% dưới mục tiêu 60%. Gặp giám đốc để cùng xem các cuộc tối bị bỏ lỡ.
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Học từ 2 trung tâm | Nhà sáng lập | Cùng trực tối, đối chiếu ca chuyển và số giờ công trước và sau |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 5 trung tâm trả phí | Trưởng kinh doanh | Bán trực tiếp cho trung tâm có ca tối, xem CAC và cảnh báo khi containment dưới 55,41% ở mức tải mẫu |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | 5 khách gia hạn với biên ≥60% | Giám đốc | Chỉ sang ngách khác khi kiểm hóa đơn và lãi gộp từng khách |

Giả định: học với 2 nơi vì có thể theo sát từng ca, tăng lên 5 để thử lặp lại cách bán trong cùng ngách · sẽ đo bằng CRM, hợp đồng và gia hạn. Mốc 60% theo lab.
