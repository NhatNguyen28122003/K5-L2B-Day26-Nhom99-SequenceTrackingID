# CẨM NANG THỰC CHIẾN DAY 26 — GÁN CUBOID & TRACKING 3D THEO NHÓM

> **Tài liệu nội bộ dành cho tất cả thành viên nhóm** — làm theo đúng từng bước từ **Phút 0 đến Phút 240** để đạt **100/100 điểm** trên đủ **5 Checkpoints (CP1 → CP5)** và tránh mọi lỗi mất điểm oan.
>
> - **Repo nhóm (Public):** `https://github.com/NhatNguyen28122003/K5-L2B-Day26-Nhom99-SequenceTrackingID`
> - **URL clone HTTPS:** `https://github.com/NhatNguyen28122003/K5-L2B-Day26-Nhom99-SequenceTrackingID.git`
> - **Form nộp Phase 1 (trưởng nhóm nộp trước phút 130):** https://docs.google.com/forms/d/e/1FAIpQLSfvNA5SqNbL5TdMYUgxN8H1xjijw7CXsfwfcQts3Ve3J_xxMA/viewform
> - **Công cụ bắt buộc:** Docker Desktop + **CVAT 2.81.0** (`http://localhost:8080`), Git, Python `>= 3.9` (không cần cài thư viện ngoài).

---

## MỤC LỤC

