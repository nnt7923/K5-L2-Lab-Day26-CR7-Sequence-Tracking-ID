# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: CR7 (lớp L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Buổi hiệu chỉnh frame 0 và 12 cho ra các quy ước trong `QUYET_DINH.md`. Cả nhóm đã chốt: không gán xe buýt lớn (mục 5); mốc 40 m đo từ vị trí xe ghi hình ở chính frame đó tới tâm vật (mục 6); ảnh và LiDAR không lệch thời gian, vị trí khối theo point cloud (mục 7); hướng người đi bộ theo hướng di chuyển (mục 8); chỉ gán vật còn thấy trong ảnh camera (mục 9); `truncated` chỉ dùng khi bị cắt ở mép ảnh (mục 10); vật đứng yên giữ một vị trí và một kích thước (mục 11).

Chi tiết thêm:

- Ngưỡng 40 m đo tới tâm khối (QUYET_DINH mục 6). Khoảng cách tính từ vị trí xe ghi hình ở chính frame đó tới tâm khối, không tính tới mặt trước xe. Vì thế Van gid 17 bắt đầu từ frame 2: ở frame 1 tâm xe nằm ngoài 40 m theo cách đo này.
- Vật bị che dưới 10 điểm thì giữ track và bật Occluded, không dùng Outside (GUIDELINE mục 4). Có một ngoại lệ là Car gid 16: dùng Outside từ frame 2, vì khúc 0–3 và 3–7 gối nhau ở frame 3 và `ghep.py` báo lỗi. Nên ghi ngoại lệ này vào `QUYET_DINH.md`.
- Người đi bộ đi theo chiều x tăng thì yaw = 0°, lấy theo hướng di chuyển trong point cloud chứ không theo ảnh. Áp dụng cho nhóm 5 người và người đi lẻ.
- Vật đứng yên thì giữ nguyên tâm và kích thước ở mọi frame, kể cả giữa các khúc. Ví dụ gid 16 dùng tâm (39,2; 6,55) cho khớp với khúc từ frame 18. Đi kèm quy định của guideline: kích thước một track không đổi.
- Cyclist: mặt trước khối ôm sát đám điểm.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng bất đồng lấy từ lần ghép thử bằng `tools/ghep.py` trên các tệp `goc/` (trước sửa) và tệp hiện tại (sau sửa). Trường sẽ thay bằng số của `khac_biet_p1.csv`, `khac_biet_p2.csv` nếu khác.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 52 | 0 | Kích thước lệch quá 15% (37 dòng); 15 dòng chỉ một người gán ở frame gối |
| Phase 2 (`khac_biet_p2.csv`) | 18 | 0 | Kích thước lệch quá 15% (16 dòng); 2 dòng chỉ một người gán |

## 4. Ba ca khó nhất

1. **Nhóm 5 người đi bộ lề phải ra khỏi khung camera (frame 3–16, `gid` 1–5).** LiDAR vẫn thấy đủ 5 người nhưng ảnh chỉ còn 1–2 người, nên mỗi người gán một kiểu: ở frame 12 Trường và Hiếu gán 11 Pedestrian, Long và Phúc gán 7–8. Nhóm chốt chỉ gán người còn thấy trong ảnh, người bị cắt mép vẫn gán với `truncated = có` (mục 9). Hiếu xóa 21 khối ở frame 11–15. Lý do: guideline yêu cầu vật phải thấy trong ảnh camera.
2. **Mốc 40 m khi xe ghi hình đang chạy (Van `gid` 17 ở frame 0–2).** Có người đo từ gốc tọa độ nên gán Van ở frame 0 (khoảng 41 m), người khác thì không. Point cloud cho thấy tọa độ là hệ cố định còn xe chạy tới (x ≈ 7 ở frame 12, x ≈ 12,5 ở frame 16). Nhóm chốt đo từ vị trí xe ở chính frame đó tới tâm vật (mục 6). Ở frame 1, Phú đo được khoảng 39,9 m, nhưng theo cách đo này tâm Van nằm ngoài 40 m (đã kiểm trên hình nhìn từ trên xuống), nên Van vẫn bắt đầu từ frame 2 và nhóm ghi "không sửa, lý do…" vào `KIEM_CHEO.md`. Ca Cyclist frame 12 từng bị nghi lệch thời gian ảnh–LiDAR thực chất chỉ là nhầm tọa độ x với khoảng cách (mục 7).
3. **Xe đỗ sau Mercedes bị che rồi hiện lại (`gid` 15, x ≈ 31,8).** Ở frame 6–7 xe chỉ còn 8–9 điểm LiDAR nhưng nhiều người vẫn gán, và mỗi người dùng một kích thước (3,46 / 4,00 / 4,10 m). Nhóm chốt: xóa ở Phase 1 các frame dưới 10 điểm; ở Phase 2 giữ một Track một `gid`, đặt Occluded ở frame bị che, kích thước chung 4,10 × 1,76 × 1,32 (mục 11).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

**Vào guideline**

1. Ghi rõ cách đo ngưỡng 40 m. Đo từ vị trí xe ghi hình ở frame đó tới tâm khối, làm tròn 2 chữ số. Ca Van ở frame 1 tốn nhiều thời gian chỉ vì mỗi người đo một kiểu.
2. Quy định vật bị che một phần, còn 1–9 điểm. Guideline hiện chỉ nói ca 0 điểm, nên phải viết rõ dùng Occluded hay Outside, áp dụng thống nhất cho cả nhóm.
3. Chỉ ra nguồn nào thắng khi ảnh và LiDAR mâu thuẫn. Mâu thuẫn có thể về thời gian (ảnh frame 11–13 lệch) hoặc về hướng người đi. Đề xuất: vị trí và hướng lấy theo LiDAR, ảnh chỉ dùng để nhận ra lớp.
4. Bổ sung lớp hoặc luật cho các vật ngoài danh sách, như xe buýt lớn, kèm một bảng ví dụ "gán / không gán".
5. Nói rõ người đi xe máy, xe điện đứng và người ngồi ngoài trời (ghế, lề đường) có gán không và thuộc lớp nào.
6. Thêm ví dụ phân biệt `Car` (MPV) với `Van`, và `Van` với `Truck`.
7. Nói rõ xe kéo rơ-moóc thì vẽ một khối hay tách riêng phần rơ-moóc.
8. Quy ước hướng cho người đứng yên hoặc xe đỗ không thấy rõ đầu đuôi, khi frame trước/sau cũng không giúp được.
9. Quy ước vật nằm sát mốc 40 m hoặc 10 điểm LiDAR: xét theo từng frame hay đã gán thì giữ suốt Track.
10. Nói rõ vật bị che trong ảnh camera nhưng vẫn có điểm LiDAR thì có gán không.

**Vào quy trình**

11. Chia khúc không gối frame (0–3, 4–7…), hoặc quy định frame giáp ranh thuộc người khúc trước. Khúc sau phải nối tiếp vào track cũ, không tạo track mới. Ca gid 16 bị Outside chỉ vì frame 3 gối nhau.
12. Chốt trước bảng kích thước cho vật đứng yên và dải gid riêng cho từng người, trước khi bắt đầu gán. Nhờ vậy khỏi phải sửa kích thước nhiều vòng như lần này, và gid không trùng khi làm song song.
13. Chạy script kiểm tra trước khi kiểm chéo. Script tự đếm số điểm trong khối (≥ 10), khoảng cách tới tâm (≤ 40 m), đáy khối có chạm mặt đường không, kích thước có đổi trong track không. Người kiểm chéo chỉ còn phải xem lớp và hướng.
