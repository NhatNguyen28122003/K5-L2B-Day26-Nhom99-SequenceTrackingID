# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 5 → STT 1 | 0–3 | Cyclist `(29.6→26.6, 4.2)` & 2 Pedestrian `(20.8→21.6, 8.0/8.6)` | Bỏ sót 3 vật đã chốt ở CP2 trong khúc `0–3` (gây lỗi `chỉ người 2 gán` tại frame gối 3) | Đã sửa |
| Phase 1 | STT 5 → STT 1 | 0–3 | Car `(24.1, 6.2)`, Van `(41.7→39.1, 3.1–3.3)`, 9 Pedestrian | Kích thước vẽ lớn hơn > 15% so với chuẩn nhóm (`Van` dài 5,91 m; `Car` 4,55 m; `Pedestrian` 0,81–1,31 m) | Đã sửa |
| Phase 1 | STT 1 → STT 2 | 3–7 | Car `(40.1, 5.9)` & Pedestrian `(20.6, -9.2)` ở F4 | `Car` sát ranh giới 40 m bị che nặng chỉ người 2 gán (gây lệch tại F3 và F7); thiếu 1 `Pedestrian` lẻ ở F4 | Đã sửa |
| Phase 1 | STT 2 → STT 3 | 7–11 | 4 Pedestrian phía sau xe (`x < 0`, 20 khối trên F7–F11) | Gán nhầm vật nằm phía sau xe không thấy trong ảnh camera (vi phạm `QUYET_DINH.md` #1) | Đã sửa |
| Phase 1 | STT 2 → STT 3 | 7–11 | Van `(35.0→31.0, 3.6)` | Gán nhầm lớp `Car` thay vì `Van` (vi phạm `QUYET_DINH.md` #4) | Đã sửa |
| Phase 1 | STT 2 → STT 3 | 7–11 | Car `(31.8, 6.4)`, Pedestrian `(21.4→22.5, -9.1)`, 2 Pedestrian F10 `(23.4, 8.0/8.5)` | Thiếu `Car` đỗ trên F8–F11, thiếu `Pedestrian` lẻ F7–F11, thiếu 2 `Pedestrian` trái ở F10 | Đã sửa |
| Phase 1 | STT 2 → STT 3 | 7–11 | Nhóm Pedestrian rìa phải (`y = -6.1` đến `-8.4`) & kích thước Pedestrian | Còn gán các `Pedestrian` đã ra khỏi mép phải ảnh camera; kích thước một số `Pedestrian` lệch > 15% (0,40–0,96 m) | Đã sửa |
| Phase 1 | STT 4 → STT 5 | 16–24 | 2 Pedestrian bên phải `(30.4, -3.3)` & `(30.7, -4.8)` | Chiều dài `0,76–0,80 m` lệch 19–25% so với STT 4 (`0,64 m`) tại frame gối 16 | Đã sửa |
| Phase 2 | STT 1 → STT 2 & STT 3 | 7 | `Car` (`gid=3`) & `Pedestrian` (`gid=9`, 1-frame tại F7 trong khúc STT 3) | Cần giữ liền mạch Track `gid=3` qua frame khuất tạm thời F7 (`occluded=true`) và điền đúng `gid=9` trên `CUBOID SHAPE` 1-frame ở F7 để `ghep.py --track` nối không vỡ ID | Đã sửa |
| Phase 2 | STT 3 → STT 4 & STT 5 | 16–24 | `Car` (`gid=3` F17–F20), `Pedestrian` (`gid=17` F19, `gid=18` F22) & các vật rời vùng gán | Kiểm tra đánh dấu đúng `Occluded` ở các frame che khuất hoàn toàn và `Outside` tại frame đầu vật rời khỏi vùng gán, ổn định kích thước suốt 19 Track | Đã sửa |