1. [Tổng quan thang điểm & 6 nguyên tắc sống còn](#1-tổng-quan-thang-điểm--6-nguyên-tắc-sống-còn)
2. [Phân chia vai trò, khúc frame & quyền sửa file (0% conflict Git)](#2-phân-chia-vai-trò-khúc-frame--quyền-sửa-file-0-conflict-git)
3. [CP1 (Phút 0–20): Chuẩn bị CVAT, dựng khung repo & nhận việc](#3-cp1-phút-020-chuẩn-bị-cvat-dựng-khung-repo--nhận-việc)
4. [CP2 (Phút 20–40): Hiệu chỉnh đồng thuận trên Frame 0 & Frame 12](#4-cp2-phút-2040-hiệu-chỉnh-đồng-thuận-trên-frame-0--frame-12)
5. [CP3 (Phút 40–130): Phase 1 — Gán Cuboid, kiểm chéo, ghép, push `Phase 1` & nộp Form](#5-cp3-phút-40130-phase-1--gán-cuboid-kiểm-chéo-ghép-push-phase-1--nộp-form)
6. [CP4 (Phút 140–225): Phase 2 — Tracking, cấp `gid` & ghép chuỗi 25 frame](#6-cp4-phút-140225-phase-2--tracking-cấp-gid--ghép-chuỗi-25-frame)
7. [CP5 (Phút 225–240): Hoàn thiện báo cáo, tự kiểm `0 lỗi`, push cuối & nộp LMS](#7-cp5-phút-225240-hoàn-thiện-báo-cáo-tự-kiểm-0-lỗi-push-cuối--nộp-lms)
8. [Bảng phím tắt CVAT dùng nhiều nhất](#8-bảng-phím-tắt-cvat-dùng-nhiều-nhất)
9. [Mẫu điền chuẩn cho 6 tệp báo cáo & sổ nhóm](#9-mẫu-điền-chuẩn-cho-6-tệp-báo-cáo--sổ-nhóm)
10. [Xử lý sự cố thường gặp (Troubleshooting)](#10-xử-lý-sự-cố-thường-gặp-troubleshooting)

---

## 1. Tổng quan thang điểm & 6 nguyên tắc sống còn

### 1.1. Cơ cấu 100 điểm (70 điểm nhóm + 30 điểm cá nhân)

| Tiêu chí | Điểm | Áp dụng | File chấm điểm | Điều kiện đạt tối đa |
| --- | :-: | :-: | --- | --- |
| **C1 — Phase 1 ghép** | **30** | Nhóm | `nop_bai/p1/nhom.json` *(tại commit `Phase 1`)* | Đủ vật trong 40 m (≥ 10 điểm LiDAR), không khối ma, đúng lớp, khít thân, đáy chạm đất, lệch kích thước ≤ 15%, lệch hướng ≤ 15°. |
| **C2 — Phase 1 cá nhân** | **20** | Cá nhân | `nop_bai/p1/goc/<STT>.json` + `TEAM.md` | Chất lượng bản gốc tự gán của từng người **trước khi sửa kiểm chéo**. |
| **C3 — Phase 2 ghép** | **30** | Nhóm | `nop_bai/p2/nhom.json` | 1 vật = 1 Track = 1 `gid` xuyên suốt 25 frame, không vỡ Track/tráo ID qua chỗ nối, xử lý đúng `Occluded (Q)` & `Outside (O)`, kích thước ổn định. |
| **C4 — Phase 2 cá nhân** | **10** | Cá nhân | `nop_bai/p2/goc/<STT>.json` + `TEAM.md` | Chất lượng gộp Track & gán `gid` trên bản gốc của từng người. |
| **C5 — Quy trình & sổ** | **10** | Nhóm | `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md` | Đủ sổ quyết định từ frame 0 & 12, `SO_ID.csv` khớp `gid` thật, biên bản kiểm chéo có lỗi cụ thể + trạng thái sửa, có bảng số liệu bất đồng trước/sau. |

### 1.2. 6 nguyên tắc sống còn (vi phạm là trừ nặng hoặc 0 điểm)

1. **KHÔNG gian lận / dùng AI gán tự động:** Tuyệt đối không dùng nhãn KITTI gốc hay model dự đoán/auto-annotation; không xem hoặc chép repo nhóm khác (**vi phạm = 0 điểm**).
2. **GIỮ NGUYÊN BẢN GỐC `goc/`:** Khi xuất bài lần đầu ở Phase 1 và Phase 2, copy song song vào `<STT>.json` **và** `goc/<STT>.json`. Sau khi sửa kiểm chéo, **chỉ ghi đè `<STT>.json`, TUYỆT ĐỐI KHÔNG SỬA `goc/<STT>.json`**.
3. **ĐÓNG BĂNG `nop_bai/p1/` SAU PHÚT 130:** Commit đúng lời nhắn `Phase 1` và push trước phút 130 + Trưởng nhóm nộp Form Phase 1. **Sau mốc này không được sửa bất kỳ file nào trong `nop_bai/p1/`.**
4. **KHÔNG GIẢI NÉN `.zip` VÀO TRONG REPO:** Khi tải file Backup Task từ CVAT về, **luôn giải nén ra thư mục ngoài repo** (ví dụ `D:\cvat_tmp\` hoặc `~/cvat_tmp/`), rồi chỉ copy đúng file `annotations.json` vào `nop_bai/...`. Không commit `.zip` tạo thêm (chỉ giữ nguyên `cvat/d26_nhom_backup.zip` và `data/NOTICE.md`).
5. **LUÔN `git pull --rebase origin main` TRƯỚC KHI `git push`:** Mỗi người chỉ sửa file của mình theo bảng phân công mục 2 để không bao giờ bị conflict.
6. **MỌI THÀNH VIÊN PHẢI TỰ NỘP LINK REPO LÊN LMS:** Bài nhóm dùng chung 1 repo public, nhưng **từng người bắt buộc tự nộp link repo trên tài khoản LMS cá nhân** trước hạn (`23h59 GMT+7` cùng ngày nếu học ca sáng; `11h59 GMT+7` hôm sau nếu ca chiều/tối).

---

## 2. Phân chia vai trò, khúc frame & quyền sửa file (0% conflict Git)

Mỗi thành viên nhận **1 số `STT` cố định (`1..n`)**. `STT` này phải khớp chính xác giữa:
- Cột `STT` trong `TEAM.md`
- Tên file `nop_bai/p1/<STT>.json`, `nop_bai/p1/goc/<STT>.json`, `nop_bai/p2/<STT>.json`, `nop_bai/p2/goc/<STT>.json`
- Thứ tự truyền file vào lệnh `tools/ghep.py`

### 2.1. Bảng chia vai trò, file phụ trách & khúc frame (frame 0–24, gối nhau 1 frame)

| STT | Vai trò | File dùng chung **độc quyền sửa** | File cá nhân tự tạo & push | Khúc (Nhóm 4) | Khúc (Nhóm 5) | Khúc (Nhóm 6) |
| :-: | --- | --- | --- | :-: | :-: | :-: |
| **1** | **Trưởng nhóm** | `TEAM.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, nộp Form P1 | `1.json`, `goc/1.json`, `report/team/<MSSV1>_<Ten1>.md` | `0–4` | `0–3` | `0–3` |
| **2** | **Giữ guideline** | `QUYET_DINH.md` | `2.json`, `goc/2.json`, `report/team/<MSSV2>_<Ten2>.md` | `4–9` | `3–7` | `3–6` |
| **3** | **Giữ sổ ID** | `SO_ID.csv` | `3.json`, `goc/3.json`, `report/team/<MSSV3>_<Ten3>.md` | `9–15` | `7–11` | `6–9` |
| **4** | **QC** | `KIEM_CHEO.md` *(Nhóm 4 kiêm `group_report.md` & kiểm hướng/kích thước)* | `4.json`, `goc/4.json`, `report/team/<MSSV4>_<Ten4>.md` | `15–24` | `11–16` | `9–12` |
| **5** | **Kiểm hướng & kích thước** *(nhóm 5–6)* | Rà `khac_biet_p1.csv` & `khac_biet_p2.csv` *(Nhóm 5 kiêm `group_report.md`)* | `5.json`, `goc/5.json`, `report/team/<MSSV5>_<Ten5>.md` | — | `16–24` | `12–17` |
| **6** | **Viết báo cáo** *(nhóm 6)* | `report/team/group_report.md` | `6.json`, `goc/6.json`, `report/team/<MSSV6>_<Ten6>.md` | — | — | `17–24` |

### 2.2. Các frame gối nhau (cần 2 người kề nhau thống nhất tuyệt đối)
- **Nhóm 4:** Frame `4` (STT 1 & 2) · Frame `9` (STT 2 & 3) · Frame `15` (STT 3 & 4)
- **Nhóm 5:** Frame `3` (STT 1 & 2) · Frame `7` (STT 2 & 3) · Frame `11` (STT 3 & 4) · Frame `16` (STT 4 & 5)
- **Nhóm 6:** Frame `3` (STT 1 & 2) · Frame `6` (STT 2 & 3) · Frame `9` (STT 3 & 4) · Frame `12` (STT 4 & 5) · Frame `17` (STT 5 & 6)

### 2.3. Vòng kiểm chéo (áp dụng cho cả Phase 1 và Phase 2)
- **Nhóm 4:** `STT 1 kiểm STT 2` → `STT 2 kiểm STT 3` → `STT 3 kiểm STT 4` → `STT 4 kiểm STT 1`
- **Nhóm 5:** `1 → 2 → 3 → 4 → 5 → 1`
- **Nhóm 6:** `1 → 2 → 3 → 4 → 5 → 6 → 1`

> **Cơ chế hoạt động:** Người kiểm gửi danh sách lỗi (Frame, Vật, Vấn đề) lên nhóm chat → **STT 4 (QC)** ghi tập trung vào `KIEM_CHEO.md` → **Chủ khúc** tự sửa trong CVAT và push lại `<STT>.json` → **STT 4** đánh dấu `Đã sửa`.

---

## 3. CP1 (Phút 0–20): Chuẩn bị CVAT, dựng khung repo & nhận việc

### Mục tiêu CP1
- Cả nhóm clone chung 1 repo public, mời đủ collaborator.
- Có sẵn `TEAM.md` đã điền đủ + 3 sổ `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ở thư mục gốc.
- Máy từng thành viên mở được task `P1` trên **CVAT 2.81.0** với đủ 25 frame (`0–24`), point cloud, ảnh camera và 5 lớp.

---

### Bước 1.1 — Trưởng nhóm (STT 1) dựng khung repo & mời thành viên

1. **Trên GitHub Web:**
   - Vào **Settings → General**: xác nhận repo ở chế độ **Public** *(và kiểm tra tên repo đúng mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID` theo hướng dẫn Coach)*.
   - Vào **Settings → Collaborators → Add people**: thêm GitHub username của tất cả thành viên STT `2..n`. *(Thành viên bấm **Accept invitation** qua email hoặc trực tiếp trên GitHub.)*
2. **Chép 3 sổ mẫu ra thư mục gốc & cấu hình Git:**

   **Windows (PowerShell):**
   ```powershell
   # Chạy tại thư mục gốc của repo
   git config user.name "Ho Ten Truong Nhom"
   git config user.email "<ID>+<username>@users.noreply.github.com"

   Copy-Item mau/QUYET_DINH.md QUYET_DINH.md
   Copy-Item mau/SO_ID.csv SO_ID.csv
   Copy-Item mau/KIEM_CHEO.md KIEM_CHEO.md
   ```

   **macOS / Linux (Bash):**
   ```bash
   git config user.name "Ho Ten Truong Nhom"
   git config user.email "<ID>+<username>@users.noreply.github.com"

   cp mau/QUYET_DINH.md QUYET_DINH.md
   cp mau/SO_ID.csv SO_ID.csv
   cp mau/KIEM_CHEO.md KIEM_CHEO.md
   ```

3. **Mở `TEAM.md` và điền đầy đủ thông tin cả nhóm** (xem [Mẫu chuẩn mục 9.1](#91-mẫu-teammd-sạch-placeholder-100)).
   > **Cảnh báo:** Xóa sạch **MỌI** chuỗi mẫu `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `...` trong toàn bộ `TEAM.md` (kể cả phần ví dụ bên dưới) để không bị `kiem_tra.py` báo lỗi.
4. **Commit và push khung ban đầu:**
   ```powershell
   git status --short
   git add TEAM.md QUYET_DINH.md SO_ID.csv KIEM_CHEO.md
   git commit -m "chore: init team info and log files (CP1)"
   git push origin main
   ```

---

### Bước 1.2 — Các thành viên STT 2..n clone repo & cấu hình Git

Chạy ngay sau khi Trưởng nhóm báo đã push xong Bước 1.1:

```powershell
git clone https://github.com/NhatNguyen28122003/K5-L2B-Day26-Nhom99-SequenceTrackingID.git
cd K5-L2B-Day26-Nhom99-SequenceTrackingID

# Dùng email noreply của GitHub để tránh lộ email cá nhân trên repo public
git config user.name "Ho Ten Cua Ban"
git config user.email "<ID>+<username>@users.noreply.github.com"
```

---

### Bước 1.3 — TẤT CẢ thành viên (STT 1..n) bật CVAT 2.81.0 & tạo Task `P1`

1. Mở **Docker Desktop** (máy RAM 8 GB nên giới hạn Docker ~5 GB và tắt app không dùng; Mac chip M1/M2/M3/M4 bật *Use Rosetta for x86/amd64 emulation*).
2. Mở terminal, `cd` vào thư mục cài `cvat` trên máy và khởi động đúng bản `v2.81.0`:
   ```powershell
   cd <duong-dan-thu-muc-cvat>
   git checkout v2.81.0
   docker compose up -d
   ```
3. Mở Chrome/Edge truy cập `http://localhost:8080` → đăng nhập → bấm tên tài khoản góc trên bên phải → **About** → xác nhận đúng **2.81.0**.
4. Tạo Task **`P1`**:
   - Bấm **Tasks → `+` → Create from backup**.
   - Chọn tệp `cvat/d26_nhom_backup.zip` trong thư mục repo vừa clone.
   - Chờ nạp xong, CVAT tạo task mặc định tên `d26v2-nhom-25` → **bấm vào tên task và đổi ngay thành `P1`**.

### Nghiệm thu CP1 (Xong trước phút 20)
- [ ] Repo Public đã mời đủ thành viên, có `TEAM.md` sạch placeholder + `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ở thư mục gốc.
- [ ] Mọi thành viên mở được Job trong task `P1` thấy đủ: point cloud, ảnh camera, 5 nhãn (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame chạy `0–24`, chưa có khối nào.

---

## 4. CP2 (Phút 20–40): Hiệu chỉnh đồng thuận trên Frame 0 & Frame 12

### 4.1. Chuẩn gán nhãn bắt buộc (TẤT CẢ thành viên đọc kỹ trước khi vẽ)

| Lớp | Gồm | KHÔNG gồm | Kích thước tham khảo (D × R × C, mét) |
| --- | --- | --- | --- |
| `Car` | Sedan, hatchback, SUV, MPV chở người | — | `4,0 × 1,8 × 1,5` |
| `Van` | Xe thùng kín chở hàng, minibus cỡ nhỏ | — | `4,8 × 1,9 × 2,0` |
| `Truck` | Xe tải, đầu kéo | Rơ-moóc rời đỗ không đầu kéo | `≥ 6,0 × 2,3 × 2,8` |
| `Pedestrian` | Người đứng, đi, chạy; người **dắt** xe đạp | Người ngồi trong xe, hình trên biển quảng cáo | `0,6 × 0,6 × 1,75` |
| `Cyclist` | Người **đang ngồi** trên xe đạp (gộp 1 khối cả người + xe) | Xe đạp dựng không có người | `1,8 × 0,7 × 1,7` |

**5 quy tắc vẽ cuboid ăn trọn điểm C1 & C2:**
1. **Phạm vi gán:** Vật phải **nhìn thấy trong ảnh camera**, cách xe ghi hình **≤ 40 m**, và có **≥ 10 điểm LiDAR**. Không gán bóng phản chiếu.
2. **Độ khít:** Ôm sát thân vật, **không tính gương chiếu hậu & ăng-ten**; người đi bộ **tính cả balô/túi đang mang**.
3. **Cao độ:** Đáy khối **chạm sát mặt đường**, không lơ lửng trên không, không chìm xuống đất.
4. **Hướng mũi khối:** Mũi tên chỉ về **đầu xe / phía mặt người**. Nếu đứng yên hoặc khó thấy, đối chiếu hướng di chuyển ở frame trước/sau và ảnh camera.
5. **Vật chỉ thấy 1 phần:** Vẽ theo **kích thước thật của cả vật** (ước lượng từ frame thấy rõ nhất), **KHÔNG** co nhỏ khối lại chỉ ôm phần điểm nhìn thấy. Luôn kiểm tra đủ **3 hình chiếu (Top, Side, Front)** trước khi sang vật khác.

**Thuộc tính điền ở Phase 1:**
- `occlusion`: `0` (thấy gần đủ) · `1` (bị che dưới 1/2) · `2` (bị che quá 1/2, khi vẫn còn ≥ 10 điểm)
- `truncated`: `có` (bị cắt ở mép ảnh camera) · `không`
- `uncertain`: `có` (không chắc lớp/kích thước) · `không`
- `gid`: **ĐỂ TRỐNG HOÀN TOÀN Ở PHASE 1!**

---

### 4.2. Thực hiện hiệu chỉnh (Phút 20–40)

1. **Phút 20–30 (TẤT CẢ thành viên):** Trong task `P1`, chọn công cụ Cuboid → chế độ **Shape** (chưa dùng Track), mỗi người gán độc lập **Frame 0** và **Frame 12**. Bấm `Ctrl+S` (Mac: `Cmd+S`) để lưu.
2. **Phút 30–40 (Cả nhóm họp so chiếu + STT 2 ghi sổ):**
   - Đặt màn hình cạnh nhau (hoặc share screen) so từng vật ở Frame 0 và Frame 12: đếm tổng số vật, đối chiếu từng lớp, kích thước, hướng mũi và vật ở rìa 40 m / sát ngưỡng 10 điểm.
   - Mọi ca khác biệt đều thảo luận và biểu quyết chốt theo Guideline.
   - **STT 2 (Giữ guideline)** ghi toàn bộ ca đã chốt vào `QUYET_DINH.md` (xem [Mẫu mục 9.2](#92-mẫu-quyet_dinhmd)) rồi commit & push:
     ```powershell
     git pull --rebase origin main
     git add QUYET_DINH.md
     git commit -m "docs: record calibration decisions for frame 0 and 12 (CP2)"
     git push origin main
     ```
   - Thành viên **không** phụ trách frame 0 hoặc frame 12 có thể xóa cuboid ở 2 frame này đi cho gọn (nếu để nguyên, `tools/ghep.py` vẫn tự lọc theo khúc).

### Nghiệm thu CP2 (Xong trước phút 40)
- [ ] Cả nhóm thống nhất hoàn toàn số lượng vật, lớp và hướng trên Frame 0 và Frame 12.
- [ ] `QUYET_DINH.md` đã được STT 2 ghi đầy đủ và push lên `main`.

---

## 5. CP3 (Phút 40–130): Phase 1 — Gán Cuboid, kiểm chéo, ghép, push `Phase 1` & nộp Form

### Bước 3.1 — Gán độc lập & lưu bản gốc `goc/` (Phút 40–105, TẤT CẢ thành viên)

1. Mỗi người gán toàn bộ các frame trong **khúc của mình (kể cả 2 frame gối ở hai đầu)** trong task `P1`:
   - Chế độ **Shape** (không dùng Track).
   - Điền `occlusion`, `truncated`, `uncertain`. **Để trống `gid`.**
   - Bấm `Ctrl+S` (Mac: `Cmd+S`) sau mỗi frame.
2. **Xuất `annotations.json` an toàn (không làm bẩn repo):**
   - Bấm `Ctrl+S` lần cuối trong Job.
   - Quay lại trang **Tasks** → bấm menu `⋮` ở dòng task `P1` → chọn **Backup Task**.
   - Vào trang **Requests** → tải tệp `.zip` về.
   - **Giải nén `.zip` vào thư mục NGOÀI repo** (ví dụ `D:\cvat_p1\` trên Windows hoặc `~/cvat_p1/` trên macOS/Linux) → lấy tệp `annotations.json`.
3. **Chép vào 2 nơi (`<STT>.json` và `goc/<STT>.json`) và push lên GitHub:**

   *(Thay `<STT>` bằng số của bạn: `1`, `2`, `3`, `4`, `5` hoặc `6`; đổi đường dẫn tệp nguồn theo máy bạn.)*

   **Windows (PowerShell):**
   ```powershell
   git pull --rebase origin main
   Copy-Item "D:\cvat_p1\annotations.json" "nop_bai/p1/<STT>.json"
   Copy-Item "D:\cvat_p1\annotations.json" "nop_bai/p1/goc/<STT>.json"

   git add nop_bai/p1/<STT>.json nop_bai/p1/goc/<STT>.json
   git commit -m "feat(p1): add member <STT> cuboids and original snapshot"
   git push origin main
   ```

   **macOS / Linux (Bash):**
   ```bash
   git pull --rebase origin main
   cp ~/cvat_p1/annotations.json nop_bai/p1/<STT>.json
   cp ~/cvat_p1/annotations.json nop_bai/p1/goc/<STT>.json

   git add nop_bai/p1/<STT>.json nop_bai/p1/goc/<STT>.json
   git commit -m "feat(p1): add member <STT> cuboids and original snapshot"
   git push origin main
   ```

> **KHÓA CỨNG `goc/`:** Từ lúc này trở đi, **TUYỆT ĐỐI KHÔNG BAO GIỜ SỬA** tệp `nop_bai/p1/goc/<STT>.json` nữa!

---

### Bước 3.2 — Ghép lần 1, kiểm chéo & sửa lỗi (Phút 105–120)

#### 1. Trưởng nhóm (STT 1) kéo toàn bộ bài về và chạy ghép Phase 1 lần 1:

**Windows (PowerShell)** — *chọn đúng 1 lệnh theo sĩ số nhóm:*
```powershell
git pull --rebase origin main

# --- NHÓM 4 NGƯỜI ---
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv

# --- NHÓM 5 NGƯỜI ---
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv

# --- NHÓM 6 NGƯỜI ---
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json nop_bai/p1/6.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
```

**macOS / Linux (Bash):** đổi `python` thành `python3` (giữ nguyên phần còn lại).

- **Xem nhanh báo cáo sai lệch:**
  - Windows PowerShell: `Import-Csv khac_biet_p1.csv | Format-Table -AutoSize`
  - macOS / Linux: `cat khac_biet_p1.csv`
- **NHỚ GHI LẠI CON SỐ BAN ĐẦU:** Ghi lại tổng số dòng lỗi lần ghép đầu tiên trong `khac_biet_p1.csv` và loại lỗi gặp nhiều nhất để điền vào `report/team/group_report.md`!

#### 2. Kiểm chéo vòng tròn (`1 → 2 → ... → n → 1`):
- Mỗi người mở `nhom_p1.zip` (hoặc tự chạy lệnh `ghep.py` ở trên để xem khúc của người kế tiếp trên CVAT) và kiểm tra: thiếu vật, thừa khối ma, sai lớp, đáy lơ lửng/chìm, kích thước/hướng bất thường.
- Gửi các lỗi tìm thấy cho **STT 4 (QC)** để ghi đầy đủ vào `KIEM_CHEO.md` (xem [Mẫu mục 9.3](#93-mẫu-kiem_cheomd)).
- Nếu nảy sinh ca tranh cãi mới → **STT 2** chốt và ghi thêm vào `QUYET_DINH.md`.

#### 3. Chủ khúc sửa lỗi & push lại (KHÔNG đụng vào `goc/`):
- Sửa trên task `P1` trong CVAT (xử lý sạch mọi dòng trong `khac_biet_p1.csv` tại frame gối + lỗi từ `KIEM_CHEO.md`).
- Lưu `Ctrl+S` → **Backup Task** → giải nén ra thư mục mới ngoài repo (ví dụ `D:\cvat_p1_fix\`).
- **CHỈ ghi đè `nop_bai/p1/<STT>.json`**, rồi commit & push:

  ```powershell
  # Windows PowerShell (macOS/Linux thay Copy-Item bằng cp)
  git pull --rebase origin main
  Copy-Item "D:\cvat_p1_fix\annotations.json" "nop_bai/p1/<STT>.json"

  git add nop_bai/p1/<STT>.json
  git commit -m "fix(p1): update member <STT> cuboids after cross-check"
  git push origin main
  ```
- **STT 4 (QC)** cập nhật cột `Đã sửa` trong `KIEM_CHEO.md` và push:
  ```powershell
  git pull --rebase origin main
  git add KIEM_CHEO.md
  git commit -m "docs(p1): update cross-check log in KIEM_CHEO.md"
  git push origin main
  ```
- **STT 2** push `QUYET_DINH.md` nếu có bổ sung ca mới.

---

### Bước 3.3 — Ghép chốt, tự kiểm, push `Phase 1` & nộp Form (Phút 120–130, Trưởng nhóm STT 1)

1. Kéo bản sửa mới nhất của cả nhóm và chạy lại lệnh `tools/ghep.py` (như Bước 3.2):
   - Xác nhận `khac_biet_p1.csv` đã về **0 dòng lỗi** (ghi lại số dòng sau xử lý cho báo cáo).
2. **Đổi tên `nhom_p1.json` → `nop_bai/p1/nhom.json`** *(TUYỆT ĐỐI không để tên `nhom_p1.json` trong `nop_bai/p1/`)*:
   ```powershell
   # Windows PowerShell (macOS/Linux dùng: cp nhom_p1.json nop_bai/p1/nhom.json)
   Copy-Item nhom_p1.json nop_bai/p1/nhom.json
   ```
3. **Chạy tự kiểm Phase 1** *(thay `4` thành `5` hoặc `6` đúng sĩ số nhóm)*:
   ```powershell
   # Windows:
   python tools/kiem_tra.py --phase 1 --so-nguoi 4
   # macOS/Linux:
   python3 tools/kiem_tra.py --phase 1 --so-nguoi 4
   ```
   Phải đạt: **`ĐẠT Phase 1: 0 lỗi`**!
4. **Kiểm tra sạch file rác và push đúng commit message `Phase 1` TRƯỚC PHÚT 130:**
   ```powershell
   git status --short
   git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1/
   git commit -m "Phase 1"
   git push origin main

   # In đúng 7 ký tự đầu của mã commit Phase 1 để điền Form:
   git rev-parse --short=7 HEAD
   ```
5. **Trưởng nhóm điền ngay [Form nộp Phase 1](https://docs.google.com/forms/d/e/1FAIpQLSfvNA5SqNbL5TdMYUgxN8H1xjijw7CXsfwfcQts3Ve3J_xxMA/viewform):**
   - Nhập Họ tên + MSHV trưởng nhóm, MSHV các thành viên, link repo nhóm, 7 ký tự mã commit `Phase 1` vừa in ra, và tải lên tệp `nop_bai/p1/nhom.json`.
   - **Mỗi nhóm nộp 1 lần.**

### Nghiệm thu CP3 (Xong trước phút 130)
- [ ] `tools/kiem_tra.py --phase 1 --so-nguoi <4|5|6>` báo `0 lỗi`.
- [ ] Đã push commit có lời nhắn **`Phase 1`** chứa đủ `1.json..n.json`, `goc/1.json..n.json`, `nhom.json`, `TEAM.md`, `QUYET_DINH.md`.
- [ ] Trưởng nhóm đã nộp thành công Form Phase 1.
- [ ] Từ lúc này **KHÔNG chạm vào `nop_bai/p1/` nữa**.

*(Phút 130–140: Nghỉ giải lao 10 phút)*

---

## 6. CP4 (Phút 140–225): Phase 2 — Tracking, cấp `gid` & ghép chuỗi 25 frame

### Bước 4.1 — Tạo Task `P2` trên máy từng thành viên (Phút 140–145, TẤT CẢ thành viên)

Vì tệp `nhom_p1.zip` không nằm trong Git, **mỗi thành viên tự chạy lệnh tạo lại `nhom_p1.zip` trên máy mình**:

```powershell
git pull --rebase origin main

# Chạy đúng số thành viên của nhóm (ví dụ nhóm 4; nhóm 5/6 thêm nop_bai/p1/5.json và 6.json):
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
```
*(macOS/Linux: thay `python` bằng `python3`.)*

Sau đó trên CVAT (`http://localhost:8080`):
1. **Tasks → `+` → Create from backup** → chọn `nhom_p1.zip`.
2. Task mới tạo mang tên `d26v2-nhom-25` → **đổi tên ngay thành `P2`**.

---

### Bước 4.2 — Gộp Track & gán `gid` thống nhất (Phút 145–200)

#### Cách phối hợp song song để tiết kiệm thời gian:
- **Giai đoạn A (Phút 145–170 — Làm SONG SONG):** Tất cả thành viên đồng thời vào task `P2`, chỉ làm trong **khúc của mình** (kể cả 2 frame gối), thực hiện **Merge (`M`)** mọi vật xuất hiện ≥ 2 frame thành `CUBOID TRACK`.
- **Giai đoạn B (Phút 170–195 — Cấp `gid` NỐI TIẾP từ STT 1 → STT n):**
  1. **STT 1** cấp `gid` (`1, 2, 3...`) cho các vật trong khúc 1, đọc danh sách `(vật → gid)` tại **frame gối đầu tiên** cho STT 2, đồng thời nhắn cho **STT 3 (Giữ sổ ID)** ghi `SO_ID.csv`.
  2. **STT 2** nhận nguyên `gid` của các vật có mặt tại frame gối từ STT 1; các vật mới xuất hiện trong khúc 2 mới cấp số tiếp theo liên tục; xong bàn giao `gid` tại frame gối tiếp theo cho STT 3.
  3. Lặp lại tuần tự cho đến STT cuối cùng.

#### Quy tắc thao tác trên CVAT trong Task `P2` (đọc kỹ để tránh lỗi):
1. **Gộp cuboid thành Track (vật xuất hiện ≥ 2 frame trong khúc):**
   - Đứng ở frame đầu tiên vật xuất hiện → bấm **`M`** (biểu tượng 2 ô chữ nhật so le ở thanh trái sáng lên).
   - Bấm vào khối của vật ở frame này → bấm **`F`** sang frame sau → bấm vào khối của đúng vật đó... làm liên tục qua **mọi frame vật xuất hiện** (không bỏ cách frame).
   - Bấm **`M`** lần nữa để chốt → bảng **Objects** bên phải đổi từ `CUBOID SHAPE` sang `CUBOID TRACK`.
   - **KHÔNG DÙNG PHÍM `G` (Group)** vì Group không tạo Track. Gộp nhầm thì `Ctrl+Z` hoặc dùng **`Alt+M` (Split)** để tách.
2. **Vật chỉ xuất hiện đúng 1 frame trong khúc (rất hay gặp ở frame gối):**
   - CVAT không cho Merge 1 khối thành Track → **giữ nguyên `CUBOID SHAPE`**, vẫn mở **`DETAILS`** ở cuối thẻ và điền đúng **`gid`** chung của nhóm. Công cụ `tools/ghep.py --track` sẽ tự nối khối 1-frame này với Track của người kề bên!
3. **Vật bị che khuất hoàn toàn (0 điểm) ở frame giữa rồi hiện lại:**
   - Gộp các khối trước khi khuất và sau khi hiện lại vào **cùng 1 Track (cùng 1 `gid`)**.
   - Tại frame giữa bị che hoàn toàn (CVAT tự nội suy khối), bấm nút **Occluded (`Q` hoặc `/`)** — không xóa khối và không nhầm với thuộc tính `occlusion = 0/1/2`.
4. **Vật rời khỏi vùng gán giữa chừng khúc của bạn (CỰC KỲ QUAN TRỌNG):**
   - Di chuyển tới **frame đầu tiên ngay sau frame cuối cùng vật còn xuất hiện**, bấm nút **Outside (`O`)** trên thẻ Track đó!
   - *Lý do:* Nếu quên bấm `Outside (O)`, CVAT & `tools/ghep.py` sẽ kéo dài khối ma của vật đó tới hết khúc của bạn và gây ra hàng loạt lỗi `chỉ người k gán` ở frame gối!
5. **Quy cách `gid` & ổn định Track:**
   - `gid` phải là số nguyên dương: `1`, `2`, `3`, `4`... (**KHÔNG** viết `01`, **KHÔNG** khoảng trắng, **KHÔNG** chữ).
   - Mở **`DETAILS`** ở cuối thẻ (cả `CUBOID TRACK` lẫn `CUBOID SHAPE` 1-frame) để nhập `gid`.
   - Không đổi lớp giữa chừng; giữ kích thước cuboid ổn định dọc Track (người đi bộ cho phép lệch dài/rộng tối đa `0,2 m`).
   - *Lưu ý:* Số hiển thị ở góc trên thẻ Track là ID tự đánh của CVAT (mỗi máy mỗi khác) — **`gid` trong `DETAILS` mới là ID chung của nhóm**.
6. **Tự kiểm màu trước khi xuất:**
   - Chuyển chế độ hiển thị **Color by → Instance**.
   - Dùng `F`/`D` tua toàn bộ khúc của bạn: mỗi vật phải giữ **nguyên 1 màu**, không đổi màu đột ngột, không có khối ma lơ lửng.

#### Xuất bài Phase 2 & lưu bản gốc `goc/` (Phút 195–200):
- **TẤT CẢ thành viên (STT 1..n):** `Ctrl+S` → **Tasks → menu `P2` → Backup Task** → tải về và **giải nén ra thư mục NGOÀI repo** (ví dụ `D:\cvat_p2\` hoặc `~/cvat_p2/`). Chép vào **2 nơi** và push:

  ```powershell
  # Windows PowerShell (macOS/Linux thay Copy-Item bằng cp)
  git pull --rebase origin main
  Copy-Item "D:\cvat_p2\annotations.json" "nop_bai/p2/<STT>.json"
  Copy-Item "D:\cvat_p2\annotations.json" "nop_bai/p2/goc/<STT>.json"

  git add nop_bai/p2/<STT>.json nop_bai/p2/goc/<STT>.json
  git commit -m "feat(p2): add member <STT> tracking and original snapshot"
  git push origin main
  ```
  > **KHÓA CỨNG `goc/`:** Không bao giờ sửa `nop_bai/p2/goc/<STT>.json` sau bước này!

- **STT 3 (Giữ sổ ID)** hoàn thiện `SO_ID.csv` (xem [Mẫu mục 9.4](#94-mẫu-so_idcsv)) và push:
  ```powershell
  git pull --rebase origin main
  git add SO_ID.csv
  git commit -m "docs(p2): populate SO_ID.csv"
  git push origin main
  ```

---

### Bước 4.3 — Ghép Phase 2 (`--track`), sửa sạch lỗi chỗ nối & chốt `nop_bai/p2/nhom.json` (Phút 200–225)

1. **Trưởng nhóm (STT 1)** kéo hết bài về và chạy lệnh ghép **có cờ `--track`**:

   **Windows (PowerShell)** — *chọn đúng 1 lệnh theo sĩ số nhóm:*
   ```powershell
   git pull --rebase origin main

   # --- NHÓM 4 NGƯỜI ---
   python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track

   # --- NHÓM 5 NGƯỜI ---
   python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track

   # --- NHÓM 6 NGƯỜI ---
   python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json nop_bai/p2/6.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
   ```
   *(macOS/Linux: đổi `python` thành `python3`.)*

   - **NHỚ GHI LẠI SỐ DÒNG LỖI BAN ĐẦU** của `khac_biet_p2.csv` để điền vào `report/team/group_report.md`!
   - Xem lỗi: `Import-Csv khac_biet_p2.csv | Format-Table -AutoSize` (Mac/Linux: `cat khac_biet_p2.csv`).

2. **Xử lý sạch toàn bộ dòng lỗi trong `khac_biet_p2.csv`:**
   - `thiếu gid` → Mở `DETAILS` của Track (hoặc Shape 1-frame) đó nhập `gid`.
   - `khác gid` → Hai người ở frame gối đối chiếu `SO_ID.csv`, sửa về đúng 1 `gid` duy nhất.
   - `một gid cho hai khối` → Có 2 vật khác nhau trong cùng 1 frame đang trùng `gid` → cấp lại `gid` mới cho vật thứ 2 và cập nhật `SO_ID.csv`.
   - `một gid có nhiều lớp` → Cùng 1 `gid` bị gán 2 lớp khác nhau giữa các thành viên → thống nhất đúng 1 lớp.
   - `chỉ người k gán` / lệch kích thước / hướng → Kiểm tra có quên bấm `Outside (O)` không và chỉnh khớp tại frame gối.

3. **Thành viên sửa lỗi xuất lại CHỈ ghi đè `nop_bai/p2/<STT>.json`** (không sửa `goc/`):
   ```powershell
   git pull --rebase origin main
   Copy-Item "D:\cvat_p2_fix\annotations.json" "nop_bai/p2/<STT>.json"
   git add nop_bai/p2/<STT>.json
   git commit -m "fix(p2): fix member <STT> tracking gid issues"
   git push origin main
   ```
   - **STT 4 (QC)** ghi các lỗi Phase 2 và trạng thái `Đã sửa` vào `KIEM_CHEO.md` rồi push.
   - **STT 3 (Giữ sổ ID)** cập nhật `SO_ID.csv` nếu có chỉnh `gid` / `frame_dau` / `frame_cuoi` rồi push.

4. **Kiểm tra trực quan 25 frame & chốt `nop_bai/p2/nhom.json` (Trưởng nhóm STT 1):**
   - Chạy lại `tools/ghep.py ... --track` cho đến khi `khac_biet_p2.csv` báo **0 dòng lỗi** (ghi lại số dòng sau xử lý cho báo cáo).
   - Mở `nhom_p2.zip` trong CVAT (**Create from backup**), bật **Color by → Instance**, tua chậm từ frame `0` đến `24` (soi kỹ từng frame gối): bảo đảm mọi vật giữ nguyên 1 màu xuyên suốt, không đổi màu/tráo màu qua chỗ nối.
   - Chép `nhom_p2.json` thành `nop_bai/p2/nhom.json` và push:
     ```powershell
     Copy-Item nhom_p2.json nop_bai/p2/nhom.json
     git add nop_bai/p2/nhom.json
     git commit -m "feat(p2): finalize merged group tracking nhom.json (CP4)"
     git push origin main
     ```

### Nghiệm thu CP4 (Xong trước phút 225)
- [ ] `khac_biet_p2.csv` còn `0` lỗi (`thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp` đều bằng 0).
- [ ] Đã tua `nhom_p2.zip` với **Color by → Instance** cả 25 frame không đổi màu ở chỗ nối.
- [ ] Đủ `nop_bai/p2/1.json..n.json`, `nop_bai/p2/goc/1.json..n.json`, `nop_bai/p2/nhom.json` và `SO_ID.csv` khớp 100%.

---

## 7. CP5 (Phút 225–240): Hoàn thiện báo cáo, tự kiểm `0 lỗi`, push cuối & nộp LMS

### Bước 5.1 — Báo cáo cá nhân (TẤT CẢ thành viên STT 1..n)

1. Tạo tệp báo cáo riêng đúng mẫu **`report/team/<MSSV>_<HoTen>.md`** (**không dấu, không khoảng trắng**, ví dụ `report/team/20241234_NguyenVanAn.md`):
   ```powershell
   # Windows PowerShell (macOS/Linux dùng cp)
   git pull --rebase origin main
   Copy-Item report/team/MSSV_HoTen.md report/team/<MSSV>_<HoTen>.md
   ```
2. Điền đầy đủ 5 mục trong tệp vừa tạo (xem [Mẫu mục 9.6](#96-mẫu-reportteammssv_hotenmd)):
   - **BẮT BUỘC sửa dòng tiêu đề đầu:** đổi `HoVaTen-MSSV` thành tên và MSSV thật.
   - **BẮT BUỘC xóa sạch mọi dấu `...`** trong file (nếu sót dù chỉ 1 dấu `...`, `kiem_tra.py` sẽ báo `[FAIL]`).
3. Commit và push:
   ```powershell
   git add report/team/<MSSV>_<HoTen>.md
   git commit -m "docs: add individual report <MSSV>_<HoTen>"
   git push origin main
   ```

---

### Bước 5.2 — Báo cáo nhóm (Người phụ trách: STT 4 với nhóm 4 · STT 5 với nhóm 5 · STT 6 với nhóm 6)

1. Điền đầy đủ 6 mục trong `report/team/group_report.md` (xem [Mẫu mục 9.5](#95-mẫu-reportteamgroup_reportmd)), đặc biệt có:
   - Tóm tắt buổi hiệu chỉnh Frame 0 & Frame 12.
   - **Bảng số liệu bất đồng trước/sau** của `khac_biet_p1.csv` và `khac_biet_p2.csv`.
   - **3 ca khó nhất** (frame, vật/`gid`, ý kiến khác nhau, cách chốt & lý do).
   - **Xóa sạch mọi dấu `...`**.
2. Commit và push:
   ```powershell
   git pull --rebase origin main
   git add report/team/group_report.md
   git commit -m "docs: complete group report (CP5)"
   git push origin main
   ```

---

### Bước 5.3 — Rà soát tổng thể, chạy `kiem_tra.py` & push cuối (Trưởng nhóm STT 1)

```powershell
# 1. Kéo toàn bộ bài mới nhất của cả nhóm
git pull --rebase origin main

# 2. Chạy tự kiểm Phase 2 (BẮT BUỘC đổi 4 thành 5 hoặc 6 nếu nhóm 5/6 người!)
# Windows:
python tools/kiem_tra.py --phase 2 --so-nguoi 4
# macOS / Linux:
python3 tools/kiem_tra.py --phase 2 --so-nguoi 4
```

- Kết quả bắt buộc: **`ĐẠT Phase 2: 0 lỗi, 0 cảnh báo.`**
- Kiểm tra vệ sinh Git (không có `.zip` tạo thêm, không có `data/pointcloud/`, không sửa `nop_bai/p1/` sau commit `Phase 1`):
  ```powershell
  git status --short
  git log --oneline -n 15
  ```
- Nếu Trưởng nhóm có cập nhật cuối cùng cho `TEAM.md` (phần đóng góp cá nhân cuối file), commit & push:
  ```powershell
  git add TEAM.md
  git commit -m "chore: finalize TEAM.md and complete Day 26 submission (CP5)"
  git push origin main
  ```

---

### Bước 5.4 — Xác minh Public & Nộp LMS (TẤT CẢ thành viên STT 1..n)

1. **Mở cửa sổ ẩn danh (Incognito)** trên trình duyệt, truy cập:
   `https://github.com/NhatNguyen28122003/K5-L2B-Day26-Nhom99-SequenceTrackingID`
   - Kiểm tra xem được không cần đăng nhập GitHub.
   - Kiểm tra có đủ các tệp theo cây thư mục chuẩn:
     ```text
     TEAM.md
     QUYET_DINH.md
     SO_ID.csv
     KIEM_CHEO.md
     nop_bai/
       p1/  1.json..n.json, nhom.json, goc/1.json..n.json
       p2/  1.json..n.json, nhom.json, goc/1.json..n.json
     report/team/
       group_report.md
       <MSSV>_<HoTen>.md (đủ n tệp cho n thành viên)
     ```
2. **TỪNG THÀNH VIÊN (STT 1..n)** tự đăng nhập **LMS bằng tài khoản cá nhân** và dán link repo public của nhóm nộp trước deadline!

---

## 8. Bảng phím tắt CVAT dùng nhiều nhất

| Phím tắt | Tác dụng | Lưu ý quan trọng |
| :-: | --- | --- |
| `F` / `D` | Sang frame sau / lùi frame trước | Dùng liên tục khi gán và khi Merge Track |
| `Ctrl+S` *(Mac: `Cmd+S`)* | Lưu bài trên CVAT | Lưu sau mỗi 1–2 frame và **bắt buộc lưu trước khi Backup Task** |
| `Ctrl+Z` *(Mac: `Cmd+Z`)* | Hoàn tác (kể cả vừa gộp nhầm) | |
| `M` | **Merge** — gộp cuboid ở nhiều frame thành 1 Track | Bấm `M` → chọn khối qua từng frame → bấm `M` lần nữa để chốt |
| `Alt+M` | **Split** — tách Track tại frame đang xem | Dùng khi lỡ gộp nhầm 2 vật thành 1 Track |
| `O` | **Outside** — kết thúc Track khi vật rời khỏi vùng gán | **Bắt buộc bấm** tại frame đầu tiên vật không còn xuất hiện! |
| `Q` hoặc `/` | **Occluded** — vật bị che hẳn (0 điểm) ở frame nội suy | Chỉ dùng cho frame giữa bị che hẳn của 1 Track (khác với `occlusion 0/1/2`) |
| `E` / `R` | Nhảy tới Keyframe trước / sau của Track | Tiện để rà nhanh Track |
| `L` / `H` / `P` | Khóa (`Lock`) / Ẩn tạm (`Hidden`) / Ghim (`Pinned`) | Giúp đỡ sửa nhầm khối đã vẽ chuẩn |
| ~~`G`~~ | ~~Group~~ | **KHÔNG DÙNG TRONG BÀI NÀY** |

---

## 9. Mẫu điền chuẩn cho 6 tệp báo cáo & sổ nhóm

### 9.1. Mẫu `TEAM.md` (sạch placeholder 100%)

> Chú ý: **Không để sót** bất kỳ ký tự `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `...` nào!

```markdown
# Team

## Thông tin nhóm

- Tên nhóm: Nhom99
- Lớp / Level: K5-L2B
- Repo nhóm: `K5-L2B-Day26-Nhom99-SequenceTrackingID`

## Thành viên

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
| 1 | Nguyen Van A | 20240001 | a@example.com | 0–4 | Trưởng nhóm |
| 2 | Tran Thi B | 20240002 | b@example.com | 4–9 | Giữ guideline |
| 3 | Le Van C | 20240003 | c@example.com | 9–15 | Giữ sổ ID |
| 4 | Pham Thi D | 20240004 | d@example.com | 15–24 | QC, viết báo cáo & kiểm hướng/kích thước |

## Cá nhân

### Nguyen Van A - 20240001

- **STT & khúc phụ trách:** STT 1, frame 0–4
- **Vai trò & phần việc cụ thể:** Trưởng nhóm, quản lý repo, ghép file Phase 1 & Phase 2, nộp Form Phase 1, kiểm chéo khúc STT 2.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `report/team/20240001_NguyenVanA.md`.

### Tran Thi B - 20240002

- **STT & khúc phụ trách:** STT 2, frame 4–9
- **Vai trò & phần việc cụ thể:** Giữ guideline, ghi `QUYET_DINH.md`, kiểm chéo khúc STT 3.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `QUYET_DINH.md`, `report/team/20240002_TranThiB.md`.
```
*(Điền tương tự cho tất cả thành viên STT 3, 4, 5, 6.)*

### 9.2. Mẫu `QUYET_DINH.md`
```markdown
# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, xe thùng kín màu trắng lề phải | Gán Car hay Van? | Gán `Van` vì thân thùng kín chở hàng, dài ~4,9 m | STT 2 - Tran Thi B |
| 2 | Frame 12, xe cách ~39 m ở giữa đường | Đủ điều kiện gán không? | Đếm được 14 điểm LiDAR và thấy trên camera → Gán `Car`, `occlusion=2` | STT 2 - Tran Thi B |
```

### 9.3. Mẫu `KIEM_CHEO.md`
```markdown
# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 1 → STT 2 | 5 | Car trắng lề trái | Mũi khối bị ngược 180 độ | Đã sửa |
| Phase 1 | STT 2 → STT 3 | 11 | Pedestrian gần vỉa hè | Đáy khối lơ lửng ~0,3 m | Đã sửa |
| Phase 2 | STT 4 → STT 1 | 4 | Car đỏ (`gid=3`) | Lệch `gid` tại frame gối 4 (`3` vs `4`) | Đã sửa |
```

### 9.4. Mẫu `SO_ID.csv`
```csv
gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap
1,Car,sedan trang ben trai gan xe ghi hinh,0,24,1
2,Van,xe thung kin do le phai,0,9,1
3,Pedestrian,nguoi di bo ao den via he trai,4,15,2
```
*(Bắt buộc giữ nguyên dòng tiêu đề 6 cột `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`, không thêm số 0 trước `gid`.)*

### 9.5. Mẫu `report/team/group_report.md`
Điền đầy đủ 6 mục, **không để bất kỳ dấu `...` nào**:
- Mục 1: Tên nhóm, số thành viên.
- Mục 2: Tóm tắt hiệu chỉnh Frame 0 & Frame 12 (có bao nhiêu điểm khác nhau ban đầu, chốt được quy ước gì trong `QUYET_DINH.md`).
- Mục 3: Bảng số liệu bất đồng thật từ lần chạy `ghep.py` đầu tiên và lần cuối cùng:
  ```markdown
  | Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
  |---|---:|---:|---|
  | Phase 1 (`khac_biet_p1.csv`) | 14 | 0 | Lệch kích thước quá 15% và thiếu vật ở frame gối |
  | Phase 2 (`khac_biet_p2.csv`) | 7 | 0 | Khác `gid` tại frame gối và quên bấm Outside (`O`) |
  ```
- Mục 4: Nêu đúng **3 ca khó nhất** (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do).
- Mục 6: Đề xuất cụ thể bổ sung vào `GUIDELINE.md` / quy trình kiểm chéo nếu làm lại.

### 9.6. Mẫu `report/team/<MSSV>_<HoTen>.md`
- Đổi dòng 1 từ `# Báo cáo cá nhân — HoVaTen-MSSV` thành `# Báo cáo cá nhân — NguyenVanAn-20241234`.
- Điền đầy đủ 5 mục (Thông tin thành viên, Phần việc phụ trách, Đóng góp cụ thể, Bằng chứng, Tự đánh giá và bài học rút ra), **xóa sạch toàn bộ `...`**.

---

## 10. Xử lý sự cố thường gặp (Troubleshooting)

| Sự cố / Thông báo lỗi | Nguyên nhân | Cách sửa dứt điểm |
| --- | --- | --- |
| `git push` báo `! [rejected] ... fetch first` | Thành viên khác vừa push lên `main` trước bạn | Chạy `git pull --rebase origin main` rồi `git push origin main`. |
| Merge conflict khi `git pull --rebase` | 2 người cùng sửa 1 file dùng chung | Tuân thủ đúng quyền sửa file ở Mục 2. Nếu lỡ conflict, mở file chọn phiên bản đầy đủ hơn → `git add <file>` → `git rebase --continue` → `git push origin main`. |
| `kiem_tra.py`: `[FAIL] TEAM.md vẫn còn placeholder mẫu` | Còn sót chữ `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>` hoặc `...` | Bấm `Ctrl+F` tìm `<` và `...` trong `TEAM.md` để thay/xóa sạch. |
| `kiem_tra.py`: `[FAIL] Thấy nop_bai/p1/nhom_p1.json` | Chép nguyên tên `nhom_p1.json` vào `nop_bai/p1/` | Đổi tên thành `nop_bai/p1/nhom.json` (tương tự `nop_bai/p2/nhom.json`). |
| `kiem_tra.py`: `[FAIL] ... vẫn còn placeholder mẫu chưa điền` | Báo cáo cá nhân còn chữ `HoVaTen-MSSV` hoặc dấu `...` | Sửa dòng tiêu đề và thay toàn bộ `...` bằng nội dung thật. |
| `kiem_tra.py`: `[FAIL] Mới có X báo cáo cá nhân đúng mẫu` | Tên file có dấu tiếng Việt hoặc dấu cách (vd `20240001_Nguyễn Văn A.md`) | Đổi tên không dấu, không khoảng trắng: `20240001_NguyenVanA.md`. |
| `kiem_tra.py`: `[FAIL] ... chưa có cuboid nào` | Xuất Backup khi chưa bấm `Ctrl+S` trên CVAT | Mở lại task trên CVAT kiểm tra còn cuboid không → bấm `Ctrl+S` → Backup Task lại. |
| `ghep.py` báo nhiều lỗi `chỉ người k gán` ở Phase 2 | Quên bấm **Outside (`O`)** khi vật rời vùng gán → CVAT kéo dài khối ma đến frame gối | Mở `P2`, tới frame đầu tiên sau khi vật biến mất, bấm **`O`** trên thẻ Track đó, lưu và xuất lại. |
| `ghep.py` báo `thiếu gid` dù đã điền cho hết Track | Còn vật chỉ xuất hiện **1 frame** ở dạng `CUBOID SHAPE` chưa điền `gid` | Lọc tìm vật ở đúng frame/tọa độ `(x, y)` báo trong CSV → mở `DETAILS` của `CUBOID SHAPE` đó nhập `gid`. |
| `kiem_tra.py`: `[WARN] Phát hiện tệp giải nén từ CVAT Backup` | Lỡ giải nén `.zip` backup vào trong thư mục repo | Xóa các tệp/thư mục giải nén (`data/pointcloud/`, `data/related_images/`, `annotations.json`, `task.json`) ở thư mục gốc repo; **không xóa** `cvat/d26_nhom_backup.zip` và `data/NOTICE.md`. |
| Lỗi CVAT không mở được `d26_nhom_backup.zip` | Đang chạy CVAT sai phiên bản (vd 2.83 thay vì 2.81.0) | Trong thư mục `cvat`: `docker compose down`, `git checkout v2.81.0`, `docker compose up -d`. Nếu vẫn lỗi, chụp màn hình + báo Coach ngay. |
