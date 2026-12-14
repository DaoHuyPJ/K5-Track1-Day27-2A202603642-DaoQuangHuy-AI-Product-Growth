# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: <!-- TODO: tên sản phẩm -->
- Loại: <!-- TODO: B2C / B2B / B2B2C, khớp 1-model.md -->
- Cập nhật: <!-- TODO: dd/mm/yyyy -->
- ĐÈN BẬT TRƯỚC: <!-- TODO: id · tên · hiện <số> · <MÀU> -->

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | <!-- TODO --> | | <!-- TODO: số từ Khối 2, kèm phép tính ngắn --> | <!-- TODO: chép từ 3-thresholds.md --> | <!-- NGÀNH / TỰ TÍNH / TỰ ĐO --> | <!-- id --> | <!-- TODO --> |
| BÁO SỚM | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| KẾT QUẢ | | | | | | | |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. <!-- TODO -->
2. <!-- TODO -->
3. <!-- TODO -->
4. <!-- TODO -->
5. <!-- TODO -->

- GUARDRAIL: <!-- TODO: chép từ 4-rules.md -->
- LUẬT CHẠY ĐẦU TIÊN: <!-- TODO: "Luật N", vì số nào trong Khối 2 vượt ngưỡng nào, trong khung thời gian của luật -->

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | Số người đã rời trước tuần 4 được phỏng vấn, có ghi một lý do chính | ≥ 15 người | File `phong-van-nguoi-roi.csv`: mã ẩn danh, ngày gọi, lý do chính | FIX: trong 1 tuần gọi bù cho đủ 15 người, dừng mọi việc sửa sản phẩm chưa có lý do rời đi kèm |
| Ngày 60 (12/02/2027) | L2 · Kích hoạt tuần đầu, gộp 2 đợt đăng ký 18–31/01 (xong trước Tết) | ≥ 65% | Báo cáo theo đợt, xuất từ bảng sự kiện của app | FIX (một lần duy nhất cho L2): thay toàn bộ luồng mở đầu bằng một nút ghi cuộc họp |
| Ngày 90 (14/03/2027) | L1 · Giữ chân tuần 4, đợt đăng ký 08–14/02 | ≥ 33% (giữa mép đỏ 20,5% và mép xanh 45%) | Báo cáo theo đợt, xuất từ bảng sự kiện của app | PIVOT: ngừng quảng cáo cho cá nhân, mang sản phẩm chào thử 5 đội làm việc nhỏ trả tiền theo nhóm |

- KILL CRITERIA: Nếu đến 14/03/2027 L1 của đợt đăng ký 08–14/02 vẫn < 20,5%, dừng hẳn gói cá nhân và toàn bộ quảng cáo của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| <!-- TODO: id · tên --> | <!-- TODO --> | <!-- TODO: dd/mm/yyyy --> |
| | | |
