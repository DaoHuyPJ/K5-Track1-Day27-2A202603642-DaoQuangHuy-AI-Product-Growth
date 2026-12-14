# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Bài A · Keeply, app AI ghi biên bản họp. Trả lời theo thực tế hôm nay.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người dùng, tự bấm thanh toán gói 99.000đ/tháng trong app.
- Ai dùng: Chính người đó, mở app mỗi khi có cuộc họp cần biên bản. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Khách tự cài app, Keeply chạm họ trực tiếp qua app, thông báo và dữ liệu cuộc họp.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ/tháng, người trả cũng là người dùng, và chúng tôi chạm họ trực tiếp qua app, không qua doanh nghiệp hay đối tác nào. Có người dùng app cho việc công ty, nhưng hôm nay chưa công ty nào ký hợp đồng, nên chưa phải B2B.

## Bộ chỉ số của mô hình: đo được hay chưa

Sáu dòng đầu chép từ slide "Bộ chỉ số B2C" của deck Day 27 (★ là đèn bật trước). Các dòng sau là chỉ số thêm cho Keeply.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| ★ Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (deck) → L1 | Đo được hôm nay | Đường giữ chân theo đợt ở Khối 2, lấy từ bảng sự kiện của app; bài canh điểm tuần 4 của đường này |
| % người mới làm được một việc có ích ngay ngày đầu (deck) → L2 | Đo được hôm nay | Khối 2, bảng sự kiện của app; bài nới cửa sổ thành 7 ngày vì không phải ngày nào cũng có họp, bản 7 ngày phải viết thêm truy vấn |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người (deck) → L3 | Đo được hôm nay | Khối 1: 85.000 ÷ 99.000 ≈ 0,86; số theo tuần cần log gọi mô hình gắn mã tài khoản |
| % người dùng thử chuyển sang trả tiền (deck) | Đo được hôm nay | Khối 2, lấy từ cổng thanh toán; bài không đưa lên bảng mà dùng O2, vì O2 cho biết mỗi người trả tiền đang nuôi bao nhiêu người miễn phí |
| Sau 12 tháng còn bao nhiêu người trả tiền (deck) → G1 | Chưa biết cách đo | Chưa người trả tiền nào đủ 12 tháng tuổi; tạm canh bằng tỷ lệ huỷ hằng tháng G1 |
| LTV/CAC · thời gian hoàn vốn (deck) | Chưa đo được, làm được trong 2 tuần | Hoàn vốn tính được từ Khối 1: 420.000 ÷ 71.000 ≈ 5,9 tháng; LTV phải chờ hết một kỳ gia hạn để có G1 thật |
| Chi phí AI mỗi người trả tiền (O1) | Đo được hôm nay | Khối 1: 28.000đ/tháng; số theo tuần cần log gọi mô hình gắn mã tài khoản |
| Tỷ trọng người trả tiền (O2) | Đo được hôm nay | Khối 2: số người trả tiền và số người miễn phí cuối tháng |
| CAC mỗi người trả tiền mới (O3) | Chưa đo được, làm được trong 2 tuần | Khối 1 có mức 420.000đ; số theo tuần cần ghép tài khoản quảng cáo với cổng thanh toán |
| Lãi gộp sau khi nuôi người miễn phí (G2) | Đo được hôm nay | Tính từ Khối 2 và chi phí AI mỗi người ở Khối 1; số thật cần hoá đơn nhà cung cấp mô hình |
| Tỷ lệ người mới đến từ giới thiệu | Chưa biết cách đo | Khách gửi biên bản qua Zalo, email nên mất dấu nguồn; chưa có link giới thiệu riêng cho từng người |

## Ngưỡng của bài so với mức đèn trong deck

Ngưỡng của bài đã commit trước khi xem slide này và trước khi mở Khối 2, nên giữ nguyên. Những chỗ khác nhau:

| Chỉ số | Deck | Bài này | Đọc thế nào |
|---|---|---|---|
| L1 | Xanh khi ngừng rơi từ ngày 30, đỏ khi tới ngày 60 vẫn rơi | Mức giữ chân tuần 4 | Deck nhìn hình dạng đường, bài nhìn độ cao. Đợt 1 và 2 đã gần đi ngang; đợt 3 tới tuần 6 (ngày 42) vẫn rơi, chưa tới ngày 60 để kết luận theo deck |
| L2 | Mốc 30% ngay ngày đầu | Mép đỏ 45% trong 7 ngày | Ngày đầu đạt 34%, trên mốc deck; bản 7 ngày vẫn chưa có số |
| L3 | Xanh < 0,3 · đỏ > 0,6 doanh thu, tức 29.700đ và 59.400đ | Xanh ≤ 85.000đ · đỏ > 95.000đ | **Bài lỏng hơn deck nhiều.** Mức 0,86 ở Khối 1 đã là đỏ theo deck. Ngưỡng của bài chỉ canh hoàn vốn trung bình toàn công ty, không canh lãi của riêng nhóm nặng; kỳ đặt ngưỡng sau cần siết |
| G1 | Sau 12 tháng còn > 30% là xanh, < 21% là đỏ (RevenueCat 03/2026) | Huỷ ≤ 5,6%/tháng là xanh, > 8,5% là đỏ | Huỷ đều 5,6% thì còn khoảng 50% sau 12 tháng, 8,5% thì còn khoảng 34%: bài chặt hơn deck |
