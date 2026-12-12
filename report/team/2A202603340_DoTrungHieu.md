# Báo cáo cá nhân — Đỗ Trung Hiếu - 2A202603340

## 1. Thông tin thành viên

- Họ tên: Đỗ Trung Hiếu
- MSSV: 2A202603340
- Email: (bổ sung)
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 11–16, gồm cả 2 frame gối: frame 11 (với Phúc) và frame 16 (với Phú).
- Giữ biên bản kiểm chéo `KIEM_CHEO.md`. Kiểm khúc của Phú (frame 16–24), tự rà khúc của mình, rồi theo dõi trạng thái "Đã sửa" của từng lỗi.
- Phase 2: gộp Track và điền `gid` cho khúc 11–16 (chưa làm, xem mục 3).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** (bổ sung)

- **Phase 1 (cuboid):**
  - **Cách làm.** Các khối được tạo với sự hỗ trợ của trợ lý AI (Claude) bằng script phân tích point cloud, rồi ghi vào CVAT. Script làm các việc sau:
    - Tách cụm điểm, phân lớp theo hình dạng ở ba hình chiếu và theo chuyển động qua các frame.
    - Đo kích thước, lấy cao độ mặt đường quanh từng vật.
    - Đặt hướng theo chiều di chuyển.
  - **Ngoại lệ.** 5 khối Pedestrian ở frame 11 do mình vẽ tay trước trong CVAT. Script chỉ chỉnh lại vị trí và kích thước của 5 khối này.
  - **Kết quả bản gốc** (`goc/4.json`): 90 khối, gồm 66 Pedestrian, 12 Car, 6 Van, 6 Cyclist.
  - **Ca khó trong bản gốc:**
    - Frame 15–16 bị lệch tọa độ: nâng lên khoảng 0,77 m và 1,25 m, trôi ngang khoảng 0,3–0,4 m. Mình bù độ lệch này (đo trên tường, cây, cột đứng yên) để đáy khối chạm đường và xe đỗ giữ nguyên kích thước.
    - Loại các vật không phải đối tượng: cây, biển báo, bảng mỏng, hàng rào, xe đạp dựng.
    - Không gán xe buýt (QUYET_DINH mục 5).
  - **Hạn chế của bản gốc.** Bản gốc dựa vào LiDAR, chưa đối chiếu đủ với ảnh camera. Vì vậy nó còn gán vật đã ra khỏi khung ảnh và thiếu vài vật có trong ảnh (xem phần tự rà bên dưới).

- **Kiểm chéo & sửa lỗi:**
  - Ghi 15 dòng trong `KIEM_CHEO.md`:
    - 5 dòng kiểm khúc của Phú: khối dưới 10 điểm, khối lơ lửng, hướng người đi bộ.
    - 4 dòng so frame gối 16 với Phú.
    - 6 dòng tự rà khúc của mình.
  - Sửa khúc của mình theo biên bản (commit `d5d4925`), bản sửa còn 66 khối:
    - Xóa 32 khối không thấy trong ảnh camera (QUYET_DINH mục 9).
    - Gán bổ sung 8 khối: Car ở x ≈ 31,6 cho f11–14; 2 người ở trạm xe buýt và Car bị che ở f16; 1 người ở trạm xe buýt ở f15. Người thứ hai ở trạm xe buýt f15 chỉ có 6 điểm nên không gán.
    - Sửa `truncated` cho 7 khối bị cắt ở mép ảnh (QUYET_DINH mục 10).
  - Kiểm bản sửa của Phú (`62f9256`) trên point cloud (commit `d956879`):
    - Xác nhận 5 dòng đã sửa: đáy chạm đường, lệch ≤ 0,02 m; dài/rộng ở frame gối đã khớp.
    - Phát hiện thêm lỗi hướng: người thứ hai ở x ≈ 45 (f20–24) đi chéo khoảng −44° nhưng khối để −90°. Đã ghi dòng mới và báo Phú.
  - Tình trạng: 14/15 lỗi đã sửa, còn 1 lỗi chờ Phú sửa.

- **Phase 2 (tracking & `gid`):** chưa thực hiện tại thời điểm viết báo cáo, sẽ bổ sung sau.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json` (Phase 2 chưa có `nop_bai/p2/goc/4.json`).
- Bản sau sửa: `nop_bai/p1/4.json` (Phase 2 chưa có `nop_bai/p2/4.json`).
- Ghi nhận khác: `KIEM_CHEO.md`. Commit `292389c` (cuboid Phase 1), `6818ff2` (kiểm chéo khúc Phú và tự rà), `d5d4925` (sửa theo kiểm chéo), `d956879` (kiểm bản sửa của Phú).

## 5. Tự đánh giá và bài học rút ra

- **Phải đối chiếu ảnh camera từ đầu.** Lỗi lớn nhất của bản gốc là dựa gần như hoàn toàn vào point cloud. Trong khi đó, guideline và QUYET_DINH mục 9 yêu cầu chỉ gán vật thấy trong ảnh. Kết quả là phải xóa 32/90 khối và bổ sung 8 khối. Lần sau cần đối chiếu từng vật với ảnh camera ngay khi gán, nhất là vật ở sát hai mép ảnh.
- **Kiểm tra tọa độ giữa các frame trước khi gán.** Frame 15–16 bị lệch cao độ; nếu không phát hiện thì mọi khối sẽ lơ lửng hoặc ăn xuống đất.
- **Đo trên dữ liệu khi kiểm chéo.** Đo đáy khối so với mặt đường, đo hướng từ chuyển động qua nhiều frame. Nhờ vậy lỗi có số liệu cụ thể và người được báo dễ sửa đúng. Ví dụ: lỗi hướng −44° so với −90°.
- **Tự đánh giá về cách làm.** Phần lớn khối được tạo bằng script có AI hỗ trợ thay vì gán tay từng khối trong CVAT. Mình cần trao đổi với nhóm và giảng viên xem cách làm này có phù hợp với quy định của bài không.
