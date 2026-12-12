# Chia việc nhóm CR7 — Day 26 (Sequence Tracking ID)

Repo: https://github.com/nnt7923/K5-L2-Lab-Day26-CR7-Sequence-Tracking-ID
CVAT: `http://localhost:8080` (bản **2.81.0**) · Nhóm **5 người** → mọi lệnh dùng `--so-nguoi 5`, ghép đủ `1.json … 5.json`.

## 1. Bảng phân công

| STT | Thành viên | Khúc (frame) | Frame gối với | Vai trò chính | Giữ tệp | Kiểm chéo khúc của |
|--:|---|---|---|---|---|---|
| 1 | Ngô Ngọc Trường | 0–3 | 3 (với Long) | Trưởng nhóm | `TEAM.md`, ghép tệp, push, nộp form | Long (2) |
| 2 | Vũ Văn Long | 3–7 | 3 (Trường), 7 (Phúc) | Giữ guideline | `QUYET_DINH.md` | Phúc (3) |
| 3 | Trần Nguyễn Hữu Phúc | 7–11 | 7 (Long), 11 (Hiếu) | Giữ sổ ID | `SO_ID.csv` | Hiếu (4) |
| 4 | Đỗ Trung Hiếu | 11–16 | 11 (Phúc), 16 (Phú) | QC | `KIEM_CHEO.md` | Phú (5) |
| 5 | Nguyễn Đình Phú | 16–24 | 16 (Hiếu) | Kiểm hướng/kích thước + viết báo cáo nhóm | `report/team/group_report.md` | Trường (1) |

**Tệp của riêng từng người** (thay `<STT>` bằng số của mình):

- `nop_bai/p1/<STT>.json` và `nop_bai/p1/goc/<STT>.json`
- `nop_bai/p2/<STT>.json` và `nop_bai/p2/goc/<STT>.json`
- Báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (đã tạo sẵn, chỉ việc điền).

## 2. Lịch làm việc

| Phút | Cả nhóm làm gì | Ai chốt |
|---|---|---|
| 0–20 | Clone repo, bật CVAT 2.81.0, **Create from backup** `cvat/d26_nhom_backup.zip`, đổi tên task thành `P1`. Đọc `GUIDELINE.md`, `PHOI_HOP.md` | Trường |
| 20–40 | Mỗi người tự gán **frame 0 và 12**, so với nhau (số vật, lớp, kích thước, hướng) | Long ghi vào `QUYET_DINH.md` |
| 40–110 | **Phase 1:** gán cuboid (chế độ **Shape**) trong khúc của mình, kể cả frame gối. Xuất file, chép vào `goc/`, push | Từng người |
| 110–125 | So frame gối với người kề bên, kiểm chéo theo vòng, sửa lỗi | Hiếu ghi `KIEM_CHEO.md` |
| 125–130 | Ghép, xử lý `khac_biet_p1.csv`, tự kiểm, **commit `Phase 1`**, push, nộp form | Trường |
| 130–140 | Nghỉ | |
| 140–200 | **Phase 2:** `git pull`, tạo `nhom_p1.zip`, mở task `P2`, Merge thành Track, điền `gid` | Phúc giữ `SO_ID.csv` |
| 200–225 | Ghép `--track`, xử lý `khac_biet_p2.csv`, tua 25 frame với **Color by → Instance** | Trường + Phú |
| 225–240 | Hoàn thiện báo cáo, tự kiểm, push, **mỗi người tự nộp link repo trên LMS** | Cả nhóm |

## 3. Việc của từng người

### Mọi thành viên (bắt buộc)

1. **Phase 1:**
   - Vẽ cuboid cho **mọi vật** trong khúc của mình: ≤ 40 m, ≥ 10 điểm LiDAR, thấy được trong ảnh camera.
   - Đặt `occlusion`, `truncated`, `uncertain`; để trống `gid`. Lưu bằng `Ctrl+S`.
2. **Xuất file:** Tasks → menu task → **Backup Task**, tải zip ở trang Requests, giải nén **ở ngoài thư mục repo**, lấy `annotations.json`.
   - Chép thành `nop_bai/p1/<STT>.json`.
   - Chép thêm một bản y hệt vào `nop_bai/p1/goc/<STT>.json`. **Từ đây không sửa bản trong `goc/` nữa** (điểm cá nhân chấm trên bản này).
   - Commit, push.
3. **Frame gối:** so từng vật với người kề bên (có/không, lớp, kích thước lệch ≤ 15%, hướng lệch ≤ 15°), lệch thì thống nhất rồi sửa.
4. **Kiểm chéo:** kiểm khúc của người kế tiếp theo bảng, báo lỗi cho Hiếu ghi vào `KIEM_CHEO.md`. Ai bị báo lỗi thì tự sửa trong CVAT, xuất lại và **chỉ ghi đè** `nop_bai/p1/<STT>.json`.
5. **Phase 2:**
   - Gộp khối của từng vật thành Track: bấm `M`, chọn khối ở **mọi frame** vật có mặt (`F` sang frame sau), bấm `M` lần nữa.
   - Điền `gid` trong `DETAILS`. Vật chỉ có 1 frame trong khúc vẫn điền `gid`.
   - Vật bị che hẳn rồi hiện lại: dùng **Occluded (`Q`)**. Vật ra khỏi vùng: dùng **Outside (`O`)**.
   - Xuất file vào `nop_bai/p2/<STT>.json` và `nop_bai/p2/goc/<STT>.json`.
