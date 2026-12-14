# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Bài A · Keeply. Số gốc lấy từ **Khối 1** của đề: giá 99.000đ/tháng · chi phí AI trung bình 28.000đ/người trả tiền/tháng · 10% người trả tiền dùng nặng nhất tốn 85.000đ/tháng · người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

Không dùng nhãn NGÀNH: repo không có số benchmark của deck Day 27 và tôi không bịa số ngành. Chỉ số nào không suy được từ Khối 1 thì để TỰ ĐO.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Khối 1 không có số nào nối kích hoạt với tiền, nên đặt một con số lúc này là đoán; đo 2 cohort tuần rồi lấy làm mốc. |
| L2 | Giữ chân tuần 4 của người trả tiền | ≥ 94,4% | 91,6–94,4% | < 91,6% | TỰ TÍNH: xem phép tính L2 | Nếu người bỏ dùng ở tuần 4 sẽ huỷ ở kỳ gia hạn, thì tỷ lệ bỏ dùng chính là trần rời bỏ của G1, nên L2 lấy đúng 1 − ngưỡng G1. |
| L3 | Tỷ lệ người trả tiền dùng nặng | ≤ 11,5% | 11,5–19,5% | > 19,5% | TỰ TÍNH: xem phép tính L3 | Trên 11,5% người dùng nặng thì chi phí AI trung bình vượt 29.000đ và hoàn vốn quá 6 tháng; đỏ đặt ở nửa đường tới mức đỏ của O3 để đèn sớm bật trước O3. |
| O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 12/02/2027 | CAC trong Khối 1 đã tính trên người trả tiền nên không suy ngược được chuyển đổi cần bao nhiêu; cần 2 cohort đủ 30 ngày mới có mốc thật. |
| O2 | CAC mỗi người trả tiền | ≤ 422.000đ | 422.000–497.000đ | > 497.000đ | TỰ TÍNH: xem phép tính O2 | 422.000đ là CAC lớn nhất còn giữ LTV/CAC ≥ 3 ở mức rời bỏ 5,6%; trên 497.000đ thì hoàn vốn quá 7 tháng, trễ hơn mục tiêu cả một tháng. |
| O3 | Chi phí AI trung bình mỗi người trả tiền | ≤ 29.000đ/tháng | 29.000–39.000đ | > 39.000đ | TỰ TÍNH: xem phép tính O3 | 29.000đ là chi phí AI lớn nhất để hoàn vốn CAC 420.000đ trong 6 tháng; trên 39.000đ thì hoàn vốn quá 7 tháng. |
| G1 | Tỷ lệ rời bỏ tháng của người trả tiền | ≤ 5,6% | 5,6–8,4% | > 8,4% | TỰ TÍNH: xem phép tính G1 | 5,6% là mức rời bỏ cao nhất còn giữ LTV/CAC ≥ 3 khi tính LTV trên lãi gộp; trên 8,4% thì LTV/CAC dưới 2, mỗi đồng quảng cáo thêm bắt đầu đốt runway. |
| G2 | Biên lãi gộp trên người trả tiền | ≥ 70,7% | 60,6–70,7% | < 60,6% | TỰ TÍNH: xem phép tính G2 | Là cùng ranh giới của O3 quy ra phần trăm doanh thu, để báo cáo tài chính tháng đọc được cùng một ngưỡng với đội kỹ thuật. |

## Phép tính TỰ TÍNH

Nền chung: lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ. LTV tính trên lãi gộp (không trên doanh thu), LTV = lãi gộp tháng ÷ tỷ lệ rời bỏ tháng.

### G1

- LTV cần cho LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ
- Số tháng khách phải ở lại = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Rời bỏ tháng tối đa = 1 ÷ 17,75 ≈ 5,63% → **Xanh ≤ 5,6%** (làm tròn xuống cho chặt)
- Mức đỏ chọn ở LTV/CAC = 2: LTV = 2 × 420.000 = 840.000đ → 840.000 ÷ 71.000 ≈ 11,83 tháng → 1 ÷ 11,83 ≈ 8,45% → **Đỏ > 8,4%**
- Vì sao LTV/CAC = 2 là đỏ: lúc đó lãi gộp cả đời một khách chỉ trả được CAC và thêm một CAC nữa cho toàn bộ chi phí cố định (lương, hạ tầng, người dùng miễn phí), quá mỏng để tiếp tục mua khách bằng quảng cáo.

