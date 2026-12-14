# Trạm 3 · Ngưỡng

Sản phẩm: Keeply (bài A, B2C). Số đầu vào lấy từ **Khối 1** của đề ([docs/02](../docs/02-bon-de.md)): giá 99.000đ/tháng · chi phí AI 28.000đ/người trả tiền/tháng · nhóm 10% nặng nhất 85.000đ · người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 4 | ≥ 45% | 20,5% đến < 45% | < 20,5% | TỰ TÍNH: xem phép tính L1 | Dưới 20,5% thì LTV nhỏ hơn CAC, tức càng mua thêm khách càng lỗ; từ 45% thì LTV/CAC đạt khoảng 2 ngay cả khi người rời tuần 4 chỉ trả đúng một tháng. |
| L2 | Kích hoạt tuần đầu | ≥ 65% | 45% đến < 65% | < 45% | TỰ TÍNH: xem phép tính L2 | Người chưa có biên bản đầu tiên thì khó quay lại tuần 4, nên kích hoạt dưới 45% là L1 gần như hết đường lên xanh. |
| L3 | Chi phí AI nhóm 10% nặng nhất | ≤ 85.000đ | > 85.000đ đến 95.000đ | > 95.000đ | TỰ TÍNH: xem phép tính L3 | Trên 95.000đ thì riêng nhóm này đủ đẩy hoàn vốn của cả công ty quá 6 tháng; 85.000đ là mức Khối 1, nơi hoàn vốn còn vừa đạt. |
| O1 | Chi phí AI mỗi người trả tiền | ≤ 29.000đ | > 29.000đ đến 39.000đ | > 39.000đ | TỰ TÍNH: xem phép tính O1 | 29.000đ là mức cao nhất còn hoàn vốn trong 6 tháng; 39.000đ làm hoàn vốn thành 7 tháng, trễ mục tiêu trọn một kỳ gia hạn. |
| O2 | Tỷ trọng người trả tiền | ≥ 9,5% | 5% đến < 9,5% | < 5% | TỰ TÍNH: xem phép tính O2 | Dưới 5% thì mỗi người trả tiền phải nuôi khoảng 19 người miễn phí, và LTV/CAC rơi xuống dưới 1 dù tỷ lệ huỷ vẫn đạt mục tiêu. |
| O3 | CAC mỗi người trả tiền mới | ≤ 426.000đ | > 426.000đ đến 497.000đ | > 497.000đ | TỰ TÍNH: xem phép tính O3 | 426.000đ là đúng 6 tháng lãi gộp, 497.000đ là 7 tháng; CAC 420.000đ hôm nay chỉ cách mép xanh 6.000đ. |
| G1 | Tỷ lệ huỷ hằng tháng | ≤ 5,6% | > 5,6% đến 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | 5,6% cho LTV/CAC = 3; quá 8,5% thì LTV/CAC dưới 2, phần dư sau CAC không đủ bù chi phí nuôi người miễn phí. |
| G2 | Lãi gộp sau khi nuôi người miễn phí | ≥ 52% | 24% đến < 52% | < 24% | Xanh NGÀNH: ICONIQ State of AI, bản 01/2026, lãi gộp sản phẩm AI trung bình dự kiến 2026 khoảng 52% ([đọc qua SaaStr](https://www.saastr.com/iconiqs-latest-state-of-ai-report-the-10-most-important-data-points-for-saas-founders)) · kiểm tra 14/12/2026. Đỏ TỰ TÍNH: xem phép tính G2 | Xanh là bằng trung bình ngành chứ chưa phải giỏi; dưới 24% là mức mà O2 đỏ và tiền lãi cả đời khách không trả nổi CAC. |

## Phép tính TỰ TÍNH

Số gốc dùng chung, đều từ Khối 1:

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Hoàn vốn CAC hiện tại = 420.000 ÷ 71.000 ≈ 5,9 tháng, sát trần mục tiêu 6 tháng
- LTV tính trên lãi gộp, không tính trên doanh thu

### G1

- Muốn LTV/CAC = 3: khách ở lại 3 × 420.000 ÷ 71.000 ≈ 17,75 tháng
- Tỷ lệ huỷ tối đa = 1 ÷ 17,75 ≈ 5,6%/tháng → mép xanh
- LTV/CAC = 2: 71.000 ÷ (2 × 420.000) ≈ 8,5%/tháng → mép đỏ
- Vì sao đỏ ở 2 chứ không ở 1: ở 8,5% khách ở lại 1 ÷ 0,085 ≈ 11,8 tháng và còn dư 420.000đ sau CAC. Số dư này chỉ nuôi được 420.000 ÷ 2.500 = 168 tháng-người miễn phí, tức 168 ÷ 11,8 ≈ 14 người miễn phí cho mỗi người trả tiền. Nuôi nhiều hơn là hết lãi.
- Đối chiếu ngành, không dùng làm ngưỡng: RevenueCat 2026, app AI gói tháng giữ 6,1% sau 12 tháng ([đọc qua PPC Land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/), kiểm tra 14/12/2026). Nếu huỷ đều, mức đó là 1 − 0,061^(1/12) ≈ 20,8%/tháng. Keeply mà giống trung vị ngành thì LTV/CAC = 71.000 ÷ 0,208 ÷ 420.000 ≈ 0,8. Mục tiêu 3 vì thế rất khó, và không được lấy trung vị ngành làm đích.

### L1

- Chia khách làm hai nhóm: tỷ lệ r còn dùng ở tuần 4, huỷ 4%/tháng, ở lại 1 ÷ 0,04 = 25 tháng; phần (1 − r) còn lại chỉ trả 1 tháng
- Số tháng trung bình = 25r + (1 − r) = 1 + 24r
- LTV/CAC = 1 cần 420.000 ÷ 71.000 ≈ 5,92 tháng → r = (5,92 − 1) ÷ 24 ≈ 20,5% → mép đỏ
- LTV/CAC = 2 cần 11,83 tháng → r = (11,83 − 1) ÷ 24 ≈ 45% → mép xanh
- LTV/CAC = 3 cần 17,75 tháng → r = (17,75 − 1) ÷ 24 ≈ 70%. Không lấy làm mép xanh, vì L1 đếm mọi tài khoản mới, gồm cả người miễn phí vốn ít gắn bó hơn người trả tiền. Mục tiêu 3 do G1 canh.
- **Giả định, không có trong Khối 1:** huỷ 4%/tháng ở nhóm còn dùng, và người trả tiền có r ít nhất bằng mức chung. Nếu thật là 3% thì hai mép thành 15% và 34%; nếu 5% thì thành 26% và 57%. Sau 2 kỳ gia hạn, thay 4% bằng số đo thật.

### L2

- Coi như chỉ người đã kích hoạt mới quay lại tuần 4: L1 = L2 × tỷ lệ quay lại của người đã kích hoạt
- Dù 100% người đã kích hoạt quay lại, muốn L1 ≥ 45% vẫn cần L2 ≥ 0,45 ÷ 1 = 45% → mép đỏ
- Nếu 70% người đã kích hoạt quay lại (mức r cho LTV/CAC = 3 ở phép tính L1): L2 = 0,45 ÷ 0,70 ≈ 64,3%, làm tròn lên 65% → mép xanh

### L3

- Phần của nhóm nặng trong mức trung bình = 10% × 85.000 = 8.500đ, bằng 8.500 ÷ 28.000 ≈ 30% tổng chi phí AI
- Phần của 90% còn lại = 28.000 − 8.500 = 19.500đ, tính trên mỗi người trả tiền
- Trần chi phí AI trung bình để hoàn vốn 6 tháng = 29.000đ (phép tính O1)
- Nhóm nặng tối đa = (29.000 − 19.500) ÷ 10% = 95.000đ → mép đỏ
- Mép xanh 85.000đ là số Khối 1: lãi gộp của riêng nhóm này chỉ còn 99.000 − 85.000 = 14.000đ, hoàn vốn 420.000 ÷ 14.000 = 30 tháng, nên không cho phép cao hơn

### O1

- Hoàn vốn ≤ 6 tháng cần lãi gộp ≥ 420.000 ÷ 6 = 70.000đ/tháng
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → mép xanh, chỉ hơn hiện tại 29.000 − 28.000 = 1.000đ
- Hoàn vốn 7 tháng: 99.000 − 420.000 ÷ 7 = 39.000đ → mép đỏ

### O2

- Gọi f là số người miễn phí trên mỗi người trả tiền. Lãi gộp sau khi nuôi = 71.000 − 2.500 × f
- Giả sử tỷ lệ huỷ đạt mục tiêu, khách ở lại 17,75 tháng
- LTV/CAC còn ≥ 2: lãi gộp cần 2 × 420.000 ÷ 17,75 ≈ 47.300đ → f = (71.000 − 47.300) ÷ 2.500 ≈ 9,5 → tỷ trọng = 1 ÷ (1 + 9,5) ≈ 9,5% → mép xanh
- LTV/CAC = 1: lãi gộp cần 420.000 ÷ 17,75 ≈ 23.660đ → f = (71.000 − 23.660) ÷ 2.500 ≈ 18,9 → tỷ trọng = 1 ÷ (1 + 18,9) ≈ 5% → mép đỏ
- Hệ quả: đã tính người miễn phí thì LTV/CAC = 3 chỉ đạt khi f = 0 (hoặc tỷ lệ huỷ thấp hơn 5,6%)

### O3

- Hoàn vốn 6 tháng: 6 × 71.000 = 426.000đ → mép xanh
- Hoàn vốn 7 tháng: 7 × 71.000 = 497.000đ → mép đỏ, cùng mốc 7 tháng với O1

### G2

- Mép đỏ ứng với f ≈ 18,9 ở phép tính O2: (71.000 − 2.500 × 18,9) ÷ 99.000 ≈ 23,9%, làm tròn 24%
- Mép xanh 52% (NGÀNH) ứng với lãi gộp 52% × 99.000 = 51.480đ → f = (71.000 − 51.480) ÷ 2.500 ≈ 7,8 người miễn phí trên mỗi người trả tiền
- Chưa trừ phí cửa hàng ứng dụng vì Khối 1 không cho; có phí này thì G2 thật sẽ thấp hơn
