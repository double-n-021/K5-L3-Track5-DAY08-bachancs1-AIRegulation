# Ghi chú học tập · Day 08: Luật và chuẩn mực về AI

## 1. Các định nghĩa cốt lõi

- **Hệ thống AI (EU AI Act Điều 3(1)):** Hệ thống dựa trên máy móc có mức độ tự chủ nhất định, có thể thích nghi sau triển khai và suy luận từ dữ liệu đầu vào để tạo ra dự đoán, nội dung, khuyến nghị hoặc quyết định ảnh hưởng đến môi trường vật lý hoặc ảo.
- **Mục đích sử dụng dự kiến (Intended Purpose):** Công dụng cụ thể mà nhà cung cấp thiết kế và tuyên bố cho hệ thống AI. Đây là căn cứ chính để phân bậc rủi ro, không phải thuật toán hay độ lớn của mô hình.
- **Luật (Regulation / Law):** Văn bản quy phạm pháp luật có tính bắt buộc và chế tài xử phạt (ví dụ EU AI Act, Luật 134/2025/QH15).
- **Tiêu chuẩn (Standard):** Tài liệu kỹ thuật/quản trị chuẩn hóa chỉ ra cách làm (ví dụ ISO/IEC 42001:2023 là tiêu chuẩn tự nguyện; riêng tiêu chuẩn hài hòa công báo OJEU như EN 18286:2026 tạo suy đoán hợp chuẩn theo Điều 40 EU AI Act).
- **Khung quản trị rủi ro (Framework):** Hướng dẫn tư duy và tổ chức công việc tự nguyện, không cấp chứng chỉ (ví dụ NIST AI RMF 1.0).

## 2. Phân loại rủi ro theo EU AI Act (Quy định (EU) 2024/1689 & Digital Omnibus 2026/1744)

- **Phạm vi áp dụng (Điều 2):** Áp dụng cho nhà cung cấp đưa hệ thống ra thị trường EU (dù đặt trụ sở ở Việt Nam) và cho cả nhà cung cấp, bên triển khai ngoài EU nếu **đầu ra của hệ thống được sử dụng tại EU**. Hệ thống chỉ dùng ở Việt Nam và đầu ra không dùng ở EU xếp `NGOAI_PHAM_VI`.
- **Bốn bậc rủi ro (kèm chế độ riêng cho GPAI từ 02/08/2025):**
  - `CAM` (Điều 5, hiệu lực từ `02/02/2025`; bổ sung cấm deepfake xâm hại tình dục/CSAM từ `02/12/2026`): chấm điểm xã hội, thao túng gây hại, lợi dụng điểm yếu, cào ảnh khuôn mặt không chọn lọc, suy luận cảm xúc tại nơi làm việc/trường học (trừ lý do y tế hoặc an toàn). Quyết định bắt buộc là `DUNG`.
  - `CAO` (Điều 6, Phụ lục I và Phụ lục III): thành phần an toàn sản phẩm có luật EU riêng (`Phụ lục I`, hạn áp dụng sau Digital Omnibus là `02/08/2028`) hoặc 8 lĩnh vực nhạy cảm (`Phụ lục III`, hạn áp dụng sau Digital Omnibus là `02/12/2027` thay cho `02/08/2026`), đặc biệt điểm `4(a)` tuyển dụng, `4(b)` quản lý người lao động và `5(b)` chấm điểm tín dụng cá nhân (loại trừ phát hiện gian lận tài chính). Ngoại lệ `Điều 6(3)` **không bao giờ áp dụng** nếu hệ thống lập hồ sơ cá nhân (`profiling`).
  - `MINH_BACH` (Điều 50, áp dụng từ `02/08/2026`, không bị hoãn): thông báo đang tương tác với AI (`50(1)`), đánh dấu nội dung tổng hợp máy đọc được (`50(2)`), thông báo nhận diện cảm xúc/sinh trắc hợp pháp (`50(3)`), công bố deepfake (`50(4)`).
  - `TOI_THIEU`: các hệ thống còn lại (lọc thư rác, ETA, xác minh sinh trắc 1:1). Không có nghĩa vụ riêng của EU AI Act nhưng vẫn tuân thủ GDPR và luật chuyên ngành.

## 3. Phân loại rủi ro theo Luật Trí tuệ nhân tạo Việt Nam

