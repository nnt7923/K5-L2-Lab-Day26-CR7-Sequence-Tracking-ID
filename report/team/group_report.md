# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: CR7
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Buổi hiệu chỉnh frame 0 và 12 cho ra các quy ước trong `QUYET_DINH.md`. Cả nhóm đã chốt: không gán xe buýt lớn (mục 5); mốc 40 m đo từ vị trí xe ghi hình ở chính frame đó tới tâm vật (mục 6); ảnh và LiDAR không lệch thời gian, vị trí khối theo point cloud (mục 7); hướng người đi bộ theo hướng di chuyển (mục 8); chỉ gán vật còn thấy trong ảnh camera (mục 9); `truncated` chỉ dùng khi bị cắt ở mép ảnh (mục 10); vật đứng yên giữ một vị trí và một kích thước (mục 11).

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng bất đồng lấy từ lần ghép thử bằng `tools/ghep.py` trên các tệp `goc/` (trước sửa) và tệp hiện tại (sau sửa). Trường sẽ thay bằng số của `khac_biet_p1.csv`, `khac_biet_p2.csv` nếu khác.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 | 52 | 0 | kích thước lệch quá 15% (37 dòng); 15 dòng chỉ một người gán ở frame gối |
| Phase 2 | 18 | 2 (chờ Trường sửa) | kích thước lệch quá 15% (16 dòng) |

## 4. Ba ca khó nhất

1. **Nhóm 5 người đi bộ lề phải ra khỏi khung camera (frame 3–16, `gid` 1–5).** LiDAR vẫn thấy đủ 5 người nhưng ảnh chỉ còn 1–2 người, nên mỗi người gán một kiểu: ở frame 12 Trường và Hiếu gán 11 Pedestrian, Long và Phúc gán 7–8. Nhóm chốt chỉ gán người còn thấy trong ảnh, người bị cắt mép vẫn gán với `truncated = có` (mục 9). Hiếu xóa 21 khối ở frame 11–15. Lý do: guideline yêu cầu vật phải thấy trong ảnh camera.
2. **Mốc 40 m khi xe ghi hình đang chạy (Van `gid` 17 ở frame 0–2).** Có người đo từ gốc tọa độ nên gán Van ở frame 0 (khoảng 41 m), người khác thì không. Point cloud cho thấy tọa độ là hệ cố định còn xe chạy tới (x ≈ 7 ở frame 12, x ≈ 12,5 ở frame 16). Nhóm chốt đo từ vị trí xe ở chính frame đó tới tâm vật (mục 6). Ca Cyclist frame 12 từng bị nghi lệch thời gian ảnh–LiDAR thực chất chỉ là nhầm tọa độ x với khoảng cách (mục 7).
3. **Xe đỗ sau Mercedes bị che rồi hiện lại (`gid` 15, x ≈ 31,8).** Ở frame 6–7 xe chỉ còn 8–9 điểm LiDAR nhưng nhiều người vẫn gán, và mỗi người dùng một kích thước (3,46 / 4,00 / 4,10 m). Nhóm chốt: xóa ở Phase 1 các frame dưới 10 điểm; ở Phase 2 giữ một Track một `gid`, đặt Occluded ở frame bị che, kích thước chung 4,10 × 1,76 × 1,32 (mục 11).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

_Bản nháp rút từ việc đọc `GUIDELINE.md`, nhóm cần xác nhận hoặc sửa sau khi gán xong._

- Nói rõ người đi xe máy, xe điện đứng và người ngồi ngoài trời (ghế, lề đường) có gán không và thuộc lớp nào.
- Thêm ví dụ phân biệt `Car` (MPV) với `Van`, và `Van` với `Truck`.
- Nói rõ xe kéo rơ-moóc thì vẽ một khối hay tách riêng phần rơ-moóc.
- Quy ước hướng cho người đứng yên hoặc xe đỗ không thấy rõ đầu đuôi, khi frame trước/sau cũng không giúp được.
- Quy ước vật nằm sát mốc 40 m hoặc 10 điểm LiDAR: xét theo từng frame hay đã gán thì giữ suốt Track.
- Ghi rõ 40 m đo từ vị trí cảm biến của từng frame, không phải từ gốc tọa độ.
- Ghi vào guideline quy ước xe buýt (nhóm đã chốt không gán, `QUYET_DINH.md` mục 5).
- Nói rõ vật bị che trong ảnh camera nhưng vẫn có điểm LiDAR thì có gán không.
