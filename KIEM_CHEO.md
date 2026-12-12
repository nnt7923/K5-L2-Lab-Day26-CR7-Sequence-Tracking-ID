# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Hiếu (4) → Phú (5) | 18 | Pedestrian sau xe đỗ bên trái, tâm (24,96; 9,62) | Khối chỉ có 8 điểm LiDAR (< 10). Theo guideline thì xóa khối này ở frame 18 | chưa |
| 1 | Hiếu (4) → Phú (5) | 16 | 3 Pedestrian đi về phía xe bên phải, tâm (30,30; −3,33), (30,63; −4,09), (30,64; −4,78) | Đáy khối lơ lửng khoảng 0,2–0,25 m trên mặt đường (đáy ≈ −0,29, mặt đường ≈ −0,51), đỉnh khối cao hơn đỉnh đám điểm khoảng 0,3 m. Hạ khối xuống cho đáy chạm đường (xem Side) | chưa |
| 1 | Hiếu (4) → Phú (5) | 18–19 | Cùng nhóm 3 Pedestrian trên, tâm (29,45; −3,03) ở f18; (29,06; −2,94) và (29,43; −3,77) ở f19 | Đáy lơ lửng khoảng 0,2 m trên mặt đường. Hạ khối xuống | chưa |
| 1 | Hiếu (4) → Phú (5) | 19–24 | 2 Pedestrian xa bên trái, tâm khoảng (45,1; 8,4) và (45,8; 9,6) | Hướng đang để 0°, nhưng trong point cloud người thứ nhất đi theo hướng y giảm (8,45 → 7,88), gần như vuông góc với trục x. Theo QUYET_DINH mục 8 (hướng theo di chuyển) cần xem lại yaw. Lỗi nhẹ, cần Phú xác nhận | chưa |
| 1 | Hiếu (4) ↔ Phú (5), frame gối | 16 | 1 Car (15,50; 6,51), 1 Cyclist (12,88; 4,17), 5 Pedestrian ở x ≈ 16–17, y từ −4,8 đến −7,9 | Chỉ Hiếu gán. Các vật này ở ngay cạnh xe ghi hình (x ≈ 12,5), không thấy trong ảnh camera frame 16 → theo QUYET_DINH mục 9 thì **không gán**. Hiếu xóa ở frame 16, rà lại cả frame 11–15 | chưa |
| 1 | Hiếu (4) ↔ Phú (5), frame gối | 16 | 2 Pedestrian xa ở trạm xe buýt (49,8; −5,9) và (49,8; −6,6); Car bị che (31,32; 6,80) | Chỉ Phú gán. Có trong ảnh camera, ≥ 10 điểm, cách xe ghi hình dưới 40 m → Phú đúng, **Hiếu gán bổ sung** ở frame 16 | chưa |
| 1 | Hiếu (4) ↔ Phú (5), frame gối | 16 | 5 Pedestrian: (30,39; −3,33), (30,69; −4,09), (23,64; −8,55), (24,66; 8,50), (24,69; 8,97) | Dài/rộng lệch quá 15% (Hiếu 0,45–0,75 m, Phú 0,55–0,65 m). Hai người thống nhất một kích thước rồi sửa | chưa |
| 1 | Hiếu (4) ↔ Phú (5), frame gối | 16 | Pedestrian (23,6; −8,55) ở sát mép phải ảnh | Thuộc tính khác nhau: Phú `truncated = có, occlusion = 0`, Hiếu `truncated = không, occlusion = 1`. Người này bị cắt ở mép ảnh → theo QUYET_DINH mục 10 dùng `truncated = có`. Hiếu sửa | chưa |
| 1 | Hiếu tự rà (4) | 11–15 | Nhóm 5 Pedestrian lề phải ở x ≈ 15–17, y từ −5 đến −8,4 | Gán đủ 5 người ở mọi frame, nhưng ảnh camera chỉ thấy 1 người (f11 thấy 2). Ở f12, Long và Phú chỉ gán người gần tâm ảnh nhất (16,1; −5,15). Theo QUYET_DINH mục 9 thì xóa người ngoài ảnh: f11 xóa 4 khối y ≤ −6,0 · f12 xóa 4 khối y ≤ −6,0 · f13 xóa 4 khối y ≤ −5,9 · f14 xóa 4 khối y ≤ −5,9 · f15 xóa cả 5 khối | chưa |
| 1 | Hiếu tự rà (4) | 13–15 | Pedestrian còn lại ở mép phải: (16,40; −5,21) f13, (16,80; −5,17) f14, (23,30; −8,77) f15 | Bị cắt ở mép phải ảnh → đặt `truncated = có` | chưa |
| 1 | Hiếu tự rà (4) | 14–15 | Cyclist (15,16; 3,92) ở f14 và (14,02; 4,11) ở f15 | Người đạp xe đã đi qua mép trái ảnh, không thấy trong ảnh f14 và f15 → xóa | chưa |
| 1 | Hiếu tự rà (4) | 14–15 | Car đỗ gần bên trái (15,8; 6,2) | f13 chỉ thấy một phần ở mép trái, f14–15 không còn trong ảnh → f14 và f15 xóa; f11–13 đặt `truncated = có` | chưa |
| 1 | Hiếu tự rà (4) | 11–14 | Car đỗ sau Mercedes bên trái, tâm khoảng (31,6; 6,3) | Thiếu khối. Long và Phú gán ở f12, có 73–86 điểm và thấy trong ảnh (xe đen sau Mercedes) → gán bổ sung f11–14 (f15 chỉ còn khoảng 6 điểm) | chưa |
| 1 | Hiếu tự rà (4) | 15 | Pedestrian xa ở trạm xe buýt, khoảng (50,1; −5,9) | Bắt đầu vào ngưỡng 40 m (≈ 39,5 m) với khoảng 11 điểm. Mở point cloud xem lại, đủ 10 điểm thì gán bổ sung | chưa |