- **Hệ thống văn bản:** Luật Trí tuệ nhân tạo `134/2025/QH15` (thông qua `10/12/2025`, hiệu lực `01/03/2026`), Nghị định `142/2026/NĐ-CP` (`30/04/2026`), Quyết định `33/2026/QĐ-TTg` (ban hành `30/06/2026`, hiệu lực `15/08/2026`).
- **Ba mức rủi ro (Điều 9 Luật 134/2025) và hành vi bị nghiêm cấm (Điều 7):**
  - `CAO`: Chỉ các hệ thống thuộc **Danh mục 6 lĩnh vực tại QĐ 33/2026/QĐ-TTg**: Giáo dục, Dân tộc/Tôn giáo, Y tế, Ngân hàng (giao dịch điện tử tự động, cấp tín dụng tự động), Tố tụng và Giao thông vận tải (31 hệ thống, gồm lái tự động mức cao). **Tuyển dụng và quản lý lao động hiện không có trong danh mục.** Hạn chuyển tiếp hệ thống vận hành trước `15/08/2026`: `01/03/2027` (giao thông và ngành khác) và `01/09/2027` (y tế, giáo dục, tài chính).
  - `TRUNG_BINH`: Không thuộc QĐ 33/2026 nhưng có khả năng gây nhầm lẫn vì người dùng không biết đang tương tác với AI hoặc nội dung do AI tạo (cần minh bạch, gắn nhãn và thông báo qua Cổng một cửa Bộ KH&CN).
  - `THAP`: Các hệ thống còn lại (khuyến khích áp dụng tiêu chuẩn kỹ thuật).
  - `CAM` (Điều 7): lợi dụng AI vi phạm pháp luật, deepfake lừa đảo gây hại nghiêm trọng, lợi dụng người dễ tổn thương, **thu thập/xử lý dữ liệu huấn luyện trái pháp luật**.
- **Luôn áp dụng bất kể mức:** Luật Bảo vệ dữ liệu cá nhân `91/2025/QH15` (Điều 25, Điều 30) và Bộ luật Lao động `2019` (khoản 8 Điều 3).

## 4. Phân biệt Nhà cung cấp (Provider) và Bên triển khai (Deployer)

- **Nhà cung cấp (`NHA_CUNG_CAP`):** Phát triển (hoặc thuê phát triển) và đưa hệ thống AI ra thị trường hoặc vào sử dụng dưới tên/nhãn hiệu của mình. Gánh phần lớn nghĩa vụ kỹ thuật và hồ sơ (`EU Điều 9–17, 22, 43, 49, 72–73`; `VN Điều 10, 13, 14`).
- **Bên triển khai (`BEN_TRIEN_KHAI`):** Sử dụng hệ thống AI dưới thẩm quyền của mình trong hoạt động chuyên môn/thương mại. Chịu nghĩa vụ dùng đúng hướng dẫn, giao người giám sát có năng lực, lưu nhật ký tối thiểu `6 tháng`, thông báo người lao động và lập FRIA khi thuộc diện (`EU Điều 26, 27`); tại Việt Nam phải **bồi thường trước cho người bị hại** nếu hệ thống rủi ro cao chạy đúng quy định mà vẫn gây thiệt hại, rồi mới yêu cầu nhà cung cấp hoàn trả theo hợp đồng.
- **Chuyển vai thành Nhà cung cấp (`EU Điều 25(1)`):** Bên triển khai/nhập khẩu/phân phối lập tức trở thành Nhà cung cấp nếu gắn nhãn tên mình, sửa đổi đáng kể (như huấn luyện lại đổi hiệu năng), hoặc đổi mục đích một hệ thống (kể cả GPAI/chatbot) thành hệ thống rủi ro cao.

## 5. Tóm tắt nghĩa vụ pháp lý chính

