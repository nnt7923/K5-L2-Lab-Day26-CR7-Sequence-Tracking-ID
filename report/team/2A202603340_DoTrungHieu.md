# Báo cáo cá nhân — Đỗ Trung Hiếu - 2A202603340

## 1. Thông tin thành viên

- Họ tên: Đỗ Trung Hiếu
- MSSV: 2A202603340
- Email: kudokdh2308@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 11–16, gồm cả 2 frame gối: frame 11 (với Phúc) và frame 16 (với Phú).
- Giữ biên bản kiểm chéo `KIEM_CHEO.md` cho cả nhóm. Kiểm khúc của Phú (frame 16–24) và Long (frame 3–7), tự rà khúc của mình, kiểm lại từng bản sửa rồi cập nhật trạng thái "Đã sửa".
- Phase 2: gộp Track và điền `gid` cho khúc 11–16, nhận `gid` từ Phúc ở frame 11 và bàn giao cho Phú ở frame 16.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):**
  - Mình **không có bản gán độc lập frame 0** trong buổi hiệu chỉnh: file của mình chỉ có khúc 11–16, không có khối nào ở frame 0. Các quy ước chốt từ buổi hiệu chỉnh (QUYET_DINH mục 5–13: không gán xe buýt, mốc 40 m đo từ xe ghi hình đến tâm vật, hướng người đi bộ theo di chuyển, chỉ gán vật thấy trong ảnh, `truncated`, xe đỗ giữ nguyên kích thước) mình áp dụng khi gán và khi sửa Phase 1.
  - **Frame 12** nằm trong khúc của mình nên được gán trong Phase 1. Đối chiếu sau với bản hiệu chỉnh frame 12 của 4 bạn: bản sửa của mình có 12 vật (7 Pedestrian, 3 Car, 1 Van, 1 Cyclist), khớp đúng số vật, lớp và vị trí với Phúc và Phú. Long gán thêm 1 người ở xa (49,0; 2,4). Trường gán thêm 3 người lề phải đã ra khỏi khung ảnh và 2 Car (29,7; 6,3), (37,1; 6,7), nhưng thiếu Car sau Mercedes (31,6; 6,5).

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
  - **Giữ biên bản `KIEM_CHEO.md` cho cả nhóm** (50 dòng tính đến lúc viết). Ngoài các dòng của mình, mình ghi giúp kết quả kiểm khúc Long → Phúc (10 dòng) và dòng Phase 2 của Trường, rồi cập nhật cột "Đã sửa" sau mỗi lần có bản sửa mới.
  - **Các dòng mình phát hiện hoặc liên quan đến khúc của mình (28 dòng):**
    - Kiểm khúc của Phú (f16–24), 5 dòng: khối dưới 10 điểm, khối lơ lửng, hướng người đi bộ. 3 dòng đã sửa, 1 dòng sửa một phần, còn 1 lỗi hướng (người thứ hai ở x ≈ 45, f20–24, đi chéo khoảng −44° nhưng khối để −90°) chờ Phú.
    - Frame gối 16 với Phú, 4 dòng: đều đã sửa.
    - Tự rà khúc của mình, 6 dòng: đều đã sửa.
    - Frame gối 11 với Phúc, 8 dòng lệch kích thước quá 15%: chốt theo kích thước của mình. 6 dòng đã sửa, 2 dòng sửa một phần (Cyclist chưa dùng kích thước đã chốt, 1 người đi bộ còn lệch dài 0,23 m).
    - Kiểm khúc của Long (f3–7), 4 dòng: kích thước người đi bộ và Cyclist chuyển sang Phase 2 theo đề nghị của Long. Chiều cao người đi bộ và Car x ≈ 31,8 vẫn chưa sửa, dù 2 dòng này sửa ngay được mà không làm lệch frame 7.
    - Kiểm lại bản sửa của Phúc, 1 dòng mới: 2 người đi bộ lệch dài quá 0,2 m giữa các frame, đã sửa.
  - **Sửa khúc của mình theo biên bản** (commit `d5d4925`), bản sửa còn 66 khối:
    - Xóa 32 khối không thấy trong ảnh camera (QUYET_DINH mục 9).
    - Gán bổ sung 8 khối: Car ở x ≈ 31,6 cho f11–14; 2 người ở trạm xe buýt và Car bị che ở f16; 1 người ở trạm xe buýt ở f15. Người thứ hai ở trạm xe buýt f15 chỉ có 6 điểm nên không gán.
    - Sửa `truncated` cho 7 khối bị cắt ở mép ảnh (QUYET_DINH mục 10).
  - **Kiểm từng bản sửa trên point cloud** trước khi ghi "đã sửa": đếm điểm trong khối, đo đáy khối so với mặt đường, so kích thước giữa các frame và ở frame gối. Đã kiểm các bản sửa: Phú `62f9256`, Long `757f0a3`, Phúc `8b62727` và `5635df0`. Ví dụ ở bản `5635df0`, ghép cả nhóm đã hết lỗi lệch 15%, nhưng mình vẫn phát hiện Cyclist chỉ được chỉnh cho lọt ngưỡng ở hai đầu chứ chưa theo kích thước đã chốt.
  - **Kiểm bản sửa của Trường** (`5640b89`, sửa trên `nop_bai/p2/1.json`) theo 8 dòng Phú ghi: 7 dòng đã sửa đúng, dòng Van ở f1 "không sửa" kèm lý do của Trường. Mình thêm 1 dòng Phase 2 vì Trường còn để gid 11 cao 1,67 (nhóm đã chốt 1,86) và gid 7 là 0,45 × 0,52 × 1,66 (các khúc sau dùng 0,45 × 0,50 × 1,61).
  - **Frame gối 16 ở Phase 2:** so `p2/4.json` của mình với `p2/5.json` của Phú, cả 11 vật trùng `gid`, vị trí và kích thước.
  - **Kết quả Phase 1 của nhóm:** ghép 297 khối, 0 chỗ lệch ở frame gối; `tools/kiem_tra.py --phase 1` đạt, 0 lỗi.