6. Điền báo cáo cá nhân của mình trong `report/team/`.

### Trường — Trưởng nhóm (STT 1)

- Quản lý repo, đảm bảo mọi người clone được và push được.
- **Cấp `gid` đầu tiên** cho các vật trong frame 0–3, báo Phúc ghi vào `SO_ID.csv`.
- Ghép Phase 1 rồi chép `nhom_p1.json` thành `nop_bai/p1/nhom.json`:
  ```
  python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
  python tools/kiem_tra.py --phase 1 --so-nguoi 5
  ```
- Commit với lời nhắn **`Phase 1`**, push **trước phút 130**, nộp form Phase 1 (MSHV 5 người, link repo, 7 ký tự đầu commit, file `nhom.json`).
- Ghép Phase 2 rồi chép `nhom_p2.json` thành `nop_bai/p2/nhom.json`:
  ```
  python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
  python tools/kiem_tra.py --phase 2 --so-nguoi 5
  ```
- Ghi số dòng bất đồng (lần ghép đầu và sau khi sửa) để gửi Phú đưa vào báo cáo nhóm.

### Long — Giữ guideline (STT 2)

- Ghi mọi quyết định vào `QUYET_DINH.md`, đặc biệt từ buổi hiệu chỉnh frame 0 và 12: vật nào tính/không tính, lớp lẫn lộn (Car/Van, Pedestrian/Cyclist), cách lấy kích thước và hướng.
- Khi có bất đồng mà guideline chưa nói thì xem lại ảnh và point cloud, cho nhóm biểu quyết, Long chốt và ghi lại.
- Phase 2: ca "ra khỏi vùng rồi quay lại" mà cấp `gid` mới cũng phải ghi vào `QUYET_DINH.md`.

### Phúc — Giữ sổ ID (STT 3)

- Giữ `SO_ID.csv` với các cột `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`. Mô tả gồm màu và vị trí, ví dụ `1,Car,sedan trang ben trai,0,24,1`.
- Điều phối thứ tự cấp `gid`:
  1. Trường cấp trước.
  2. Long nhận `gid` của các vật ở frame 3 rồi mới cấp số mới.
  3. Phúc nhận ở frame 7.
  4. Hiếu nhận ở frame 11.
  5. Phú nhận ở frame 16.
- `gid` là số nguyên dương liên tiếp (`1`, `2`, `3`…), không có số 0 ở đầu, không trùng.
- Cuối bài, đối chiếu `SO_ID.csv` với `gid` thực tế trong `nop_bai/p2/nhom.json`.

### Hiếu — QC (STT 4)

- Giữ `KIEM_CHEO.md`, mỗi lỗi một dòng: Phase, người kiểm → chủ khúc, frame, vật, vấn đề, đã sửa (có/chưa).
- Nhắc vòng kiểm chéo đúng giờ: 1→2, 2→3, 3→4, 4→5, 5→1.
- Theo dõi đến khi mọi lỗi chuyển sang "đã sửa", và kiểm tra **không ai sửa nhầm file trong `goc/`**.

### Phú — Kiểm hướng/kích thước + báo cáo (STT 5)

- Rà kích thước và hướng ở các frame gối (3, 7, 11, 16) và trong `khac_biet_p1.csv` / `khac_biet_p2.csv`. Tham chiếu: Car 4×1,8×1,5 · Van 4,8×1,9×2 · Truck ≥ 6×2,3×2,8 · Pedestrian 0,6×0,6×1,75 · Cyclist 1,8×0,7×1,7.
- Phase 2: kiểm tra kích thước mỗi Track không đổi giữa các frame và không đổi lớp giữa chừng.
- Viết `report/team/group_report.md` gồm:
  - quy trình hiệu chỉnh;
  - bảng số dòng bất đồng trước/sau (lấy từ Trường);
  - 3 ca khó nhất (lấy từ Long);
  - đề xuất bổ sung guideline.
  - **Không để sót dấu `...`** (bản tự kiểm sẽ báo lỗi).

## 4. Quy tắc chung

- **Không dùng AI hay nhãn có sẵn (KITTI) để vẽ cuboid hoặc Track**, vi phạm là 0 điểm cả bài. Mọi khối đều phải gán tay.
- **Không commit:** file `.zip` (trừ `cvat/d26_nhom_backup.zip`), `annotations.json`, `task.json`, `data/pointcloud/`, `data/related_images/`. Chạy `git status --short` trước khi commit.
- Chỉ sửa đúng file của mình để tránh conflict. Luôn `git pull` trước khi push.
- **Sau commit `Phase 1`, không ai được động vào `nop_bai/p1/`.**
- Gặp lỗi Docker/CVAT/backup thì dừng, chụp màn hình lỗi, báo nhóm và Coach.
- Cuối buổi: **mỗi người tự nộp link repo trên LMS bằng tài khoản của mình** (ca chiều/tối: hạn trước 11h59 sáng hôm sau, GMT+7).
