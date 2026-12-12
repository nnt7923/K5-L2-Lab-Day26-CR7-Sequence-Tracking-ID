# Ghi chú hiệu chỉnh của Phúc — frame 0 và 12

Trần Nguyễn Hữu Phúc (STT 3) gửi Long để đối chiếu và tổng hợp vào [sổ quyết định của nhóm](QUYET_DINH.md). Các đề xuất dưới đây chờ nhóm xác nhận.

| Frame | Car | Van | Truck | Pedestrian | Cyclist | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 3 | 1 | 0 | 11 | 1 | 16 |
| 12 | 3 | 1 | 0 | 11 | 1 | 16 |

Số liệu lấy từ bản backup P1 của Phúc trước khi đối chiếu với nhóm.

| Frame, vật | Quan sát của Phúc | Đề xuất để nhóm chốt |
|---|---|---|
| 12, Pedestrian gần (16,12; −5,13) | Người đi bộ sải chân dài. Phúc kéo box dài khoảng 1,03 m để bao hết hai bàn chân. | Ở Phase 1, dùng kích thước tham khảo 0,60 m để rà soát. Nếu sải chân lớn hơn, chỉnh box vừa ôm hai bàn chân trong Top và kiểm tra đáy chạm mặt đường trong Side. |
| 0, Van chạy ngược chiều | Bản hiệu chỉnh của Phúc có một box Van với tâm ở tọa độ point cloud khoảng (41,11; 3,24). Sổ nhóm đã có mục 2 về ca này. | Đo khoảng cách từ xe ghi hình đến tâm Van. Nếu kết quả vượt 40 m theo cách đo nhóm thống nhất, bỏ box này. Sau đó đếm lại số vật ở frame 0. |
