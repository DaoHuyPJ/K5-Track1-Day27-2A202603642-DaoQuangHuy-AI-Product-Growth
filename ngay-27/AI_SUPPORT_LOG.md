# Nhật ký hỗ trợ AI

Công cụ: Claude Code (Claude Opus 5.5), ngày 14/12/2026. AI soạn bản nháp của cả 5 trạm, không chỉ phản biện.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A và chốt B2C | AI đề xuất và viết | Đối chiếu ba câu hỏi ở docs/03 với mô tả Keeply ở docs/02 |
| Bảng bộ chỉ số ở Trạm 1 | Bản đầu AI dựng từ docs/; sau đó tôi đưa slide "Bộ chỉ số B2C", AI chép lại đủ 6 chỉ số | Đối chiếu từng dòng với slide, làm sau commit ngưỡng và tô màu |
| So ngưỡng với mức đèn của deck | AI so | L3 của bài lỏng hơn deck nhiều (xanh 85.000đ so với 29.700đ). Giữ nguyên ngưỡng vì đã commit và đã xem Khối 2; ghi chỗ yếu này ở 1-model.md và dashboard |
| Chọn 8 chỉ số, viết thẻ đèn | AI viết | Loại "số người mở app mỗi ngày" vì mở app không phải dùng thật; loại NPS vì không viết được cột `predicts` |
| Phép tính ngưỡng TỰ TÍNH | AI tính | AI chạy lại bằng Python; mốc 5,9 tháng, 5,6%, 29.000đ, 95.000đ khớp Khối 1. Huỷ 4%/tháng ở L1 là giả định của AI, đã thử thêm 3% và 5% |
| Mép xanh của L1 | AI đề xuất | Loại mức 70% (LTV/CAC = 3) vì L1 đếm cả người miễn phí; lấy 45%, lý do ghi ở phép tính L1 |
| Benchmark ICONIQ, RevenueCat | AI tìm trên web | Mới đọc qua bài tóm lược của SaaStr và PPC Land, chưa mở báo cáo gốc. Deck cũng dẫn RevenueCat 03/2026 (21,1% sau 12 tháng), khớp số tìm được; số ICONIQ 52% chưa thấy trong hai slide đã xem |
| 5 luật, guardrail, 3 cổng | AI viết và tự phản biện | Sửa vì báo động giả: bỏ đợt có tuần 4 trùng Tết khỏi Luật 1, dời đợt đo của cổng ngày 60 sang trước Tết |
| Tô màu dashboard | AI tô sau commit ngưỡng 025b5a9 | Không sửa ngưỡng sau khi thấy số. Không dùng 34% ngày đầu để tô L2 vì L2 đo 7 ngày. Không cho Luật 1 chạy vì mới 1 đợt đỏ |
