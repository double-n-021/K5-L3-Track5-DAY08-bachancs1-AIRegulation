# TEAM · Track 5 · Day 08

- **Tên nhóm:** `bachancs1`
- **Lớp:** K5 · Level 3–4 · Track 5 – AI Data & Governance
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi:** *(cập nhật sau)*

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ba thành viên đã chốt tên GitHub tương ứng với phân công (`@double-n-021`, `@nghongsan`, `@laminh-h`). Chi tiết quy trình nhánh và PR xem tại [PHAN_CONG_NHOM.md](PHAN_CONG_NHOM.md).

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `@double-n-021` (`M1`) | | | Chủ trì EU AI Act (`bac-eu.csv`), bậc EU & vai trong `ma-tran.csv`, ca biên `U02` SafeScore, rà soát phần EU trong Capstone. |
| 2 | `@nghongsan` (`M2`) | | | Chủ trì Luật AI Việt Nam (`so-sanh.csv`), mức VN & căn cứ trong `ma-tran.csv`, ca biên `U06` Phát hiện gian lận, rà soát phần VN trong Capstone. |
| 3 | `@laminh-h` (`M3`) | | | Chủ trì NIST AI RMF (`nist.csv`), ánh xạ mã nghĩa vụ, bài mở rộng sự cố (`su-co.csv`), chạy toàn bộ script kiểm tra (`scripts/*`, `labkit`) và tổng hợp Capstone (`xep-loai-rui-ro.csv`, `charter-v0.md`). |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (tạo nhánh, sửa file CSV/Markdown, mở PR vào `main` của fork), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ, review PR), **Người chạy** (chạy script kiểm tra, ghi kết quả vào `ngay-08/lab-8.md`, xác nhận trước khi merge).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | `@double-n-021` | `@nghongsan` | `@laminh-h` |
| Chu trình 2 · Luật AI Việt Nam | `@nghongsan` | `@laminh-h` | `@double-n-021` |
| Chu trình 3 · NIST AI RMF | `@laminh-h` | `@double-n-021` | `@nghongsan` |
| Lab 8 | `@double-n-021` *(phối hợp 3 thành viên)* | `@nghongsan` | `@laminh-h` |

## INDIVIDUAL

Mỗi bạn cập nhật tên GitHub thật của mình, một việc cụ thể đã làm và một điều học được trước khi hoàn tất nộp bài.

### @double-n-021

- Việc đã làm: Chủ trì Chu trình 1 (`ngay-08/bac-eu.csv`, E1–E6), xác định `vai_caseco` và bậc/căn cứ EU AI Act cho `U01–U10` (`ngay-08/ma-tran.csv`), phân tích ca biên `U02` SafeScore (`ngay-08/tranh-luan.md`), trả lời câu 3 & đối chiếu nguồn EU AI Act/Digital Omnibus (`ngay-08/lab-8.md`), và hoàn thiện phần EU trong Capstone (`xep-loai-rui-ro.csv`, `charter-v0.md`).
- Điều học được: Bậc rủi ro EU AI Act phụ thuộc vào mục đích sử dụng và nơi đầu ra được dùng (Điều 2, Phụ lục III), không phụ thuộc trụ sở đặt máy chủ; khi hệ thống lập hồ sơ cá nhân (`profiling`) như SafeScore/DriverFast thì ngoại lệ Điều 6(3) không còn áp dụng, và Digital Omnibus `2026/1744` chỉ lùi hạn Phụ lục III (`02/12/2027`) còn Điều 50 minh bạch đã có hiệu lực từ `02/08/2026`.

### @nghongsan

- Việc đã làm: Chủ trì Chu trình 2 (`ngay-08/so-sanh.csv`, S1–S3), phân loại `muc_vn` và dẫn căn cứ Luật 134/2025/QH15 & QĐ 33/2026/QĐ-TTg cho `U01–U10` (`ngay-08/ma-tran.csv`), phân tích ca biên `U06` Phát hiện gian lận (`ngay-08/tranh-luan.md`), trả lời câu 1–2 & nguồn pháp luật Việt Nam (`ngay-08/lab-8.md`), và hoàn thiện phần VN trong Capstone (`xep-loai-rui-ro.csv`, `charter-v0.md`).
- Điều học được: Luật Trí tuệ nhân tạo Việt Nam phân loại rủi ro cao theo danh mục 6 lĩnh vực trong QĐ 33/2026/QĐ-TTg nên cùng một hệ thống (như DriverFast, SafeScore hay PayLater, Robotaxi) có thể mang hai mức rủi ro trái ngược giữa EU và Việt Nam; ngoài ra doanh nghiệp triển khai ở Việt Nam phải chú ý Luật 91/2025/QH15 cho dữ liệu sinh trắc và nghĩa vụ bồi thường trước của bên triển khai.

### @laminh-h

- Việc đã làm: Khởi tạo bảng phân công nhóm (`PHAN_CONG_NHOM.md`, `TEAM.md`), chủ trì Chu trình 3 (`ngay-08/nist.csv`, N1–N8), ánh xạ mã nghĩa vụ/quyết định/điều kiện trong `ngay-08/ma-tran.csv`, hoàn thành bài mở rộng sự cố (`ngay-08/su-co.csv`, K1–K4), viết câu hỏi chuyển sang Ngày 9 & nguồn NIST/ISO (`ngay-08/lab-8.md`), dựng khung bảng Capstone và kiểm tra toàn bộ script (`scripts/*`, `labkit`).
- Điều học được: Vai trò quyết định bộ mã nghĩa vụ cụ thể, nhưng chính chức danh nghiệp vụ (`owner_tuan_thu`) mới là người chịu trách nhiệm thực thi; đồng thời NIST AI RMF 1.0 (Govern, Map, Measure, Manage) và ISO/IEC 42001 là công cụ tổ chức vận hành kiểm soát tuân thủ hằng ngày, còn script kiểm tra chỉ rà hình thức nên vẫn cần đối chiếu điều luật gốc.
