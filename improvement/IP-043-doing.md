---
type: improvement-plan
tags: [cyberk-way, operations, quality, dev-routine, dev-test]
status: todo
priority: high
created-date: 2026-12-08
updated-date: 2026-12-08
author: neo
owner: Anderson (CEO)
---

#### Cải tiến 43 (IP-043): Triển khai quy trình Developer tự chạy test

* **Mục tiêu:** Đưa quy trình dev tự chạy manual test trên tab `Testcase` (theo [dev-test-process.md](../../handbook/04-developer/dev-test/dev-test-process.md) và [routine-process.md](../../handbook/04-developer/dev-routine/routine-process.md)) vào áp dụng thật ở các dự án đang chạy. Hoàn thiện và chốt bộ tài liệu trước, sau đó triển khai lần lượt từng bước: tạo testcase, dựng môi trường test, rồi mới đưa vào lịch làm hằng ngày của team.

* **Lý do (Tại sao):**
  * Hai tài liệu [dev-test-process.md](../../handbook/04-developer/dev-test/dev-test-process.md) và [dev-test-handbook.md](../../handbook/04-developer/dev-test/dev-test-handbook.md) hiện vẫn đang ở trạng thái `Nháp`. Cách làm (`CODE → TEST → REPORT`, tự làm `QA UI` kèm ảnh Expected/Actual trong PR, chạy lại theo Milestone và trước release) đã viết rõ trong handbook, nhưng chưa có kế hoạch đưa vào từng dự án.
  * Nhiều dự án hiện tại chưa có sẵn tab `Testcase` đủ case cho các màn hình đang làm, hoặc môi trường dev/staging chưa ổn định để dev thao tác đúng chỗ sẽ DEMO. Nếu yêu cầu áp dụng ngay khi chưa gỡ hai việc này, dev sẽ quay lại test nhanh trên local hoặc đánh `Pass` cho xong chuyện.
  * Tự chạy test và log GitHub Issue sẽ tốn thêm thời gian trong nhịp 1-Day Sprint, nhất là giai đoạn đầu khi dev phải tự viết thêm case cho phần chưa có và chờ QA Tổng (Hương) soát. Nếu không đi từng bước và tính sẵn phần thời gian này vào estimate task, team rất dễ bỏ qua bước test khi sát deadline.

* **Key Results (Kết quả cần đạt):**
  * *Kết quả 1:* Chốt xong bộ tài liệu `dev-test` từ `Nháp` sang `Chính thức`, sửa hết các chỗ lệch với `dev-routine`, `po-internal-daily` và `qa-bugs-logs`, rồi đưa lên `handbook.cyberk.io`.
  * *Kết quả 2:* Kiểm kê xong các dự án đang chạy; mỗi dự án trong phạm vi triển khai đều có tab `Testcase` đúng `TEMPLATE` (có sẵn case cho Milestone đang làm) và môi trường dev/staging chạy được để dev test trước khi DEMO.
  * *Kết quả 3:* Task chỉ chuyển `Done` sau khi dev đã điền `Result`, `Executor`, `Execute date` (và `Bug ID` nếu có lỗi) trên tab `Testcase`; PR có sửa giao diện đính kèm ảnh Expected và Actual. PO kiểm tra ngay trong buổi DEMO sáng và trả về `Doing` nếu thiếu.
  * *Kết quả 4:* Milestone chỉ đóng sau khi chạy lại hết case của Milestone cùng `QA UI` và `QA`; các đợt release/launch có tab `release_*` chạy lại ở D-2/D-1 trước khi PO chốt Go/No-go.

* **Risks (Rủi ro & Biện pháp):**
  * *Rủi ro 1:* Tab `Testcase` ở nhiều dự án còn trống, dev không biết bắt đầu từ đâu hoặc viết case qua loa. -> *Mitigation:* Tách việc tạo bộ test case nền thành một bước riêng trước khi bắt dev chạy theo quy trình. Với phần mới phát sinh chưa có case, dev viết theo mẫu và nhắn QA Tổng (Hương) soát trong vòng 24 giờ.
  * *Rủi ro 2:* Môi trường dev/staging lỗi hoặc thiếu tài khoản, ví test, SMTP nên dev chỉ chạy được trên local. -> *Mitigation:* Tech Lead từng dự án rà và dựng xong môi trường test trước khi áp quy trình cho dự án đó. Nếu phát sinh lỗi môi trường khi đang làm, dev ghi `Blocked` kèm lý do vào cột `Note` và chuyển task sang `Pending`.
  * *Rủi ro 3:* Dev sợ trễ nhịp 1-Day Sprint nên chỉ thử một luồng chính rồi điền `Pass`. -> *Mitigation:* Tính sẵn thời gian test và điền kết quả vào estimate của task (giữ task gọn dưới 4 tiếng như `dev-routine`). QA kiểm tra ngẫu nhiên trên các case dev đã báo `Pass`.
  * *Rủi ro 4:* Dev tự sửa lỗi nhỏ trong 5–10 phút rồi không tạo GitHub Issue nên mất dấu vết `Bug ID`. -> *Mitigation:* Vẫn mở issue theo `qa-bugs-logs-process.md`, ghi `Fixes #<issue>` trong PR và điền số issue vào cột `Bug ID` để QA biết chỗ nào từng hỏng.
  * *Rủi ro 5:* Làm dồn nhiều việc cùng lúc (vừa sửa tài liệu, vừa viết case, vừa ép chạy trên mọi dự án) khiến team ngợp và làm đối phó. -> *Mitigation:* Chốt tài liệu trước, rồi tách từng bước thực thi nhỏ trong giai đoạn lập kế hoạch (`ip-planning`).

* **Liên kết:**
  * **Chiến lược:** [S-001](../strategy/S-001-doing.md)
  * **IP liên quan:** [IP-037](./archived/IP-037-done.md), [IP-031](./archived/IP-031-done.md), [IP-004](./archived/IP-004-canceled.md)
  * **Handbook:** [dev-routine](../../handbook/04-developer/dev-routine/routine-process.md), [dev-test](../../handbook/04-developer/dev-test/dev-test-process.md), [po-internal-daily](../../handbook/05-product-owner/po-internal-daily/internal-daily-process.md), [qa-bugs-logs](../../handbook/06-qa/qa-bugs-logs/qa-bugs-logs-process.md), [qa-ai-testing](../../handbook/06-qa/qa-ai-testing/qa-ai-testing-process.md)

* **Status:** `Chưa bắt đầu`
* **Thực tế (Ghi chú/Dấu vết):**
  * 2026-12-08: Khởi tạo IP-043. Chốt thứ tự làm: hoàn thiện tài liệu trước; các bước thực thi (tạo testcase, dựng môi trường test, áp dụng từng dự án) sẽ lập kế hoạch chi tiết ở bước `ip-planning`.

---
