# Báo cáo cá nhân — NguyenQuocHung-2A202603324

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Hưng
- MSSV: 2A202603324
- Email: Cập nhật trên LMS (ẩn email cá nhân trên repo công khai)
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): `11–16` (gối frame `11` với STT 3 và frame `16` với STT 5)
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Quản lý biên bản kiểm chéo `KIEM_CHEO.md` cho cả Phase 1 và Phase 2, theo dõi trạng thái xử lý toàn bộ lỗi tại các frame gối `3, 7, 11, 16`.
- Gán nhãn cuboid Phase 1 và tracking + `gid` Phase 2 cho khúc frame `11–16`.
- Kiểm chéo khúc STT 5 (`16–24`) và phối hợp cấp `gid` mới cho các vật bắt đầu xuất hiện trong khúc `11–16`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và 12, góp phần nhận diện lỗi trùng khối và chênh lệch kích thước để nhóm chốt quy ước ở CP2.
- **Phase 1 (cuboid):** Tự gán 67 cuboid trên 6 frame `11–16` (lưu bản gốc tại `nop_bai/p1/goc/4.json`) với độ nhất quán cao, bám sát đúng 10 quy ước trong `QUYET_DINH.md` nên khớp rất tốt ở cả frame gối 11 và frame gối 16.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc STT 5 (`16–24`), phát hiện 2 `Pedestrian` bên phải có chiều dài lệch 19–25% tại frame gối 16 và cập nhật đầy đủ 10 mục kiểm chéo Phase 1 & Phase 2 cùng trạng thái `Đã sửa` vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Nhận bàn giao `gid` từ STT 3 tại frame 11, gộp 14 Track trong khúc `11–16`, cấp mới `gid = 17` và `gid = 18` cho cặp `Pedestrian` xa mới xuất hiện từ frame 14, đặt đúng `Outside` cho các vật rời vùng gán (`gid = 6` tại F13, `gid = 1, 5` tại F14, `gid = 11` tại F16) và bàn giao cho STT 5 tại frame 16.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Khúc `11–16` đạt chất lượng rất ổn định ngay từ lần gán đầu tiên, thực hiện tốt vai trò QC giúp cả nhóm đưa sai lệch Phase 1 từ 50 dòng về 0 và Phase 2 đạt 0 lỗi.
- Bài học rút ra: Ghi nhận lỗi kiểm chéo cụ thể theo từng frame, tọa độ vật và phân rõ chủ khúc sửa giúp quá trình đồng bộ giữa 5 thành viên diễn ra nhanh gọn và không phát sinh xung đột file.
