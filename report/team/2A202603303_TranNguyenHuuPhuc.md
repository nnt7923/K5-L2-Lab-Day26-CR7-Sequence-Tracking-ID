# Báo cáo cá nhân — Trần Nguyễn Hữu Phúc - 2A202603303

## 1. Thông tin thành viên

- Họ tên: Trần Nguyễn Hữu Phúc
- MSSV: 2A202603303
- Email GitHub: 148366328+hhuuphucc@users.noreply.github.com
- STT trong nhóm: 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Hiệu chỉnh frame 0 và 12 cùng nhóm, sau đó gán cuboid và tạo Track cho khúc frame 7–11.
- Đối chiếu frame gối 7 với Vũ Văn Long và frame gối 11 với Đỗ Trung Hiếu. Kiểm chéo khúc 11–16 của Hiếu.
- Quản lý `SO_ID.csv`. Nhận `gid` từ Long ở frame 7, bàn giao `gid` cho Hiếu ở frame 11 và đối chiếu sổ với `nop_bai/p2/nhom.json` sau khi nhóm ghép bài.

## 3. Đóng góp cụ thể

### Hiệu chỉnh và Phase 1

Tôi gán thử 16 khối ở mỗi frame 0 và 12. Hai trường hợp cần thống nhất là cách đo khoảng cách đến xe Van ở frame 0 và cách đặt khối cho người đang sải chân ở frame 12. Nhóm chốt đo đến tâm vật từ vị trí xe ghi hình ở từng frame và kiểm tra cả hai bàn chân ở góc Top.

Trong khúc 7–11, bản xuất đầu tiên có 65 khối. Sau khi Long kiểm chéo, hai khối dưới ngưỡng 10 điểm LiDAR được loại khỏi bản chính. Xe đỗ ở frame 7 có 9 điểm và người đi bộ ở frame 9 có 3 điểm. Bản sau sửa còn 63 khối.

| Frame | 7 | 8 | 9 | 10 | 11 |
|---|---:|---:|---:|---:|---:|
| Số cuboid sau kiểm chéo | 13 | 14 | 12 | 12 | 12 |

### Kiểm chéo và Phase 2

Khi ghép Phase 1, nhóm phát hiện 3 chênh lệch kích thước ở frame 7 với Long và 8 ở frame 11 với Hiếu. Sau khi điều chỉnh, lần ghép đủ năm phần cho 297 khối và 0 dòng chênh lệch.

Tôi gộp các khối trong CVAT và xuất backup P2. Bản xử lý có 14 Track trong khúc 7–11. Xe đỗ sau Mercedes xuất hiện lại ở frame 8 và giữ `gid 15`. Người đi bộ ở lề phải mang `gid 6` ở cả hai đoạn 7–8 và 10–11, với trạng thái `Outside` tại frame 9 theo bản xuất.

Sổ nhóm có 21 ID. Khúc 7–11 dùng lại các ID đã cấp. Tôi dùng bảng bàn giao của Long cho frame 7 và đối chiếu 12 ID ở frame 11 với phần của Hiếu. Ví dụ, nhóm thống nhất kích thước người đi bộ `gid 9` là 0,75 × 0,61 × 1,74 m.

### Cách xử lý tệp

Tôi dùng Codex và Python để đếm điểm LiDAR, sửa các box sau kiểm chéo, điền ID theo bảng bàn giao, đối chiếu kích thước và cập nhật sổ. Ở Phase 2, công cụ loại một Track trùng tại frame 7 và nối hai đoạn của `gid 6`. Tệp `p2/goc/3.json` lưu bản sau bước xử lý ID này, trước khi đồng bộ kích thước. ZIP xuất trực tiếp từ CVAT được giữ riêng trên máy.

## 4. Bằng chứng

- Phase 1 — [bản xuất ban đầu](../../nop_bai/p1/goc/3.json) và [bản sau kiểm chéo](../../nop_bai/p1/3.json).
- Phase 2 — [bản đã điền ID](../../nop_bai/p2/goc/3.json) và [bản sau đồng bộ](../../nop_bai/p2/3.json).
- [Sổ ID](../../SO_ID.csv), [quyết định của nhóm](../../QUYET_DINH.md) và [biên bản kiểm chéo](../../KIEM_CHEO.md).

## 5. Tự đánh giá và bài học rút ra

Phần tôi cần cải thiện là kiểm tra số điểm của vật ở sát ngưỡng trước khi xuất. Hai khối bị loại ở frame 7 và 9 cho thấy cần xem cả các frame liền kề để nhận ra vật khi nó xuất hiện lại. Lần sau, tôi sẽ lưu riêng bản xuất trực tiếp và đối chiếu kích thước từng Track từ đầu khúc đến cuối khúc trước khi bàn giao.
