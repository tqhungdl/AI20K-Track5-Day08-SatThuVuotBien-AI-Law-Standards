# TEAM · Track 5 · Day 08

- **Tên nhóm** Sát thủ vượt biên
- **Lớp** K5-L3
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi** Không áp dụng (lab không yêu cầu)

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | SonVinUni | Võ Sỹ Thái Sơn | 2A202603623 | Chu trình 1: xếp bậc EU cho E1–E6 (`bac-eu.csv`). Ma trận: U01, U03, U04, U05; ghép và ghi `ma-tran.csv`, chạy `python3 -m labkit`, lấy `ket-qua/ma-tran-nghia-vu.md` |
| 2 | chesschillchill |Nguyễn Tiến Đạt | 2A202603752| Chu trình 2: so sánh hai luật cho S1–S3 (`so-sanh.csv`). Ma trận: U07–U10. Chuẩn bị `TEAM.md`, chốt checklist nộp và đẩy bản chung |
| 3 | anhphongtrng | Trần Nguyễn Anh Phong | 2A202603629 | Chu trình 3: xếp N1–N8 vào NIST AI RMF (`nist.csv`). Ma trận: U02, U06; viết tranh luận hai ca biên (`tranh-luan.md`) |
| 4 | tqhungdl | Trần Quang Hưng | 2A202603767 | Capstone: `danh-muc-ai.csv`, `xep-loai-rui-ro.csv`, mục Ngày 8 của `charter-v0.md`, chạy `python3 -m labkit --capstone`; tổng hợp ghi chép `lab-8.md` |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | SonVinUni | chesschillchill | anhphongtrng |
| Chu trình 2 · Luật AI Việt Nam | chesschillchill | anhphongtrng | SonVinUni |
| Chu trình 3 · NIST AI RMF | anhphongtrng | SonVinUni | chesschillchill |
| Lab 8 | SonVinUni | chesschillchill | anhphongtrng |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @SonVinUni

- Việc đã làm: Xếp bậc và ghi căn cứ cho sáu tình huống EU; hoàn thành các dòng U01, U03, U04, U05 trong ma trận, rồi chạy script kiểm tra phần đã làm và đối chiếu ma trận chung sau khi nhóm ghép.
- Điều học được: Cùng một hệ thống có thể được xếp khác nhau giữa EU và Việt Nam vì phạm vi áp dụng và cách xác định rủi ro khác nhau. Khi ghi nghĩa vụ, cần xác định CaseCo là nhà cung cấp, bên triển khai hay cả hai trước.

### @chesschillchill

- Việc đã làm: Xếp S1–S3 theo cả EU AI Act và Luật Trí tuệ nhân tạo Việt Nam trong `so-sanh.csv`; hoàn thành các dòng U07–U10 của ma trận và ghép vào `ma-tran.csv`; chuẩn bị `TEAM.md` và chạy `python3 -m labkit` để đối chiếu bản nộp chung.
- Điều học được: Phạm vi áp dụng phải xét trước mức rủi ro. PayLater và Robotaxi là rủi ro cao ở Việt Nam vì thuộc danh mục QĐ 33/2026, nhưng EU AI Act không áp dụng vì chỉ dùng ở Việt Nam. Ngược lại, tuyển dụng như DriverFast là rủi ro cao ở EU mà không có trong danh mục của Việt Nam.

### @anhphongtrng

- Việc đã làm: Phân loại N1–N8 theo bốn chức năng của NIST AI RMF và chạy script kiểm tra. Điền hai dòng SafeScore (U02) và Phát hiện gian lận (U06) trong ma trận nghĩa vụ, rồi viết lập luận hai phía và câu hỏi cho Pháp chế cho từng ca.
- Điều học được: Khi xếp rủi ro, cần xem điểm số được dùng để quyết định điều gì. Với U06, việc tự động khóa tài khoản và giữ tiền trước khi có người xem xét là căn cứ quan trọng để đánh giá tác động đến điều kiện làm việc của tài xế theo EU AI Act.

### @tqhungdl

- Việc đã làm: Phụ trách capstone Ngày 8: hoàn thiện bảng xếp loại rủi ro và mục tuân thủ AI trong Charter; tổng hợp các kết luận từ ma trận vào `lab-8.md`, rồi rà lại những giả định cần Pháp chế xác nhận.
- Điều học được: EU AI Act có thể xếp hoạt động tuyển dụng hoặc quản lý tài xế vào rủi ro cao, trong khi danh mục rủi ro cao của Việt Nam tập trung vào các lĩnh vực được liệt kê. Với trường hợp phụ thuộc quan hệ lao động hoặc cách dùng thực tế, cần ghi rõ giả định và chuyển câu hỏi cho Pháp chế thay vì khẳng định tuyệt đối.
