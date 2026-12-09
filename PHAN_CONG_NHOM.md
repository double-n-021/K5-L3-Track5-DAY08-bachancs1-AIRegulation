# Bảng Phân Công Công Việc & Quy Trình Git · Nhóm `bachancs1` (Day 08)

- **Tên nhóm:** `bachancs1`
- **Quy mô:** 3 thành viên (tạm ẩn danh, sẽ cập nhật tên GitHub từng thành viên sau khi chốt phân vai)
- **Học phần:** Track 5 · Day 08 – AI Law & Standards
- **Repo fork chính thức của nhóm:** `https://github.com/double-n-021/K5-L3-Track5-DAY08-bachancs1-AIRegulation`

## 1. Quy ước đặt tên (Repo, Branch, Commit, PR)

### Kho lưu trữ & nhánh chính
- Repo fork của nhóm: `K5-L3-Track5-DAY08-bachancs1-AIRegulation`
- Nhánh chính để nộp bài: `main`

### Quy ước đặt tên nhánh (`branch`)
Trước khi hoàn thành bất kỳ phần việc nào, bắt buộc tạo nhánh riêng từ `main` theo bảng sau:

| Giai đoạn / Phần việc | Tên nhánh chuẩn |
|---|---|
| Bảng phân công & `TEAM.md` | `docs/phan-cong-bachancs1` |
| Chu trình 1 · EU AI Act | `feat/c1-eu-ai-act` |
| Chu trình 2 · Luật AI Việt Nam | `feat/c2-luat-ai-vn` |
| Chu trình 3 · NIST AI RMF | `feat/c3-nist-rmf` |
| Lab 8 · Ma trận nghĩa vụ (`U01–U10`) | `feat/lab8-ma-tran-nghia-vu` |
| Lab 8 · Hai ca biên & Ghi chép | `feat/lab8-ca-bien-va-ghichep` |
| Mở rộng · Sự cố sau triển khai | `feat/ext-su-co-ai` |
| Capstone · Xếp loại rủi ro & Charter | `feat/capstone-tuan-thu-ai` |
| Ghi chú học tập & Cập nhật thành viên | `docs/ghi-chu-hoc-tap` |

### Quy ước Commit & Pull Request (PR)
- Mẫu commit: `<type>(<scope>): <mô tả ngắn gọn>`
  - Ví dụ: `docs(plan): them bang phan cong an danh cho 3 thanh vien nhom bachancs1`
  - Ví dụ: `feat(c1): phan loai bac EU cho E1-E6 trong bac-eu.csv`
- Mẫu tiêu đề PR: `[Day08][<Phần>] <Mô tả ngắn>`

### Quy tắc PR bắt buộc (Tuyệt đối không mở PR vào repo gốc của chương trình)
1. **Không commit trực tiếp lên `main`** cho các phần bài làm; luôn tạo nhánh riêng từ `main` mới nhất.
2. **Mở PR vào chính repo fork của nhóm** bằng mẫu đường dẫn:
   `https://github.com/double-n-021/K5-L3-Track5-DAY08-bachancs1-AIRegulation/compare/main...<ten-branch>?expand=1`
3. Tại màn hình tạo PR trên GitHub, **kiểm tra bắt buộc `base repository` là `double-n-021/K5-L3-Track5-DAY08-bachancs1-AIRegulation` và `base: main`**. **TUYỆT ĐỐI KHÔNG chọn `VinUni-AI20k/AI20K-Track5-Day08-AI-Law-Standards`**.
4. Chạy script kiểm tra tương ứng không còn lỗi `✗` rồi mới mở PR.
5. Có ít nhất **1 thành viên khác review chéo** (kiểm tra số điều luật, vai trò, không sửa `du-lieu/`) rồi mới bấm **Merge pull request** vào `main`.

## 2. Danh sách 3 thành viên (ẩn danh – cập nhật sau)

