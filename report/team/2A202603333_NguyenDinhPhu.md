# Báo cáo cá nhân — Nguyễn Đình Phú - 2A202603333

## 1. Thông tin thành viên

- Họ tên: Nguyễn Đình Phú
- MSSV: 2A202603333
- Email: nguyendinhphu2004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng & kích thước, viết báo cáo nhóm

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và Track, `gid` (Phase 2) cho khúc frame 16–24; frame 16 gối với Hiếu.
- Rà kích thước và hướng ở các frame gối 3, 7, 11, 16 và trong `khac_biet_p1.csv`, `khac_biet_p2.csv`.
- Kiểm chéo khúc frame 0–3 của Trường.
- Viết `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán frame 0 (15 khối: 11 Pedestrian, 3 Car, 1 Cyclist) và frame 12 (12 khối: 7 Pedestrian, 3 Car, 1 Cyclist, 1 Van). Tính mốc 40 m theo tâm khối, đo từ vị trí cảm biến của từng frame; không gán xe buýt lớn (`QUYET_DINH.md` mục 5, 6).
- **Phase 1 (cuboid):** 83 khối ở frame 16–24 (60 Pedestrian, 16 Car, 7 Van). Khối giữ cùng kích thước cho cùng một vật; chỉ đặt khối ở frame vật có từ 10 điểm LiDAR và thấy được trong ảnh camera. `tools/ra_kich_thuoc.py` báo 0 chỗ cần xem lại. Sau kiểm chéo của Hiếu đã sửa: xóa 1 khối dưới 10 điểm ở frame 18, hạ đáy nhóm 3 người đi bộ, đổi hướng 2 người ở x ≈ 45 và lấy kích thước người đi bộ theo Hiếu.
- **Kiểm chéo khúc của Trường (frame 0–3):** ghi 8 dòng Phase 1 "Phú (5) → Trường (1)" trong `KIEM_CHEO.md` (thuộc tính `truncated`, kích thước Car, Cyclist và người đi bộ, 1 khối đặt lệch, 1 xe và 1 Van cần xem lại), và 1 dòng Phase 2 về Van `gid` 17 ở frame 1 (được trả lời "không sửa").
- **Sửa lỗi theo kiểm chéo của Hiếu:** sửa 4 lỗi Phase 1 trước khi chốt. Ghi nhận còn lại (hướng người thứ hai ở x ≈ 45 khoảng −44°) được sửa ở Phase 2, vì Phase 1 đã chốt.
- **Frame gối 16:** dùng kích thước theo Hiếu cho các vật chung và kích thước Van theo `QUYET_DINH.md` mục 14. Ghép thử `--track` với tệp của Trường và Hiếu không còn dòng lệch ở frame 16.
- **Phase 2 (tracking & `gid`):** 13 Track và 1 khối đơn ở frame 16–24, một kích thước cho mỗi Track, có đặt Occluded và Outside. Nhận `gid` 6–11, 14, 15, 17–19 từ Hiếu ở frame 16; cấp mới 20, 21. Xe đỗ xa dùng lại `gid` 16 vì point cloud cho thấy đó là cùng xe Trường đã cấp ở frame 0–1.

| gid | Lớp        | Mô tả | Frame | Che khuất hẳn (Occluded) |
| --: | ---------- | ----- | ----- | ------------------------ |
| 6 | Pedestrian | áo trắng ở mép phải ảnh | 16 |  |
| 7 | Pedestrian | phụ nữ tóc vàng đứng sau xe bên trái | 16–19 |  |
| 8 | Pedestrian | đàn ông đứng cạnh `gid` 7 | 16–17 |  |
| 9 | Pedestrian | áo xanh đậm, nhóm ba người | 16–24 |  |
| 10 | Pedestrian | áo đen quần lửng ca-rô, nhóm ba người | 16–24 |  |
| 11 | Pedestrian | áo kẻ ca-rô, nhóm ba người | 16–24 |  |
| 14 | Car | hatchback Mercedes đen bên trái, gần | 16–19 |  |
| 15 | Car | mui trần Mercedes đen đỗ bên trái | 16–24 | 17–20 (sau Van) |
| 16 | Car | hatchback đen đỗ xa bên trái | 18–24 |  |
| 17 | Van | VW Transporter xanh chạy ngược chiều | 16–22 |  |
| 18 | Pedestrian | người ở trạm xe buýt xa (1) | 16–24 | 19 |
| 19 | Pedestrian | người ở trạm xe buýt xa (2) | 16–23 | 22 |
| 20 | Pedestrian | áo trắng sau xe `gid` 16 (gần) | 19–24 |  |
| 21 | Pedestrian | áo trắng sau xe `gid` 16 (xa) | 20–24 |  |

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Tọa độ point cloud là hệ cố định, nên khoảng cách 40 m phải đo từ vị trí cảm biến của từng frame (ở frame 16 cảm biến đã đi khoảng 13 m), không đo từ gốc tọa độ.
- Đám điểm giữa các frame lệch nhẹ (khoảng 0,5 m ngang, và lệch cao độ từ frame 14), nên đáy khối phải căn theo mặt đường của từng frame.
- Ca chưa chắc: người ở xa (ít điểm), người bị xe che quá nửa, và vị trí xe `gid` 16 ở frame 0–1 so với frame 18–24.
- Kích thước ở frame gối nên chốt một lần cho cả chuỗi trước khi gộp Track, vì vật ở xa thường đo thiếu chiều cao hoặc chiều dài.
