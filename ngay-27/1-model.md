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

Danh sách dựng từ tài liệu trong `docs/` và các chỉ số B2C thường dùng, **chưa đối chiếu với slide "Bộ chỉ số" của deck Day 27**.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (L2) | Đo được hôm nay | Bảng sự kiện của app: đăng ký, tạo biên bản, mở xem biên bản |
| Giữ chân tuần 4 theo đợt đăng ký (L1) | Đo được hôm nay | Bảng sự kiện của app, nhóm theo tuần đăng ký; mỗi đợt phải đủ 28 ngày mới có số |
| Đường giữ chân có đi ngang không (tuần 1–12) | Chưa đo được, làm được trong 2 tuần | Viết báo cáo theo đợt trong 2 tuần; điểm tuần 12 chỉ có khi đợt đầu đủ 12 tuần tuổi |
| Số biên bản mỗi người mỗi tuần (nhịp dùng tự nhiên) | Đo được hôm nay | Bảng sự kiện của app; gói miễn phí bị chặn ở 3 cuộc họp/tháng nên phải tách khỏi gói trả tiền |
| Tỷ trọng người trả tiền (O2) | Chưa đo được, làm được trong 2 tuần | Ghép bảng sự kiện với cổng thanh toán theo mã tài khoản |
| CAC mỗi người trả tiền (O3) | Đo được hôm nay | Khối 1: 420.000đ; số theo tuần lấy ở tài khoản quảng cáo và cổng thanh toán |
| Chi phí AI mỗi người trả tiền (O1) | Đo được hôm nay | Khối 1: 28.000đ/tháng; số theo tuần lấy ở log gọi mô hình gắn mã tài khoản |
| Chi phí AI nhóm 10% dùng nặng nhất (L3) | Đo được hôm nay | Khối 1: 85.000đ/tháng; số theo tuần lấy ở log gọi mô hình |
| Tỷ lệ huỷ hằng tháng (G1) | Đo được hôm nay | Cổng thanh toán, so danh sách đầu tháng và cuối tháng |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Chờ một kỳ gia hạn để có G1 thật; trước đó LTV chỉ là giả định |
| Lãi gộp sau khi nuôi người miễn phí (G2) | Chưa đo được, làm được trong 2 tuần | Cần O2 và tổng hoá đơn nhà cung cấp mô hình trong tháng |
| Tỷ lệ người mới đến từ giới thiệu | Chưa biết cách đo | Khách gửi biên bản qua Zalo, email nên mất dấu nguồn; chưa có link giới thiệu riêng cho từng người |
