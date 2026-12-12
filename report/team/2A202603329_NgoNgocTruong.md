# Báo cáo cá nhân — Ngô Ngọc Trường - 2A202603329

## 1. Thông tin thành viên

- Họ tên: Ngô Ngọc Trường
- MSSV: 2A202603329
- Email: nntruong79230@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Gán cuboid và tracking khúc frame 0–3. Việc trưởng nhóm: ghép, kiểm chéo.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Ca khó: hướng nhóm 5 người, xe không có lớp.
- **Phase 1 (cuboid):** Gán cuboid khúc frame 0–3.
- **Kiểm chéo & sửa lỗi:** Frame 3 lệch với Long: bàn với Long rồi chốt, vì phần của tôi có vẻ hơi lệch so với mẫu tôi tham khảo.
- **Phase 2 (tracking & `gid`):** Sửa lại theo những gì đã chốt và bàn.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md` (mục 1–4), `SO_ID.csv` (gid 1–17), `KIEM_CHEO.md` (lượt Phú → Trường)
- Commit chính:
  - `c4413bd` — dựng khung nhóm (`TEAM.md`, sổ, báo cáo cá nhân) và `CHIA_VIEC.md`
  - `47c0938` — ghi 4 ca khó hiệu chỉnh frame 0, 12 vào `QUYET_DINH.md`
  - `97fc182` — bản gốc Phase 1 (`nop_bai/p1/goc/1.json`, 96 khối)
  - `9dd67b5` — sửa frame 0–3 theo kiểm chéo/frame gối 3 với Long
  - `9a2d454` — commit Phase 1: `nop_bai/p1/nhom.json` (297 khối, `kiem_tra.py` 0 lỗi)
- Số liệu ghép Phase 1 (`khac_biet_p1.csv`): 32 dòng ở lần ghép đầu → 25 → 13 → 11 → 0

## 5. Tự đánh giá và bài học rút ra

Tôi gán các shape Car khá ổn. Nếu làm lại, tôi sẽ chốt cùng nhóm trước khi gán.