| Mã thành viên | Tên GitHub (cập nhật sau) | Hướng phụ trách chính |
|---|---|---|
| **Thành viên 1** (`M1`) | `@member-1` *(chưa phân, cập nhật sau)* | Chủ trì EU AI Act, phạm vi áp dụng, vai trò & Điều 25, ca biên `U02` SafeScore, rà soát PR pháp lý |
| **Thành viên 2** (`M2`) | `@member-2` *(chưa phân, cập nhật sau)* | Chủ trì Luật AI Việt Nam (`134/2025`, `NĐ 142/2026`, `QĐ 33/2026`), so sánh hai luật, ca biên `U06` Phát hiện gian lận |
| **Thành viên 3** (`M3`) | `@member-3` *(chưa phân, cập nhật sau)* | Chủ trì NIST AI RMF, ánh xạ mã nghĩa vụ, chạy script kiểm thử (`scripts/*`, `labkit`), tổng hợp Capstone & điều phối PR |

## 3. Lịch luân phiên 3 vai chuẩn theo Chu trình (khớp `TEAM.md`)

Ba vai đổi sau mỗi chu trình để cả 3 thành viên đều nắm cả pháp lý lẫn kỹ thuật:
- **Người gõ (Writer):** Tạo nhánh, cập nhật file CSV/Markdown, mở PR vào `main` của fork.
- **Người đọc (Reader):** Đọc tình huống, đối chiếu bản tóm tắt luật và văn bản gốc, giữ giờ, review PR.
- **Người chạy (Runner):** Chạy script kiểm tra, rà soát cảnh báo `!`, kiểm tra `du-lieu/` không bị sửa, xác nhận merge.

| Phần việc | Người gõ (Tạo branch & PR) | Người đọc (Đối chiếu & Review PR) | Người chạy (Test & Xác nhận Merge) |
|---|---|---|---|
| Chu trình 1 · EU AI Act (`bac-eu.csv`) | `M1` | `M2` | `M3` |
| Chu trình 2 · Luật AI VN (`so-sanh.csv`) | `M2` | `M3` | `M1` |
| Chu trình 3 · NIST AI RMF (`nist.csv`) | `M3` | `M1` | `M2` |
| Lab 8 · Ma trận (`ma-tran.csv`) | `M1` *(phối hợp M2, M3)* | `M2` | `M3` |
| Lab 8 · Ca biên & Ghi chép (`tranh-luan.md`, `lab-8.md`) | `M2` | `M3` | `M1` |
| Mở rộng · Sự cố (`su-co.csv`) | `M3` | `M1` | `M2` |
| Capstone · Xếp loại & Charter (`xep-loai-rui-ro.csv`, `charter-v0.md`) | `M3` *(phối hợp M1, M2)* | `M1` | `M2` |

## 4. Bảng phân công chi tiết từng hạng mục

