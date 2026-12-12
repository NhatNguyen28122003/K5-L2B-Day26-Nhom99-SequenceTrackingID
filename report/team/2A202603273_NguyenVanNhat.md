# Báo cáo cá nhân — NguyenVanNhat-2A202603273

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Nhất
- MSSV: 2A202603273
- Email: NhatNguyen28122003 (GitHub, ẩn email cá nhân trên repo công khai)
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): `0–3` (gối frame `3` với STT 2)
- Vai trò trong nhóm: Trưởng nhóm, viết báo cáo

## 2. Phần việc phụ trách

- Fork và quản lý repo nhóm công khai `K5-L2B-Day26-Nhom99-SequenceTrackingID`, mời đủ 5 thành viên, điền `TEAM.md` và chép bộ sổ mẫu từ `mau/` ra thư mục gốc.
- Gán nhãn cuboid (Phase 1) và tracking + `gid` (Phase 2) cho khúc frame `0–3`.
- Chạy `tools/ghep.py` và `tools/kiem_tra.py` cho cả Phase 1 và Phase 2, kiểm tra cuối cùng, nộp Form Phase 1, tổng hợp báo cáo nhóm `report/team/group_report.md` và tự push bài lên GitHub.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 và 12 trên CVAT, tổng hợp các tệp JSON của nhóm để đối chiếu bất đồng và hoàn thiện CP2.
- **Phase 1 (cuboid):** Tự gán 52 cuboid trên 4 frame `0–3` (lưu bản gốc tại `nop_bai/p1/goc/1.json`). Sau kiểm chéo với STT 5 và đối chiếu `khac_biet_p1.csv` tại frame gối 3, bổ sung 3 vật bị sót (`Cyclist` và 2 `Pedestrian` vỉa hè trái) và chuẩn hóa kích thước `Car`, `Van`, `Pedestrian` trong `nop_bai/p1/1.json` để giảm lỗi về 0.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc STT 2 (phát hiện `Car` `(40.1, 5.9)` bị che nặng sát ranh giới 40 m và thiếu 1 `Pedestrian` ở F4), phối hợp điều phối sửa sạch 50 dòng trong `khac_biet_p1.csv` về 0.
- **Phase 2 (tracking & `gid`):** Gộp 16 Track trong khúc `0–3` và khởi cấp `gid` `1–16` cho các vật xuất hiện từ frame 0, ghép chuỗi 25 frame bằng `tools/ghep.py --track` đạt 19 Track và 0 lỗi trong `khac_biet_p2.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm & báo cáo: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `TEAM.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành đầy đủ vai trò trưởng nhóm, đảm bảo tiến độ 5 checkpoint, giữ nguyên vẹn bản gốc cá nhân `goc/` và đưa `tools/kiem_tra.py` về `0 lỗi`.
- Bài học rút ra: Cần chốt khung kích thước chuẩn thật chặt ngay từ CP2 (tránh vẽ `Pedestrian` quá rộng `0,81 m` hay `Van` dài `5,91 m`) và chạy `tools/ghep.py` sớm để giảm khối lượng sửa lỗi ở frame gối.
