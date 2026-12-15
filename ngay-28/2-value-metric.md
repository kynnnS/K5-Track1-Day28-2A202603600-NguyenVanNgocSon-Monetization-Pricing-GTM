# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Đề bài A: 2.100 cuộc tự xong, 900 chuyển người. Có thể phân biệt qua mã cuộc và tác giả trong log Zalo OA, chưa có log gốc để kiểm lại. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | Đề bài A: eval containment 70% cho thấy đa số cuộc tự kết thúc, ca khó cần người. Chưa xác nhận cửa sổ 24 giờ. |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | Trả lời tin nhắn hỗ trợ | Outcome | 0,99 USD/outcome | [Trang giá](https://www.intercom.com/pricing/) | 15/12/2026 |
| Zendesk AI agents | Xử lý yêu cầu không cần chuyển người | Automated Resolution | Ngoài hạn mức của gói, 1,50 USD/lượt khi cam kết số lượng hoặc 2,00 USD/lượt khi trả theo mức dùng | [Trang giá, mục AI agents](https://www.zendesk.com/pricing/) | 15/12/2026 |

Đã đối chiếu hai trang giá chính thức ngày 15/12/2026. Intercom niêm yết giá theo outcome. Với Zendesk, bảng trên dùng hai dòng “Committed automated resolutions” và “Pay-as-you-go resolutions”, tách riêng các lượt đã bao gồm trong gói.

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome, thu theo cuộc AI tự giải quyết và không bị hỏi lại trong 24 giờ.
2. Attribution và autonomy, bằng chứng: Attribution cao nhờ truy được tác giả và sự kiện chuyển ca, autonomy cao theo eval giả định 70% tự xong.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch ma trận vì trung tâm có thể đối soát cuộc tự xong nhưng khó quy đăng ký học cho riêng AI.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
