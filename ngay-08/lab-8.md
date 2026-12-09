# Lab 8: ghi chép của nhóm

**Nhóm:** bachancs1   **Thành viên có mặt:** Nguyên (M1), San (M2), Lâm Minh (M3)

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó? **MoodCam (U05)** khác nhiều nhất: EU xếp **bị cấm** (Điều 5, suy luận cảm xúc ở nơi làm việc), còn Việt Nam không có lệnh cấm tương ứng trong Điều 7 Luật 134/2025, và hệ thống cũng không dùng ở Việt Nam. Nhóm thứ hai là **DriverFast (U01), SafeScore (U02), Phát hiện gian lận (U06)**: EU xếp **rủi ro cao** vì Phụ lục III điểm 4 bao gồm tuyển dụng và quản lý người lao động, còn Việt Nam chỉ xếp **thấp** vì danh mục QĐ 33/2026 chưa có lĩnh vực tuyển dụng, lao động. Lý do: EU định nghĩa rủi ro cao theo **mục đích sử dụng tác động tới quyền cơ bản**, còn Việt Nam theo **danh mục lĩnh vực cụ thể** do Thủ tướng ban hành (ngân hàng, giao thông, y tế, giáo dục). Ngược lại, **PayLater (U08)** và **Robotaxi (U09)** là rủi ro cao ở Việt Nam nhưng không thuộc phạm vi EU vì chỉ chạy ở Việt Nam.
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào? Với cả hai, CaseCo là **bên triển khai**: mua hệ thống của người khác (FaceCheck Pte. Ltd. ở Singapore, hãng xe tự lái nước ngoài) và dùng trong hoạt động của mình. Vì vậy CaseCo không phải tự đánh giá sự phù hợp hay lập hồ sơ kỹ thuật. Đó là việc của nhà cung cấp (VN-CA, VN-HS, VN-DD với Robotaxi). Nghĩa vụ của CaseCo là **dùng đúng và giám sát**. Với **Robotaxi** (rủi ro cao theo QĐ 33/2026, lái tự động mức cao), CaseCo phải bảo đảm con người giám sát và can thiệp được (VN-HO), giải trình với cơ quan nhà nước (VN-GT), xử lý và báo cáo sự cố (VN-SC). Nếu xe gây thiệt hại, CaseCo là bên triển khai nên **bồi thường trước** rồi mới đòi hãng xe hoàn trả. Với **FaceCheck** (đối chiếu 1:1, không thuộc Phụ lục III điểm 1(a), không thuộc danh mục Việt Nam), CaseCo gần như không có nghĩa vụ riêng theo luật AI, nhưng vẫn phải bảo vệ dữ liệu sinh trắc theo Luật 91/2025. Vì là bên triển khai, CaseCo nên đưa vào hợp đồng yêu cầu nhà cung cấp gửi hồ sơ phân loại và đầu mối tại Việt Nam.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao? …

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng? Nhóm đề xuất: **Hội đồng AI có trách nhiệm** (gồm Giám đốc Tuân thủ, Trưởng phòng Pháp chế, Giám đốc Rủi ro và owner nghiệp vụ của hệ thống) phê duyệt. **Giám đốc Tuân thủ ký** quyết định cuối. Owner nghiệp vụ (ví dụ Trưởng phòng Tuyển dụng tài xế với DriverFast) không tự phê duyệt hệ thống của mình. Hồ sơ phê duyệt phải có hồ sơ phân loại, kết quả kiểm định thiên lệch (NIST "Measure") và kế hoạch ứng phó sự cố (NIST "Manage").
- Câu hỏi mang sang: khi Hội đồng AI và owner nghiệp vụ bất đồng (ví dụ owner muốn mở SafeScore ở Ba Lan đúng hạn nhưng Pháp chế chưa trả lời ca biên), ai có quyền quyết định cuối, và bằng chứng tối thiểu nào đủ để cho "tiếp tục có điều kiện"?

## Nguồn tham khảo
- EU AI Act: …
- Luật Trí tuệ nhân tạo 134/2025/QH15; Nghị định 142/2026/NĐ-CP; Quyết định 33/2026/QĐ-TTg (danh mục rủi ro cao); Luật 91/2025/QH15 (bảo vệ dữ liệu cá nhân); Bộ luật Lao động 2019 khoản 8 Điều 3. Tóm tắt dùng: `du-lieu/luat-ai-vn-tom-tat.md`.
- NIST AI 100-1, AI Risk Management Framework 1.0 (2023): bốn chức năng Govern, Map, Measure, Manage, dùng ở `ngay-08/nist.csv`.
- ISO/IEC 42001:2023 (hệ thống quản lý AI, có thể chứng nhận); ISO/IEC 23894:2023 (quản lý rủi ro AI); ISO/IEC 42005:2025 (đánh giá tác động của hệ thống AI, dùng cho Ngày 9).