- **Nhóm Rủi ro cao EU:** Quản lý rủi ro (`EU-RM`), quản trị dữ liệu (`EU-DG`), hồ sơ kỹ thuật (`EU-TD`), ghi log tự động và giữ tối thiểu 6 tháng (`EU-LOG`, `EU-D-LOG`), hướng dẫn sử dụng (`EU-TR`), giám sát con người (`EU-HO`, `EU-D-HO`), chính xác/an ninh (`EU-ACC`), QMS (`EU-QMS`), đại diện tại EU cho nhà cung cấp ngoài EU (`EU-AR`), đánh giá sự phù hợp (`EU-CA`), đăng ký EU (`EU-REG`), hậu kiểm (`EU-PMM`), báo sự cố nghiêm trọng tối đa `15 / 10 / 2 ngày` (`EU-INC`), thông báo người lao động (`EU-D-WORK`), thông báo cá nhân (`EU-D-INFO`), FRIA (`EU-FRIA`).
- **Nhóm Minh bạch EU / Trung bình VN:** Thông báo tương tác AI (`EU-T50-1`), đánh dấu máy đọc được (`EU-T50-2`), công bố deepfake (`EU-T50-4`), lập hồ sơ phân loại và thông báo Cổng một cửa VN (`VN-PL`, `VN-MB`).
- **Nhóm Rủi ro cao VN:** Tự phân loại & thông báo (`VN-PL`), đánh giá sự phù hợp (`VN-CA`), hồ sơ kỹ thuật & nhật ký (`VN-HS`), giám sát và can thiệp con người (`VN-HO`), giải trình (`VN-GT`), xử lý & báo sự cố `72 giờ / 05 ngày làm việc` theo khoản 3 Điều 19 NĐ 142/2026/NĐ-CP (`VN-SC`), đầu mối tại Việt Nam cho nhà cung cấp nước ngoài (`VN-DD`).

## 6. NIST AI RMF 1.0 (NIST AI 100-1)

- **GOVERN (Xuyên suốt):** Chính sách AI, phân quyền phê duyệt rủi ro cao, đào tạo trách nhiệm/hiểu biết AI (`N1, N5`).
- **MAP:** Lập danh mục hệ thống AI, xác định bối cảnh sử dụng, giới hạn kỹ thuật và người bị ảnh hưởng (`N2, N6`).
- **MEASURE:** Đo lường định lượng độ công bằng, độ chính xác, kiểm thử đối kháng red-team (`N3, N7`).
- **MANAGE:** Quyết định huấn luyện lại hoặc dừng mô hình khi vượt ngưỡng, kế hoạch ứng phó sự cố và kênh khiếu nại (`N4, N8`).

## 7. Các tiêu chuẩn ISO liên quan và mối quan hệ với pháp luật

- **ISO/IEC 42001:2023 (AI Management System - AIMS):** Tiêu chuẩn quốc tế có thể chứng nhận về hệ thống quản lý AI theo vòng lặp PDCA (Clauses 4–10 và 38 kiểm soát Phụ lục A), giúp tổ chức duy trì sống quy trình tuân thủ và bằng chứng kiểm toán.
- **ISO/IEC 23894:2023 (AI Risk Management):** Hướng dẫn quy trình nhận diện, đánh giá và xử lý các rủi ro đặc thù của AI (thiên lệch, trôi dạt, thiếu minh bạch), hỗ trợ thực thi Điều 9 EU AI Act.
- **ISO/IEC 42005:2025 (AI System Impact Assessment):** Hướng dẫn thực hiện đánh giá tác động hệ thống AI lên cá nhân và xã hội, hỗ trợ xây dựng FRIA (Điều 27 EU AI Act) và mở rộng từ DPIA.
- **Giới hạn pháp lý cần nhớ:** Áp dụng ISO/IEC 42001 hoặc NIST AI RMF **không tự động chứng minh tuân thủ đầy đủ EU AI Act hay Luật 134/2025**. Để hưởng suy đoán hợp chuẩn tại EU theo Điều 40, cần áp dụng các tiêu chuẩn hài hòa công báo trên OJEU (như `EN 18286:2026` cho QMS Điều 17 theo Quyết định `(EU) 2026/2274`).

## 8. Ví dụ đối chiếu từ CaseCo

- **DriverFast (`U01 / A10`):** `EU: CAO` (Phụ lục III 4(a)), `VN: THAP` (tuyển dụng ngoài QĐ 33/2026); CaseCo vai `CA_HAI`, cần đại diện EU (`EU-AR`) và ưu tiên xử lý dữ liệu thiên lệch (`EU-DG`) trước `02/12/2027`.
- **MoodCam (`U05`):** `EU: CAM` (Điều 5(1)(f) suy luận cảm xúc nơi làm việc) -> quyết định bắt buộc là `DUNG`.
- **FaceCheck (`U04 / A11`):** CaseCo vai `BEN_TRIEN_KHAI`, xác minh 1:1 nên `EU: TOI_THIEU`, `VN: THAP`, nhưng bắt buộc tuân thủ bảo vệ dữ liệu sinh trắc học (Luật 91/2025 & GDPR).
- **PayLater (`U08`) và Robotaxi (`U09`):** Chỉ chạy tại Việt Nam nên `EU: NGOAI_PHAM_VI`, nhưng thuộc **`VN: CAO`** theo QĐ 33/2026 (lĩnh vực ngân hàng và giao thông vận tải).
- **SafeScore (`U02 / A08`) và Phát hiện gian lận (`U06 / A05`):** Hai ca biên điển hình cần trình bày lập luận hai phía, nêu rõ giả định và chuyển câu hỏi cụ thể cho Pháp chế thay vì tự suy đoán.

