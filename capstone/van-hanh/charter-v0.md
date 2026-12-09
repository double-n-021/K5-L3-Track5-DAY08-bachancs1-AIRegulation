# Charter quản trị dữ liệu CaseCo · v0 · Nhóm bachancs1

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–7 từ fork Ngày 7. Ngày 8 điền mục "Tuân thủ pháp luật về AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

- Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi: **Việt Nam**: Luật Trí tuệ nhân tạo 134/2025/QH15 (hiệu lực 1/3/2026), Nghị định 142/2026/NĐ-CP, danh mục rủi ro cao theo Quyết định 33/2026/QĐ-TTg (hiệu lực 15/8/2026); luôn áp dụng thêm Luật 91/2025/QH15 Điều 30 về xử lý dữ liệu cá nhân bằng AI và khoản 8 Điều 3 Bộ luật Lao động 2019. **Ba Lan (EU)**: EU AI Act — Quy định (EU) 2024/1689 đã sửa bởi Quy định (EU) 2026/1744 (Digital Omnibus, hiệu lực 27/7/2026) áp dụng theo Điều 2(1)(a),(c) cho mọi hệ thống đưa ra thị trường EU hoặc đầu ra dùng tại Ba Lan và Đức (cùng GDPR cho dữ liệu cá nhân); các hệ thống chỉ vận hành tại Việt Nam xếp `NGOAI_PHAM_VI`.
- Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau ([capstone/khung-ai/xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv)): theo Luật 134/2025, **0/7** hệ thống AI trong danh mục là rủi ro cao (không hệ thống nào thuộc 6 lĩnh vực của QĐ 33/2026); 1 hệ thống rủi ro trung bình (Chatbot hỗ trợ khách, A06), 6 hệ thống rủi ro thấp. Theo EU AI Act: **3/7** hệ thống bậc rủi ro cao (`CAO` — `A10` DriverFast theo Phụ lục III 4(a), cùng hai ca biên `A08` SafeScore và `A05` Phát hiện gian lận theo Phụ lục III 4(b)), **1/7** bậc minh bạch (`A06` Chatbot theo Điều 50(1)), và **3/7** bậc tối thiểu (`A01` ETA, `A03` Gợi ý điểm đến, `A11` FaceCheck xác minh 1:1). Hệ thống hai luật xếp khác nhau: **A10 DriverFast**, **A08 SafeScore** và **A05 Phát hiện gian lận** (`EU: CAO` so với `VN: THAP`), vì Phụ lục III điểm 4 của EU AI Act điều chỉnh tuyển dụng và quản lý người lao động, trong khi danh mục QĐ 33/2026 của Việt Nam chưa đưa lĩnh vực này vào nhóm rủi ro cao.
- Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: owner nghiệp vụ của từng hệ thống (cột `owner_tuan_thu`) tự phân loại theo mẫu hồ sơ ở Điều 10 Luật 134/2025, Trưởng phòng Pháp chế rà soát căn cứ, **Giám đốc Tuân thủ ký** hồ sơ phân loại và hồ sơ thông báo qua Cổng một cửa (với mức trung bình và cao). Phân loại lại mỗi khi đổi mục đích, mở thị trường mới (ví dụ Ba Lan) hoặc tích hợp mô hình mới.
- Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành: (1) **Tự phân loại và lập hồ sơ cho cả 7 hệ thống AI** (VN-PL), thông báo Chatbot qua Cổng một cửa: hạn **2027-03**, owner từng hệ thống, Giám đốc Tuân thủ ký; (2) **Minh bạch cho Chatbot hỗ trợ khách** (VN-MB; EU-T50-1, đã áp dụng ở EU từ 2/8/2026): báo khách đang trò chuyện với AI trước khi mở ở Ba Lan, hạn **2027-01**, Giám đốc Chăm sóc khách hàng; (3) **Hệ thống quản lý rủi ro và quản trị dữ liệu huấn luyện (EU-RM, EU-DG) cho DriverFast, SafeScore và Phát hiện gian lận** nếu dùng ở EU: hạn **2027-09**, trước mốc 2/12/2027 cho hệ thống thuộc Phụ lục III.
- Khung quản lý dùng để tổ chức việc tuân thủ: **NIST AI RMF 1.0** làm khung việc hằng ngày: Govern (chính sách AI, Hội đồng AI phê duyệt hệ thống rủi ro cao, đào tạo), Map (danh mục AI và người bị ảnh hưởng), Measure (kiểm định thiên lệch DriverFast, red-team Chatbot), Manage (huấn luyện lại hay dừng, ứng phó sự cố, kênh khiếu nại). **ISO/IEC 42001:2023** làm hệ thống quản lý AI có thể chứng nhận, vì khách hàng EU (hãng taxi Berlin) cần bằng chứng bên thứ ba và hệ thống quản lý chất lượng (EU-QMS) có thể xây trên nền ISO/IEC 42001. Lý do chọn: NIST miễn phí, dễ chia việc theo 4 chức năng; ISO/IEC 42001 cho chứng nhận để chứng minh với đối tác và cơ quan quản lý ở cả hai thị trường.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>
