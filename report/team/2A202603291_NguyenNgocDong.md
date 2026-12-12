# Báo cáo cá nhân — NguyenNgocDong-2A202603291

## 1. Thông tin thành viên

- Họ tên: Nguyễn Ngọc Đồng
- MSSV: 2A202603291
- Email: Cập nhật trên LMS (ẩn email cá nhân trên repo công khai)
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): `3–7` (gối frame `3` với STT 1 và frame `7` với STT 3)
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Quản lý sổ quyết định `QUYET_DINH.md`, ghi nhận các ca khó và quy ước đồng thuận từ bước hiệu chỉnh frame 0 và frame 12.
- Gán nhãn cuboid Phase 1 và tracking + `gid` Phase 2 cho khúc frame `3–7`.
- Kiểm chéo khúc STT 3 (`7–11`) và phối hợp xử lý bất đồng tại cả hai frame gối `3` và `7`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và 12, tổng hợp và chốt 10 quy ước bổ sung trong `QUYET_DINH.md` (lọc vật phía sau camera `x < 0`, giữ `Cyclist` từ F0, giữ `Van` xuyên suốt, chuẩn hướng `~180°` và chuẩn kích thước).
- **Phase 1 (cuboid):** Bản gốc `nop_bai/p1/goc/2.json` gồm 80 cuboid trên 5 frame `3–7`; tệp này được tạo với sự hỗ trợ của công cụ AI rồi xuất thành tệp tham khảo, không phải 80 cuboid tự vẽ tay hoàn toàn trên CVAT. Sau kiểm chéo với STT 1, loại bỏ `Car` `(40.1, 5.9)` bị che nặng sát ngưỡng 40 m để đồng bộ với khúc 1 và khúc 3, đồng thời bổ sung 1 `Pedestrian` lẻ ở F4 vào `nop_bai/p1/2.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc STT 3 (`7–11`), phát hiện 20 khối `Pedestrian` phía sau camera (`x < 0`), lỗi đổi nhãn `Van → Car`, thiếu `Car` `(31.8, 6.4)` và `Pedestrian` `(21.4→22.5, -9.1)`, giúp giảm mạnh sai lệch ở frame gối 7.
- **Phase 2 (tracking & `gid`):** Nhận bàn giao `gid` `1–16` từ STT 1 tại frame gối 3, gộp 16 Track trong khúc `3–7`, đánh dấu `Outside` tại F5 cho `gid = 10` và `Occluded` tại F7 cho `gid = 3`, bàn giao tiếp `gid` tại frame gối 7 cho STT 3.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành tốt khúc `3–7` với độ khít kích thước ổn định làm chuẩn tham chiếu cho cả frame gối 3 và 7, giữ đầy đủ sổ quyết định `QUYET_DINH.md`.
- Bài học rút ra: Khi một vật ở sát ranh giới 40 m bị che khuất nặng, cần trao đổi sớm với hai thành viên kề bên để thống nhất có gán hay không, tránh tạo mảnh đứt đoạn giữa các khúc.