- **Phase 2 (tracking & `gid`):**
  - **Cách làm.** Tạo task `P2` trên CVAT từ bản Phase 1 đã sửa của khúc 11–16 (tạo từ bản backup khúc của mình, vì lúc đó `nhom_p1.zip` chưa ghép được do còn thiếu `1.json`). Các khối được gộp thành Track với sự hỗ trợ của trợ lý AI (Claude): script nối khối của cùng một vật qua các frame theo vị trí (sau khi bù độ lệch tọa độ ở f15–16), rồi ghi vào CVAT.
  - **Kết quả** (`nop_bai/p2/4.json`): 13 Track và 1 khối đơn, đủ 66 khối hiện như Phase 1. Mỗi Track giữ một kích thước ở mọi frame.
    - **Outside:** Car đỗ gần (`gid` 13) và Cyclist (12) ở f14, người đi bộ lề phải (5) ở f15, khi các vật này ra khỏi khung camera.
    - **Occluded:** Car sau Mercedes (15) ở f15 chỉ còn 6 điểm LiDAR, nên giữ một Track và đặt keyframe Occluded ở f15. Guideline chỉ nói rõ ca bị che hoàn toàn (0 điểm), ca này cần nhóm xác nhận.
    - **Khối đơn:** người thứ hai ở trạm xe buýt chỉ có ở f16, vẫn có `gid` để Phú nối tiếp.
  - **`gid`.** 12 vật ở frame gối 11 nhận `gid` từ Phúc (5–15 và 17), khớp `SO_ID.csv`. Mình cấp mới `gid` 18 (người ở trạm xe buýt, f15–16) và 19 (người thứ hai ở trạm xe buýt, f16), ghi vào `SO_ID.csv`, rồi gửi Phú bảng `gid` ở frame 16.
  - **Thống nhất kích thước xuyên khúc** để Track không đổi kích thước ở frame gối:
    - 8 vật ở frame 11 bị lệch quá 15% giữa Phúc và mình: chốt theo kích thước của mình (cố định ở f11–16), Phúc sửa theo.
    - Van: đo đám điểm ở f11–22 (dài 4,1–4,4 m, rộng 1,8–1,9 m, cao 1,95–2,05 m), đề xuất **4,40 × 1,86 × 2,02** cho cả chuỗi, Phú đồng ý (QUYET_DINH mục 14).
    - Người đi bộ `gid` 11: Phú phát hiện khối 1,67 m hụt đầu ở f16. Mình đo lại thấy từ f16 đỉnh điểm cao 1,84–1,90 m (ở xa 31–33 m tia LiDAR thưa nên đo thiếu), đổi cả Track thành **1,86 m** (QUYET_DINH mục 15).
  - **Kiểm tra trước khi nộp.** `goc/4.json` giống hệt `4.json`. `tools/kiem_tra.py --phase 2` không báo lỗi nào về file của mình.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`.
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`.
- Ghi nhận khác: `KIEM_CHEO.md`. Commit `292389c` (cuboid Phase 1), `6818ff2` (kiểm chéo khúc Phú và tự rà), `d5d4925` (sửa theo kiểm chéo), `d956879` (kiểm bản sửa của Phú), `95e88f1`, `66b15b2`, `61b517d` (ghi và kiểm bản sửa của Phúc), `9964ff5` (11 chỗ lệch ở frame gối và kiểm khúc Long), `7a76d8b` (cập nhật dòng khúc Long), `7e0a9bf` (chốt kích thước Van và chiều cao người `gid` 11), `3d691a4` (Phase 2 khúc 11–16 và `gid` 18–19), `60f06d9` (kiểm bản sửa của Trường). Sổ `SO_ID.csv`, `QUYET_DINH.md` mục 14–15.

## 5. Tự đánh giá và bài học rút ra

- **Phải đối chiếu ảnh camera từ đầu.** Lỗi lớn nhất của bản gốc là dựa gần như hoàn toàn vào point cloud. Trong khi đó, guideline và QUYET_DINH mục 9 yêu cầu chỉ gán vật thấy trong ảnh. Kết quả là phải xóa 32/90 khối và bổ sung 8 khối. Lần sau cần đối chiếu từng vật với ảnh camera ngay khi gán, nhất là vật ở sát hai mép ảnh.
- **Kiểm tra tọa độ giữa các frame trước khi gán.** Frame 15–16 bị lệch cao độ; nếu không phát hiện thì mọi khối sẽ lơ lửng hoặc ăn xuống đất.
- **Đo trên dữ liệu khi kiểm chéo.** Đo đáy khối so với mặt đường, đo hướng từ chuyển động qua nhiều frame. Nhờ vậy lỗi có số liệu cụ thể và người được báo dễ sửa đúng. Ví dụ: lỗi hướng −44° so với −90°.
- **Tự đánh giá về cách làm.** Phần lớn khối được tạo bằng script có AI hỗ trợ thay vì gán tay từng khối trong CVAT. Mình cần trao đổi với nhóm và giảng viên xem cách làm này có phù hợp với quy định của bài không.
