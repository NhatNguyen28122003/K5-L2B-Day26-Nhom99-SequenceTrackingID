# Báo cáo cá nhân — DangThuThuy-2A202603263

## 1. Thông tin thành viên

- Họ tên: Đặng Thu Thúy
- MSSV: 2A202603263
- Email: Cập nhật trên LMS (ẩn email cá nhân trên repo công khai)
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): `16–24` (gối frame `16` với STT 4)
- Vai trò trong nhóm: Kiểm hướng & kích thước

## 2. Phần việc phụ trách

- Rà soát độ lệch hướng (> 15°) và độ lệch kích thước (> 15%) giữa các thành viên trên các frame gối thông qua `khac_biet_p1.csv` và `khac_biet_p2.csv`.
- Gán nhãn cuboid Phase 1 và tracking + `gid` Phase 2 cho khúc frame `16–24` (9 frame cuối chuỗi).
- Kiểm chéo khúc STT 1 (`0–3`) và xử lý các tình huống che khuất tạm thời ở đoạn cuối chuỗi.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu kích thước và hướng của các lớp xe/người ở CP2 để xây dựng khung kích thước chuẩn cho nhóm.
- **Phase 1 (cuboid):** Hoàn thiện 71 cuboid trên 9 frame `16–24` (lưu bản gốc tại `nop_bai/p1/goc/5.json`). Sau kiểm chéo với STT 4 tại frame gối 16, điều chỉnh chiều dài/cao 2 `Pedestrian` bên phải (`0,76→0,66 m` và `0,80×1,83→0,68×1,72 m`) trong `nop_bai/p1/5.json` để lệch < 6% và đạt 0 lỗi khi ghép.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc STT 1 (`0–3`), chỉ ra 3 vật bị bỏ sót (`Cyclist` và 2 `Pedestrian` trái) cùng lỗi kích thước quá lớn của `Car`/`Van`/`Pedestrian`, giúp đồng bộ kích thước xuyên suốt cả 25 frame.
- **Phase 2 (tracking & `gid`):** Nhận bàn giao `gid` từ STT 4 tại frame 16, gộp 11 Track trong khúc `16–24`, cấp mới `gid = 19` cho `Car` đỗ thứ 4 lộ rõ từ frame 18, xử lý chuẩn 3 ca che khuất tạm thời bằng `Occluded` (`gid = 3` trên F17–F20, `gid = 17` trên F19, `gid = 18` trên F22) và đặt `Outside` đúng frame rời vùng cho `gid = 2, 4, 12, 13, 18`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành trọn vẹn 9 frame cuối có nhiều tình huống che khuất tạm thời nhất trong chuỗi, bảo đảm không vỡ Track và không lệch kích thước > 15% tại frame gối 16.
- Bài học rút ra: Khi xử lý các vật bị xe chạy ngang che khuất hoàn toàn qua nhiều frame (như `gid = 3` trên F17–F20), việc đánh dấu `Occluded` thay vì xóa khối và đặt `Outside` ngay khi vật rời vùng giúp Track ghép lên CVAT mượt mà và giữ nguyên một màu xuyên suốt.
