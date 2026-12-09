# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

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

- **Thị trường và phạm vi:** CaseCo đang hoạt động tại Việt Nam và dự kiến mở dịch vụ tại Ba Lan. Luật AI Việt Nam 134/2025/QH15 áp dụng cho hoạt động AI tại Việt Nam; EU AI Act áp dụng cho hệ thống được đưa ra thị trường hoặc sử dụng tại EU, kể cả khi provider ở ngoài EU. Danh mục tham khảo hiện có 7 hệ thống AI.
- **Số hệ thống rủi ro cao:** trong 7 hệ thống của danh mục, EU có 3 hệ thống rủi ro cao theo giả định của nhóm: A05 Phát hiện cuốc xe gian lận, A08 SafeScore và A10 DriverFast. Việt Nam có 0 hệ thống rủi ro cao trong danh mục này: các hoạt động tuyển dụng/quản lý lao động không nằm trong QĐ 33/2026; A01, A03 và A11 cũng không khớp với một mục trong danh mục. A05, A08 và A10 vì vậy khác nhau giữa hai khung. A06 được xếp minh bạch theo EU và trung bình tại Việt Nam, không tính là rủi ro cao.
- **Phân loại và phê duyệt:** owner nghiệp vụ của từng hệ thống lập hồ sơ và đề xuất phân loại trước khi đưa vào dùng; Pháp chế rà căn cứ và phạm vi thị trường; Hội đồng Quản trị AI do COO chủ trì ký hồ sơ và phê duyệt đưa hệ thống rủi ro cao vào hoạt động. IT/Data Engineering chỉ là custodian kỹ thuật, không làm owner tuân thủ.
- **Ba ưu tiên và hạn nội bộ:** (1) hoàn thiện quản trị rủi ro, dữ liệu, giám sát của con người, đánh giá sự phù hợp và đăng ký EU cho A05/A08/A10 trước **2/12/2027**; (2) lập hồ sơ phân loại và thông báo hệ thống trung bình A06 qua Cổng một cửa Việt Nam trước khi vận hành, mục tiêu **12/2026**; (3) công bố chatbot và rà nhãn video quảng cáo tổng hợp đối với thị trường EU theo Điều 50; các nghĩa vụ minh bạch đã áp dụng, mục tiêu hoàn tất khắc phục ngay trong **12/2026**. Hai mốc 12/2026 là hạn quản trị nội bộ, không phải thời hạn luật định.
- **Khung quản lý:** dùng NIST AI RMF để tổ chức công việc theo Govern, Map, Measure, Manage; dùng ISO/IEC 42001 để duy trì hệ thống quản lý, vai trò, hồ sơ và cải tiến liên tục. ISO/IEC 23894 hỗ trợ quản lý rủi ro AI; ISO/IEC 42005 hỗ trợ đánh giá tác động. Các khung này hỗ trợ thực thi, không thay thế phân loại theo luật.
- **Giả định cần Pháp chế xác nhận:** A05/A08/A10 được đối chiếu với các thẻ U06/U02/U01; kết luận EU rủi ro cao phụ thuộc việc tài xế thuộc phạm vi quan hệ làm việc tại Ba Lan. A01/A03 chỉ dùng tại Việt Nam theo giả định capstone. FaceCheck là xác minh 1:1, không phải nhận dạng sinh trắc từ xa; nghĩa vụ bảo vệ dữ liệu cá nhân vẫn áp dụng.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>