| STT | Hạng mục | Tệp phụ trách | Branch | Người làm chính | Người review PR | Lệnh kiểm tra trước khi PR | Trạng thái |
|---:|---|---|---|---|---|---|---|
| 0 | Thiết lập phân công nhóm | `PHAN_CONG_NHOM.md`, `TEAM.md` | `docs/phan-cong-bachancs1` | `M3` | `M1`, `M2` | `python check_setup.py` | ✅ Đã merge (PR #1) |
| 1 | Chu trình 1 · EU AI Act | `ngay-08/bac-eu.csv` | `feat/c1-eu-ai-act` | `M1` | `M2` | `python scripts/kiem_bac_eu.py` | ✅ Đã merge (PR #2) · script đạt |
| 2 | Chu trình 2 · Hai luật | `ngay-08/so-sanh.csv` | `feat/c2-luat-ai-vn` | `M2` | `M3` | `python scripts/kiem_so_sanh.py` | 🟡 Đã push (`0cabaed`, nghongsan) · script đạt · chờ PR |
| 3 | Chu trình 3 · NIST AI RMF | `ngay-08/nist.csv` | `feat/c3-nist-rmf` | `M3` | `M1` | `python scripts/kiem_nist.py` | 🟡 Đã push (`7545452`, laminh-h) · script đạt · chờ PR |
| 4 | Lab 8 · Ma trận nghĩa vụ (`U01–U10`) | `ngay-08/ma-tran.csv`, `ket-qua/ma-tran-nghia-vu.md` | `feat/lab8-ma-tran-nghia-vu` | `M1` (bậc EU & vai), `M2` (mức VN), `M3` (nghĩa vụ & xuất bảng) | Chéo 3 người | `python scripts/kiem_ma_tran.py` | 🟠 Đã push mức VN, nghĩa vụ, quyết định (`520e86c`, laminh-h) · chờ `M1` điền `vai_caseco`, `bac_eu`, `can_cu_eu` |
| 5 | Lab 8 · Hai ca biên & Ghi chép | `ngay-08/tranh-luan.md`, `ngay-08/lab-8.md` | `feat/lab8-ca-bien-va-ghichep` | `M2` (`U06`, câu 1–2), `M1` (`U02`, câu 3 & nguồn EU), `M3` (nguồn NIST/ISO & câu Ngày 9) | `M3`, `M1` | `python -m labkit` | 🟠 Đã push U06, câu 1–2, câu Ngày 9, nguồn VN/NIST/ISO (`e9a3ef1`, nghongsan) · chờ `M1` điền U02, câu 3, nguồn EU |
| 6 | Mở rộng · Sự cố sau triển khai | `ngay-08/su-co.csv` | `feat/ext-su-co-ai` | `M3` | `M1` | `python scripts/kiem_su_co.py` | 🟡 Đã push (`b7ac2e7`, laminh-h) · script đạt · chờ PR |
| 7 | Capstone · Danh mục, Xếp loại & Charter | `capstone/khung-ai/danh-muc-ai.csv`, `xep-loai-rui-ro.csv`, `capstone/van-hanh/charter-v0.md` | `feat/capstone-tuan-thu-ai` | `M3` (khung & kiểm tra), `M1` (cột EU & mục EU), `M2` (cột VN & mục VN) | Chéo 3 người | `python scripts/kiem_xep_loai.py` và `python -m labkit --capstone` | 🟠 Đã push cột VN, nghĩa vụ, owner, hạn và mục VN của Charter (`fa09b40`, laminh-h) · chờ `M1` điền cột EU và mục EU |
| 8 | Ghi chú ôn tập & Cập nhật tên thành viên | `ngay-08/ghi-chu-hoc-tap.md`, `TEAM.md` | `docs/ghi-chu-hoc-tap` | `M1`, `M2`, `M3` | Cả nhóm | `python -m labkit --capstone` | ⬜ Chưa bắt đầu |

> Chú thích trạng thái (cập nhật 09/12/2026): ✅ đã merge vào `main` · 🟡 xong, chờ mở/merge PR · 🟠 đã push một phần, chờ thành viên khác · ⬜ chưa bắt đầu. Bài trên nhánh chưa merge sẽ **không** hiện ở `main`; xem bằng `git switch <ten-nhanh>`.

## 5. Checklist kiểm duyệt trước khi Merge mọi PR

- Không sửa bất kỳ tệp nào trong `du-lieu/` (`git diff --name-only du-lieu/` phải trống).
- Không đưa dữ liệu thật, mật khẩu, khóa API hay thông tin cá nhân chưa cho phép vào repo.
- Mọi hệ thống xếp `CAM` bắt buộc có `quyet_dinh = DUNG`.
- Mọi `owner_tuan_thu` là chức danh nghiệp vụ (không ghi IT, Data Engineering hay phòng ban chung chung).
- Base của PR trỏ đúng nhánh `main` của fork `double-n-021/K5-L3-Track5-DAY08-bachancs1-AIRegulation` (không mở PR vào `VinUni-AI20k`).
- Đã chạy lệnh kiểm tra tương ứng đạt `0` lỗi `✗` và rà soát kỹ mọi cảnh báo `!`.