## 9. Những lỗi phân loại thường gặp cần tránh

- Cho rằng công ty đặt trụ sở hoặc máy chủ tại Việt Nam thì nằm ngoài phạm vi EU AI Act (sai Điều 2(1)(a),(c)).
- Nghĩ rằng hệ thống có nhân viên duyệt cuối (human-in-the-loop) nên được hạ từ Rủi ro cao xuống Tối thiểu (sai: giám sát con người là nghĩa vụ Điều 14, không phải điều kiện hạ bậc; ngoài ra profiling khóa ngoại lệ Điều 6(3)).
- Sao chép bậc EU sang mức Việt Nam hoặc xếp mức `CAO` Việt Nam chỉ vì mức tác động nội bộ cao mà không đối chiếu 6 lĩnh vực trong QĐ 33/2026.
- Nhầm lẫn rằng Digital Omnibus 2026/1744 hoãn toàn bộ EU AI Act (thực tế chỉ lùi hạn Rủi ro cao Phụ lục III/I; Điều 5, GPAI và Điều 50 đã áp dụng).
- Gán `owner_tuan_thu` cho phòng IT hay Data Engineering thay vì chức danh nghiệp vụ.
- Tin tưởng tuyệt đối vào kết quả script PASS như bằng chứng đúng về mặt pháp lý (script chỉ kiểm hình thức).

## 10. Điều khoản trọng tâm và nguồn xác minh

- **EU AI Act:** Quy định (EU) `2024/1689` (EUR-Lex, hiệu lực `01/08/2024`) và bản sửa đổi Digital Omnibus Quy định (EU) `2026/1744` (hiệu lực `27/07/2026`): Điều 2, 3(1),(3),(4),(49),(61), 4, 5, 6, 9–17, 19, 22, 25–27, 40, 43, 49, 50, 72, 73, 86, 99; Phụ lục I, III, IV.
- **Pháp luật Việt Nam:** Luật `134/2025/QH15` (hiệu lực `01/03/2026`, Điều 7, 9–14), Nghị định `142/2026/NĐ-CP` (`30/04/2026`, Điều 19), Quyết định `33/2026/QĐ-TTg` (hiệu lực `15/08/2026`), Luật `91/2025/QH15` (Điều 25, 30), Bộ luật Lao động `2019` (khoản 8 Điều 3).
- **Chuẩn quốc tế và hài hòa:** NIST AI 100-1 (2023), ISO/IEC 42001:2023, ISO/IEC 23894:2023, ISO/IEC 42005:2025, EN 18286:2026 (Decision (EU) 2026/2274).

## 11. Câu hỏi tự kiểm sau buổi Lab 8

1. Khi nào một doanh nghiệp đặt trụ sở và máy chủ tại Việt Nam vẫn phải tuân thủ EU AI Act, và cần thêm đại diện nào nếu cung cấp hệ thống rủi ro cao?
2. Vì sao cùng một hệ thống DriverFast lại xếp `CAO` theo EU AI Act nhưng `THAP` theo Quyết định 33/2026/QĐ-TTg, và điều đó có nghĩa là ở Việt Nam không cần kiểm soát gì không?
3. Ba hành vi nào theo Điều 25(1) EU AI Act khiến một Bên triển khai bị chuyển vai thành Nhà cung cấp?
4. Vì sao `U05` MoodCam bắt buộc có quyết định `DUNG` trong khi `U01` DriverFast và `U09` Robotaxi có thể chọn `TIEP_TUC_CO_DIEU_KIEN`?
5. Sự khác biệt giữa thời hạn báo cáo sự cố 15 ngày và 2 ngày theo Điều 73 EU AI Act (ví dụ K1 và K2), và quy định 72 giờ / 05 ngày làm việc theo khoản 3 Điều 19 Nghị định 142/2026/NĐ-CP (ví dụ K4) là gì?
6. Vì sao đạt chứng chỉ ISO/IEC 42001:2023 chưa đủ để tuyên bố tuân thủ đầy đủ EU AI Act, và doanh nghiệp nên kết hợp NIST AI RMF với ISO/IEC 42001 như thế nào?
