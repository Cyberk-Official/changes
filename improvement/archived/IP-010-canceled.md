---
type: ip
tags: [documentation, cyberk-way]
status: canceled
created-date: 2026-04-08
updated-date: 2026-12-08
author: neo
---

> **Hủy — Đã hấp thụ bởi Asimov (2026-12-08, Anderson duyệt):** Quy trình đặt câu hỏi làm rõ yêu cầu trước khi thiết kế kỹ thuật đã được tích hợp trực tiếp vào `asimov-brd` (open questions gửi khách) và `asimov-plan` (discovery & spec).

# Cải tiến 10 (IP-010): Xây dựng bộ câu hỏi làm rõ yêu cầu (Clarification Question Framework) cho PRD

* **Mục tiêu:** Trang bị cho đội ngũ dev lead một công cụ (bộ câu hỏi) chuẩn hóa để phân tích và làm rõ các yêu cầu trong PRD, đảm bảo yêu cầu được hiểu sâu và đầy đủ trước khi bắt đầu thiết kế kỹ thuật.
* **Lý do (Tại sao):** Hiện tại, việc làm rõ yêu cầu phụ thuộc nhiều vào kinh nghiệm cá nhân của từng dev lead, dẫn đến tình trạng thiếu nhất quán. Một số yêu cầu có thể bị bỏ sót hoặc hiểu sai, gây ra lãng phí khi phải làm lại. Một bộ câu hỏi chuẩn sẽ hệ thống hóa quy trình này, nâng cao chất lượng đầu vào cho đội phát triển và giảm thiểu rủi ro.
* **Key Results (Kết quả cần đạt):**
  * *Kết quả 1:* Xây dựng và ban hành thành công "Bộ câu hỏi làm rõ yêu cầu" phiên bản 1.0, bao gồm các hạng mục chính như: functional, non-functional, data, integration, edge cases.
  * *Kết quả 2:* Tổ chức ít nhất 2 buổi workshop để đào tạo và thu thập phản hồi từ các dev lead về bộ câu hỏi.
  * *Kết quả 3:* 100% các PRD cho tính năng mới (từ sau ngày ban hành) đều có một file đính kèm (`.clarification.md`) ghi lại câu trả lời cho bộ câu hỏi này.
  * *Kết quả 4:* Tích hợp bộ câu hỏi vào AI rules để AI có thể gợi ý hoặc tự động hỏi khi review PRD.
* **Plans (Kế hoạch hành động):**
    1. **Nghiên cứu và soạn thảo:**
        * Nghiên cứu các framework câu hỏi phổ biến (5W1H, v.v.) và các hạng mục cần làm rõ cho một yêu cầu phần mềm.
        * Soạn thảo phiên bản nháp của bộ câu hỏi.
    2. **Review và Hoàn thiện:**
        * Tổ chức workshop với các dev lead để review, bổ sung và hoàn thiện bộ câu hỏi.
        * Tạo template cho file `.clarification.md`.
    3. **Ban hành và Đào tạo:**
        * Chính thức ban hành bộ câu hỏi và quy trình áp dụng.
        * Tổ chức buổi đào tạo thứ hai để hướng dẫn cách sử dụng hiệu quả.
    4. **Tích hợp AI:**
        * Xây dựng ruleset cho AI dựa trên bộ câu hỏi.
        * Tích hợp vào workflow review tài liệu của AI.
* **Status:** `Đã huỷ`
* **Ngày đóng:** `2026-12-08`
* **Thực tế (Ghi chú/Dấu vết):**
    * 2026-12-08: Đóng IP do đã được hấp thụ trực tiếp vào `asimov-brd` (soạn câu hỏi mở gửi khách) và `asimov-plan` (discovery trước khi lập spec).

---

## 📚 Lessons Learned

**Trường hợp:** Huỷ *(Đã hấp thụ bởi giải pháp tốt hơn)*
**Ngày đóng:** 2026-12-08

### ❌ Lý do huỷ
- Thay vì giữ một bộ câu hỏi tĩnh kèm file `.clarification.md` và 2 buổi workshop, phần tìm lỗ hổng yêu cầu và soạn câu hỏi gửi khách đã nằm trong `asimov-brd` và `asimov-plan`.

### 📝 Ghi chú
- Không cần IP thay thế.