### L2

- Giả định (sẽ kiểm lại sau 2 cohort): người trả tiền không tạo biên bản nào ở tuần 4 sẽ huỷ ở kỳ gia hạn; người còn dùng gần như không huỷ trong tháng đầu.
- Khi đó rời bỏ tháng 2 ≈ 1 − L2, nên L2 tối thiểu = 1 − 5,6% = 94,4% → **Xanh ≥ 94,4%**
- Đỏ theo đỏ của G1: L2 = 1 − 8,4% = 91,6% → **Đỏ < 91,6%**
- Kiểm lại: sau 2 cohort, đo P(huỷ | không dùng tuần 4). Nếu chỉ một phần người bỏ dùng thật sự huỷ thì nới ngưỡng theo hệ số đó và ghi vào AI log; không nới vì đèn đỏ.

### O3

- Mục tiêu hoàn vốn ≤ 6 tháng ⇒ lãi gộp mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → **Xanh ≤ 29.000đ** (đang 28.000đ, chỉ còn 1.000đ đệm)
- Kiểm chéo với LTV: 70.000 ÷ 0,056 = 1.250.000đ; 1.250.000 ÷ 420.000 ≈ 2,98 ≈ 3, khớp G1
- Đỏ ở hoàn vốn 7 tháng (trễ một tháng so với mục tiêu): lãi gộp = 420.000 ÷ 7 = 60.000đ → chi phí AI = 99.000 − 60.000 = 39.000đ → **Đỏ > 39.000đ**

### L3

- Chi phí của 90% người còn lại = (28.000 − 10% × 85.000) ÷ 90% = 19.500 ÷ 0,9 ≈ 21.667đ
- Chi phí trung bình theo tỷ lệ dùng nặng p = 21.667 + p × (85.000 − 21.667) = 21.667 + p × 63.333
- Xanh: trung bình ≤ 29.000đ ⇒ p ≤ (29.000 − 21.667) ÷ 63.333 ≈ 11,58% → **Xanh ≤ 11,5%** (đang 10%)
- Đỏ: đặt ở nửa đường giữa xanh và đỏ của O3, (29.000 + 39.000) ÷ 2 = 34.000đ ⇒ p = (34.000 − 21.667) ÷ 63.333 ≈ 19,47% → **Đỏ > 19,5%**
- Vì sao nửa đường: L3 là đèn sớm của O3; nếu đỏ cùng mức O3 (p ≈ 27,4%) thì nó bật cùng lúc, mất tác dụng báo trước. Giả định: người dùng nặng vẫn tốn ≈ 85.000đ như Khối 1.

### O2

- CAC tối đa để LTV/CAC ≥ 3 ở rời bỏ 5,6%: LTV = 71.000 ÷ 0,056 ≈ 1.267.857đ → 1.267.857 ÷ 3 ≈ 422.619đ → **Xanh ≤ 422.000đ**
- CAC tối đa để hoàn vốn ≤ 6 tháng = 6 × 71.000 = 426.000đ (lỏng hơn, nên lấy 422.000đ làm ranh)
- Đỏ ở hoàn vốn 7 tháng: 7 × 71.000 = 497.000đ → **Đỏ > 497.000đ** (lúc đó LTV/CAC ≈ 1.267.857 ÷ 497.000 ≈ 2,55)

### G2

- Xanh: lãi gộp 70.000đ (xem O3) ÷ 99.000đ ≈ 70,7% → **Xanh ≥ 70,7%**
- Đỏ: lãi gộp 60.000đ ÷ 99.000đ ≈ 60,6% → **Đỏ < 60,6%**
- Hiện theo Khối 1: 71.000 ÷ 99.000 ≈ 71,7%, chỉ cao hơn ranh xanh 1 điểm phần trăm.
