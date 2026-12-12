# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom99 (K5 - L2B)
- Số thành viên: 5 người
- Repo nhóm: `https://github.com/NhatNguyen28122003/K5-L2B-Day26-Nhom99-SequenceTrackingID`
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Ở **CP1 (phút 0–20)**, cả 5 thành viên dựng CVAT 2.81.0, mở task `P1` từ `cvat/d26_nhom_backup.zip`, chia vai và chia khúc frame theo bảng nhóm 5 người (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`) với nguyên tắc gối 1 frame tại các mốc `3, 7, 11, 16`.
- Ở **CP2 (phút 20–40)**, các thành viên gán độc lập frame 0 và frame 12 rồi đặt cạnh nhau so đối chiếu số lượng vật, lớp, kích thước, hướng và thuộc tính. Ban đầu nhóm phát hiện **10 điểm bất đồng chính** (gán vật phía sau camera `x < 0`, lệch lớp `Cyclist`/`Pedestrian` ở F0 và `Van`/`Car` ở F12, ngược hướng 180° ở nhóm 3 `Pedestrian` F12, lệch kích thước `Car` từ 3,46 m đến 6,56 m và `Pedestrian` từ 0,47 m đến 0,97 m, trùng 8 khối tại F12, và chưa điền nhất quán `occlusion`/`truncated`).
- Nhóm biểu quyết theo đa số kết hợp [GUIDELINE.md](../../GUIDELINE.md) và ghi đầy đủ 10 quy ước bổ sung vào [QUYET_DINH.md](../../QUYET_DINH.md) trước khi tách ra làm Phase 1.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng báo lỗi trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm kiểm chéo, rà soát và xử lý xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 50 | 0 | Lệch kích thước quá 15% (27 dòng), thiếu/thừa vật ở frame gối (21 dòng, gồm vật phía sau camera `x < 0` ở STT 3 và 3 vật sót ở STT 1), khác lớp `Van`/`Car` (2 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Nhờ xử lý triệt để Phase 1 trước khi dựng Track, áp dụng đồng bộ sổ `SO_ID.csv` (`gid` 1–19), gắn `gid` cho vật 1-frame (`gid=9` tại F7) và đặt đúng `Occluded`/`Outside` nên khi chạy `ghep.py --track` đạt 0 lỗi chỗ nối và 19 Track liền mạch |

## 4. Ba ca khó nhất

1. **Frame 3–11, xe thùng chạy ngược chiều `Van` (`gid = 4`) và xe tải/xe đỗ bị che nặng (`gid = 3` ở F7 & F17–F20):**
   - *Ý kiến khác nhau:* STT 3 ban đầu gán xe thùng ngược chiều là `Car` (do nhìn góc nghiêng dễ nhầm với SUV/MPV), trong khi STT 1, 2, 4, 5 gán `Van`. Riêng xe đỗ thứ 3 bên trái (`gid = 3`) bị xe `Van` che khuất hoàn toàn ở F7 và F17–F20 nên dễ bị đứt Track thành 2–3 `gid` khác nhau.
   - *Cách nhóm chốt & lý do:* Thống nhất giữ nguyên lớp `Van` (kích thước `4,65 × 1,86 × 1,97 m`) xuyên suốt từ F0 đến F22 theo đa số và dáng thùng kín. Với `gid = 3`, giữ duy nhất 1 Track xuyên suốt `F0–F24` và đánh dấu `Occluded` (`occluded = true`) tại F7 và F17–F20 đúng quy tắc tracking khi bị che hẳn rồi hiện lại.
2. **Frame 7–11, nhóm người đi bộ phía sau camera (`x < 0`) và nhóm 5 người đi bộ dần rời mép phải ảnh (`gid = 6–10`):**
   - *Ý kiến khác nhau:* STT 3 ban đầu gán cả 4 `Pedestrian` phía sau xe ghi hình (20 khối trên F7–F11) do nhìn trên point cloud thấy cụm điểm rõ nhưng không đối chiếu ảnh camera; đồng thời tiếp tục gán các người đi bộ rìa phải sau khi họ đã ra khỏi mép ảnh, gây 14 lỗi lệch tại frame gối 7 và 11.
   - *Cách nhóm chốt & lý do:* Áp dụng đúng `QUYET_DINH.md` #1 và #7 — xóa toàn bộ vật có `x < 0` không thấy trong ảnh camera, chấm dứt từng Track đúng frame cuối còn thấy trong ảnh (`gid=10` F4, `gid=9` F7, `gid=8` F8, `gid=7` F10, `gid=6` F12) và đánh dấu `Outside` ở frame kế tiếp. Riêng `gid = 9` chỉ xuất hiện đúng 1 frame (F7) trong khúc STT 3 được giữ ở dạng `CUBOID SHAPE` kèm `gid = 9` để `ghep.py --track` nối liền với khúc STT 2.
3. **Frame 0–3 và Frame 16–24, chuẩn hóa kích thước lệch > 15% và che khuất tạm thời ở cặp `Pedestrian` xa (`gid = 17, 18`):**
   - *Ý kiến khác nhau:* Ban đầu các thành viên vẽ `Pedestrian` dao động từ `0,40 m` đến `1,31 m` (lệch > 15% tới 111% tại frame gối 3, 7, 11, 16) và `Car`/`Van` lệch 18–27%. Ngoài ra cặp người đi bộ xa `gid = 17` (khuất ở F19) và `gid = 18` (khuất ở F22) dễ bị tách ID nếu không nội suy `Occluded`.
   - *Cách nhóm chốt & lý do:* Chuẩn hóa kích thước bám sát khung tham khảo nhóm đã chốt ở CP2 và cố định kích thước theo từng Track (sai lệch `0%` giữa các frame và tại mọi frame gối), đồng thời đánh dấu `Occluded` cho `gid = 17` (F19) và `gid = 18` (F22) và `Outside` tại F24 cho `gid = 18`.

## 5. Tổng hợp đóng góp

- Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp báo cáo cá nhân:
  - `report/team/2A202603273_NguyenVanNhat.md` (STT 1)
  - `report/team/2A202603291_NguyenNgocDong.md` (STT 2)
  - `report/team/2A202603277_TranDucKy.md` (STT 3)
  - `report/team/2A202603324_NguyenQuocHung.md` (STT 4)
  - `report/team/2A202603263_DangThuThuy.md` (STT 5)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Bổ sung quy tắc lọc nhanh góc nhìn camera (`x > 0` / nằm trong vùng chiếu ảnh camera):** Nhấn mạnh ngay đầu guideline rằng phải kiểm ảnh camera trước khi vẽ trên point cloud để tránh tốn thời gian gán nhầm các vật nằm phía sau xe ghi hình.
2. **Đưa khung khoảng kích thước mẫu cụ thể cho từng lớp ngay sau bước hiệu chỉnh CP2:** Chốt sẵn khoảng chấp nhận (ví dụ `Pedestrian` `0,60–0,70 × 0,55–0,65 m`, `Van` `~4,6 × 1,9 × 1,9 m`) để tránh phát sinh hàng loạt lỗi `kích thước lệch quá 15%` khi ghép frame gối.
3. **Bắt buộc chạy `tools/ghep.py` sớm giữa Phase 1 (sau khi mỗi người xong 2–3 frame đầu):** Phát hiện sớm sai lệch lớp/kích thước ở frame gối thay vì đợi gán hết khúc mới sửa hàng loạt.
