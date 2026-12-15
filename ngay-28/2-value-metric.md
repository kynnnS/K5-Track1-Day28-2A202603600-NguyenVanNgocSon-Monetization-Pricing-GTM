# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Đề bài A: 2.100 cuộc tự xong, 900 chuyển người. Có thể phân biệt qua mã cuộc và tác giả trong log Zalo OA, chưa có log gốc để kiểm lại. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | Đề bài A: eval containment 70% cho thấy đa số cuộc tự kết thúc, ca khó cần người. Chưa xác nhận cửa sổ 24 giờ. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | Trả lời tin nhắn hỗ trợ | Outcome | 0,99 USD/outcome | [Trang giá](https://www.intercom.com/pricing/) | 15/12/2026 |
| Zendesk AI agents | Xử lý yêu cầu không cần chuyển người | Automated Resolution | Không công bố đơn giá mỗi lượt trên trang giá, cần hỏi báo giá | [Trang giá, mục AI agents](https://www.zendesk.com/pricing/) | 15/12/2026 |

Ngày tra trong bảng là ngày AI đối chiếu nguồn chính thức. Bước kiểm tra cá nhân còn lại — **TÔI TỰ MỞ LINK ĐỂ XÁC MINH GIÁ VÀ NGÀY TRA**

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome, thu theo cuộc AI tự giải quyết và không bị hỏi lại trong 24 giờ.
2. Attribution và autonomy, bằng chứng: Attribution cao nhờ truy được tác giả và sự kiện chuyển ca, autonomy cao theo eval giả định 70% tự xong.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch ma trận vì trung tâm có thể đối soát cuộc tự xong nhưng khó quy đăng ký học cho riêng AI.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
