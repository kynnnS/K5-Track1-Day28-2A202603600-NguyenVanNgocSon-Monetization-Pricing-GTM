# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.820,66đ | cost, B40 |
| Giá sàn (3 ×) | 5.461,99đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.750đ | price, B6 |
| Biên lãi gộp | 68,34% | price, B21 |
| Ngưỡng sống còn | 55,41% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,05 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274,46đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm nhận 900 ca chuyển vì có quyền xử lý ngoại lệ, startup vẫn trả QA cho 150 cuộc.

Đề bài A: API 2.012.400đ + retry 160.992đ + hạ tầng 1.200.000đ + QA 450.000đ = 3.823.392đ. B cộng 900 × 6 phút × 60.000đ/giờ ÷ 60 = 5.400.000đ, nâng sàn lên 13.176,27đ/cuộc, vượt trần nhân công.

## Giá trần: chọn cách nào

- Lý do chọn: Đề bài A: lương 18 triệu cho khoảng 9–12,6 triệu đồng/tháng, học phí kỳ vọng 324 triệu cho khoảng 32,4–81 triệu, hai trần lệch 68,4 triệu. Giám đốc kiểm được bảng lương, còn 180 lịch × 30% × 6 triệu chưa chứng minh doanh thu tăng thêm nhờ AI.

Giả định: chọn 5.750đ vì gần trung điểm sàn và trần, dễ báo giá · sẽ đo bằng hợp đồng trả phí và giờ trực tiết kiệm. Theo quy tắc lab, sàn bằng 3 lần chi phí. Ở 2.100 cuộc, phí 12.075.000đ để lại 525.000đ trước trần. Cần kiểm lại nếu lượng cuộc tăng.

## Ngưỡng sống còn

- Một câu: Với 3.000 cuộc và chi phí A cố định, cần containment 55,41% để đạt biên 60%, eval 70% dư 14,59 điểm phần trăm.
