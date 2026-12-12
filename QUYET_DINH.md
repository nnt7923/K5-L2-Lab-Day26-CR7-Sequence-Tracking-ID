# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0–4, xe buýt lớn đi phía trước (cách 23–33 m) | Guideline không có lớp Bus: có gán không, nếu gán thì dùng lớp nào? | Trường chưa gán. **Chờ nhóm chốt**: không gán hay gán vào một lớp cụ thể | Trường |
| 2 | Frame 0–2, Van chạy ngược chiều | Frame 0 và 1 tâm xe cách hơn 40 m (frame 1 khoảng 40,4 m, rất sát ngưỡng): có gán không? | Tính khoảng cách theo **tâm xe**: trên 40 m thì không gán. Frame 0–1 không gán, gán từ frame 2. Chờ nhóm xác nhận cách tính | Trường |
| 3 | Frame 12, người đạp xe (Cyclist) | Ảnh camera lệch thời gian so với LiDAR: ảnh thấy cách khoảng 7 m, point cloud cách khoảng 17 m. Gán theo bên nào? | Vị trí khối gán **theo LiDAR (point cloud)**, ảnh camera chỉ dùng để xác định lớp và vật | Trường |
| 4 | Frame 0–4 và 12, nhóm 5 người đi bộ bên trái | Mũi khối theo hướng mặt người trong ảnh (sang phải ảnh) hay theo hướng di chuyển trong point cloud (ra xa xe)? | Trường đang đặt theo hướng mặt trong ảnh. **Chờ nhóm chốt** một cách cho mọi người | Trường |
| 5 | Chốt mục 1: xe buýt lớn | Gán hay không, lớp nào? | **Không gán** xe buýt lớn (5 lớp không có Bus). Minibus cỡ nhỏ vẫn gán `Van` theo guideline | Long |
| 6 | Chốt mục 2: mốc 40 m | Đo khoảng cách từ đâu? | Đo từ **vị trí xe ghi hình ở chính frame đó** đến **tâm vật**. Tọa độ point cloud cố định, xe ghi hình chạy tới (khoảng x≈7 ở frame 12, x≈12,5 ở frame 16), nên không đo từ gốc tọa độ. Frame 0: Van ở khoảng 41 m → bỏ | Long |
| 7 | Chốt mục 3: Cyclist frame 12 | Ảnh và LiDAR có lệch thời gian? | **Không lệch.** 17 m là tọa độ x; khoảng cách thật từ xe ghi hình chỉ khoảng 10 m. Vị trí khối theo point cloud, ảnh dùng để xác định lớp và vật | Long |
| 8 | Chốt mục 4: hướng người đi bộ | Theo hướng mặt trong ảnh hay hướng di chuyển? | **Theo hướng di chuyển trong point cloud.** Nhóm này đi ra xa xe (x tăng từ khoảng 12 lên 16) → yaw ≈ 0°. Ảnh 2D dễ đánh lừa hướng; người đứng yên mới xét hướng mặt | Long |
| 9 | Frame 12, nhóm người đi bộ lề phải (x≈16) | Phần lớn nhóm đã ra khỏi khung camera, LiDAR vẫn thấy: có gán không? | **Chỉ gán người còn thấy trong ảnh camera** (người bị cắt ở mép ảnh vẫn gán nếu ≥ 10 điểm, `truncated = có`). Vật chỉ có trên LiDAR thì không gán | Long |
| 10 | Chung, thuộc tính `truncated` | Khi nào đặt `có`? | Chỉ khi vật **bị cắt ở mép ảnh**. Bị xe/cây che thì dùng `occlusion`, không dùng `truncated` | Long |
| 11 | Chung, xe đỗ (Car x≈16, 24, 32 bên trái) | Kích thước khác nhau giữa các frame? | Xe đỗ đứng yên: giữ **cùng vị trí và cùng kích thước** ở mọi frame, lấy kích thước ở frame thấy rõ nhất | Long |
| 12 | Pedestrian sải chân dài (frame 12, x≈16) | Khối dài bao nhiêu? | Tham chiếu 0,6 m; được kéo để ôm hai bàn chân (xem Top) nhưng đáy phải chạm đường (xem Side). Dài quá khoảng 1 m thì xem lại có ôm nhầm người/vật khác. Người bị cắt mép vẫn vẽ theo kích thước thật | Long |
| 13 | Chung, xe | Có tính gương, ăng-ten? | **Không.** Khối ôm sát thân xe | Long |
| 14 | Van chạy ngược chiều, cả chuỗi (frame 2–24) | Mỗi người để một kích thước (Long/Phúc 4,40 × 2,01 × 1,98; Hiếu 4,25 × 1,85 × 1,95; Phú 4,70 × 1,86 × 2,02). Dùng kích thước nào cho một Track? | **4,40 × 1,86 × 2,02** cho mọi frame. Hiếu đo đám điểm ở f11–22 (kể cả khi xe rất gần, hàng nghìn điểm): dài 4,1–4,4 m, rộng 1,8–1,9 m, cao 1,95–2,05 m. Dài theo Long/Phúc, rộng và cao theo Phú. Phú đã đồng ý | Hiếu |
| 15 | Pedestrian đi về phía xe bên phải, f11 ở (32,6; −5,2), f16 ở (30,64; −4,78) | Cao 1,67 m (đã chốt ở frame gối 11) hay cao hơn? | **1,86 m** cho cả Track (Phú đề xuất, Hiếu đo lại). Từ f16 trở đi đỉnh đám điểm cao 1,84–1,90 m; ở f8–15 người còn xa 31–33 m, tia LiDAR thưa nên đo thiếu đầu. Long và Phúc dùng 1,86 khi gộp Track ở Phase 2 | Hiếu |
