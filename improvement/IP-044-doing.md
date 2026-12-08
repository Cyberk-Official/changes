---
type: improvement-plan
tags: [cyberk-way, qa, ai-testing, automation, staging]
status: todo
priority: high
created-date: 2026-12-08
updated-date: 2026-12-08
author: neo
owner: Anderson (CEO)
---

#### Cải tiến 44 (IP-044): Triển khai quy trình Automation Test bằng AI trên server local chung

* **Mục tiêu:** Thiết kế luồng công việc cho một server local chung của công ty để AI tự động kéo bản code mới nhất (Staging) của các dự án về chạy test liên tục. Hệ thống tự tạo dữ liệu và tài khoản test, chạy ngầm, gửi báo cáo hằng ngày vào kênh nội bộ dự án khách hàng (gắn nhãn rõ là output của AI), và tự log bug kèm cảnh báo ngay khi bắt được lỗi Critical.

* **Lý do (Tại sao):**
  * Quy trình [qa-ai-testing-process.md](../../handbook/06-qa/qa-ai-testing/qa-ai-testing-process.md) hiện vẫn cần QA chuẩn bị môi trường, mở trình duyệt, theo dõi từng đợt chạy rồi mới viết báo cáo. Cách làm này chỉ chạy được theo đợt trước release, không theo kịp nhịp đổi code hằng ngày của các dự án.
  * Khi code Staging thay đổi liên tục mà không chạy test mỗi ngày, lỗi hồi quy hoặc lỗi nghiêm trọng (Critical) thường chỉ lộ ra lúc gần release hoặc khi khách tự vào dùng thử.
  * Bên Huy đã có nghiên cứu về Automation Test bằng AI (chưa đẩy tài liệu lên workspace; sẽ bổ sung sau). Cần một IP riêng để chốt luồng vận hành chung, tách rõ vai trò với [IP-043](./IP-043-doing.md) (dev tự chạy manual test theo từng task) và đưa nghiên cứu của Huy vào áp dụng.

* **Luồng công việc mục tiêu:**
  1. Server local chung của công ty liên tục kéo phiên bản code Staging mới nhất của từng dự án về môi trường riêng trên server.
  2. AI tự tạo dữ liệu test và tài khoản test cần thiết, sau đó chạy bộ kiểm thử âm thầm trên nền.
  3. Khi bắt được lỗi Critical (P0/P1), hệ thống tự tạo ticket trên GitHub theo [qa-bugs-logs-process.md](../../handbook/06-qa/qa-bugs-logs/qa-bugs-logs-process.md) và gửi cảnh báo ngay vào nhóm dự án, không chờ tới cuối ngày.
  4. Cuối ngày (mỗi ngày 1 lần), hệ thống tự viết báo cáo kết quả chạy test, gắn nhãn rõ là output của AI, và gửi vào kênh nội bộ của dự án phục vụ khách hàng đó.

* **Key Results (Kết quả cần đạt):**
  * *Kết quả 1:* Thu thập xong phần nghiên cứu từ Huy và chốt xong tài liệu thiết kế luồng công việc (kiến trúc server local chung, cách lấy code Staging, cách sinh data/account, tiêu chí báo lỗi Critical, mẫu báo cáo gắn nhãn AI).
  * *Kết quả 2:* Dựng xong server local chung chạy độc lập được cho ít nhất 1 dự án thí điểm (chọn dự án cụ thể sau khi nhận tài liệu từ Huy): tự kéo code Staging, tự tạo data/account và chạy test không cần người bấm tay.
  * *Kết quả 3:* Luồng báo lỗi và báo cáo chạy thật trên dự án thí điểm: gặp lỗi Critical thì tự mở GitHub Issue và báo ngay; mỗi ngày gửi đủ 1 báo cáo có gắn nhãn output của AI vào kênh nội bộ dự án.
  * *Kết quả 4:* Bổ sung quy trình đã chốt vào `handbook/06-qa/` (nối tiếp [qa-ai-testing-process.md](../../handbook/06-qa/qa-ai-testing/qa-ai-testing-process.md)) và xác định danh sách các dự án tiếp theo đủ điều kiện đưa lên server chung.

* **Risks (Rủi ro & Biện pháp):**
  * *Rủi ro 1:* Chạy source code và dữ liệu Staging của nhiều khách hàng trên cùng một server local dễ chạm NDA hoặc làm dữ liệu dự án này ảnh hưởng dự án khác. -> *Mitigation:* Tách biệt container, database, biến môi trường và thư mục lưu log/ảnh theo từng dự án; kiểm tra điều khoản NDA của từng khách trước khi đưa dự án lên server chung.
  * *Rủi ro 2:* Giao diện đổi có chủ đích khiến AI báo Fail nhầm (false positive), hoặc tự mở nhiều GitHub Issue trùng nhau cho cùng một lỗi Critical. -> *Mitigation:* Gửi báo cáo vào kênh nội bộ có gắn nhãn output của AI để QA/PO kiểm trước khi chia sẻ ra ngoài; kiểm tra danh sách issue đang mở trước khi tạo ticket mới để tránh spam.
  * *Rủi ro 3:* Ảnh chụp màn hình hoặc log trong báo cáo tự động vô tình lộ OTP, mật khẩu, hoặc thông tin nhạy cảm. -> *Mitigation:* Chỉ dùng tài khoản và dữ liệu giả do hệ thống tự sinh, không dùng dữ liệu thật của khách; lọc bỏ trường nhạy cảm trước khi xuất báo cáo.
  * *Rủi ro 4:* Các dự án có OTP SMS, KYC hoặc ký ví Web3 khiến AI không thể tự tạo tài khoản hay chạy hết luồng. -> *Mitigation:* Ở bản thí điểm đầu tiên, chỉ tự động hoá các luồng không bị chặn bởi xác thực ngoài hoặc dùng cấu hình mock/sandbox trên Staging; phần còn lại giữ bước QA làm tay như trong `qa-ai-testing-process.md`.
  * *Rủi ro 5:* Tài liệu nghiên cứu của Huy chưa có trong repo nên chưa rõ chi phí token, thời gian chạy và giới hạn phần cứng của server local. -> *Mitigation:* Thu thập tài liệu và demo từ Huy làm việc đầu tiên ở bước lập kế hoạch (`ip-planning`), đo thử chi phí và tải máy trên 1 dự án trước khi mở rộng.

* **Liên kết:**
  * **Chiến lược:** [S-004](../strategy/S-004-doing.md) (Agentic AI), [S-001](../strategy/S-001-doing.md) (Solodev — Production & Operations)
  * **IP liên quan:** [IP-043](./IP-043-doing.md) (Developer tự chạy manual test)
  * **Handbook:** [qa-ai-testing-process.md](../../handbook/06-qa/qa-ai-testing/qa-ai-testing-process.md), [qa-bugs-logs-process.md](../../handbook/06-qa/qa-bugs-logs/qa-bugs-logs-process.md), [bug-severity-sla-handbook.md](../../handbook/06-qa/qa-bugs-handling/bug-severity-sla-handbook.md)
  * **Tài liệu nghiên cứu (Huy):** *(chưa có trong workspace — sẽ bổ sung link sau)*

* **Status:** `Chưa bắt đầu`
* **Thực tế (Ghi chú/Dấu vết):**
  * 2026-12-08: Khởi tạo IP-044 theo đề bài của Anderson. Giai đoạn này tập trung thiết kế luồng công việc theo phương án server local chung; chờ bổ sung phần nghiên cứu của Huy trước khi lập kế hoạch chi tiết (`ip-planning`).

---
