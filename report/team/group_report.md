# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: CR7 (lớp L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Tóm tắt kết quả buổi hiệu chỉnh frame 0 và frame 12 (số điểm bất đồng ban đầu, các quy ước nhóm đã chốt trong `QUYET_DINH.md`).

- Ngưỡng 40 m đo tới tâm khối (QUYET_DINH mục 6). Khoảng cách tính từ vị trí xe ghi hình ở chính frame đó tới tâm khối, không tính tới mặt trước xe. Vì thế Van gid 17 bắt đầu từ frame 2: ở frame 1 tâm xe nằm ngoài 40 m theo cách đo này.
- Vật bị che dưới 10 điểm thì giữ track và bật Occluded, không dùng Outside (GUIDELINE mục 4). Có một ngoại lệ là Car gid 16: dùng Outside từ frame 2, vì khúc 0–3 và 3–7 gối nhau ở frame 3 và `ghep.py` báo lỗi. Nên ghi ngoại lệ này vào `QUYET_DINH.md`.
- Người đi bộ đi theo chiều x tăng thì yaw = 0°, lấy theo hướng di chuyển trong point cloud chứ không theo ảnh. Áp dụng cho nhóm 5 người và người đi lẻ.
- Vật đứng yên thì giữ nguyên tâm và kích thước ở mọi frame, kể cả giữa các khúc. Ví dụ gid 16 dùng tâm (39,2; 6,55) cho khớp với khúc từ frame 18. Đi kèm quy định của guideline: kích thước một track không đổi.
- Cyclist: mặt trước khối ôm sát đám điểm.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 32 | 0 | Kích thước lệch quá 15% (cả 32 dòng; frame 3: 14, frame 7: 9, frame 11: 9) |
| Phase 2 (`khac_biet_p2.csv`) | 2 | 0 | Frame 3: `gid` 4 lệch kích thước; `gid` 16 chỉ người 1 gán |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. Car gid 16 bị che giữa chừng rồi hiện lại ở frame 18. Theo guideline, ca này phải bật Occluded. Nhưng vì khúc 0–3 và 3–7 gối nhau ở frame 3, nhóm chốt dùng Outside từ frame 2 và giữ nguyên gid 16 khi xe hiện lại. Tâm đặt cố định ở (39,2; 6,55) cho khớp với khúc sau, frame 0 vẫn đủ 12 điểm. Ghi là ngoại lệ của GUIDELINE mục 4.
2. Van ở frame 1 sát ngưỡng 40 m. Phú đo được khoảng 39,9 m. Nhóm chốt đo từ vị trí xe ghi hình tới tâm khối (QUYET_DINH mục 6): tâm nằm ngoài 40 m, đã kiểm trên hình nhìn từ trên xuống. Vì vậy không kéo track về frame 1, Van vẫn bắt đầu từ frame 2, và ghi "không sửa, lý do…" vào `KIEM_CHEO.md`.
3. Hướng người đi bộ: ảnh và LiDAR mâu thuẫn. Trong ảnh, nhóm 5 người như đang đi sang phải. Trong point cloud, họ đi theo chiều x tăng. Nhóm chốt lấy theo hướng di chuyển trong point cloud: yaw = 0°, áp dụng cho nhóm 5 người và người đi lẻ ở mọi frame.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

**Vào guideline**

1. Ghi rõ cách đo ngưỡng 40 m. Đo từ vị trí xe ghi hình ở frame đó tới tâm khối, làm tròn 2 chữ số. Ca Van ở frame 1 tốn nhiều thời gian chỉ vì mỗi người đo một kiểu.
2. Quy định vật bị che một phần, còn 1–9 điểm. Guideline hiện chỉ nói ca 0 điểm, nên phải viết rõ dùng Occluded hay Outside, áp dụng thống nhất cho cả nhóm.
3. Chỉ ra nguồn nào thắng khi ảnh và LiDAR mâu thuẫn. Mâu thuẫn có thể về thời gian (ảnh frame 11–13 lệch) hoặc về hướng người đi. Đề xuất: vị trí và hướng lấy theo LiDAR, ảnh chỉ dùng để nhận ra lớp.
4. Bổ sung lớp hoặc luật cho các vật ngoài danh sách, như xe buýt lớn, kèm một bảng ví dụ "gán / không gán".

**Vào quy trình**

5. Chia khúc không gối frame (0–3, 4–7…), hoặc quy định frame giáp ranh thuộc người khúc trước. Khúc sau phải nối tiếp vào track cũ, không tạo track mới. Ca gid 16 bị Outside chỉ vì frame 3 gối nhau.
6. Chốt trước bảng kích thước cho vật đứng yên và dải gid riêng cho từng người, trước khi bắt đầu gán. Nhờ vậy khỏi phải sửa kích thước nhiều vòng như lần này, và gid không trùng khi làm song song.
7. Chạy script kiểm tra trước khi kiểm chéo. Script tự đếm số điểm trong khối (≥ 10), khoảng cách tới tâm (≤ 40 m), đáy khối có chạm mặt đường không, kích thước có đổi trong track không. Người kiểm chéo chỉ còn phải xem lớp và hướng.
