---
type: ip
tags: [documentation]
status: canceled
created-date: 2026-04-08
updated-date: 2026-12-08
author: neo
---

> **Hủy — Đã hấp thụ bởi Asimov & PO Daily (2026-12-08, Anderson duyệt):** Nhu cầu truy vết tiến độ phát triển hàng ngày đã được giải quyết bằng `asimov-platform` (daily reports / commit digest) kết hợp Daily Report trên Google Sheet (`po-internal-daily`) và Asimov spec/archive.

# Cải tiến 6 (IP-006): Xây dựng nhật ký dự án (Functional Diary)

*   **Mục tiêu:** 100% nhân sự có functional diary cho từng tính năng được phát triển, và được cập nhật mỗi khi tính năng đó được phát triển.
*   **Lý do (Tại sao):** Việc lưu vết quá trình phát triển là công cụ quan trọng để phân tích hiệu suất, phát hiện vấn đề sớm và báo cáo khi cần thiết. Mỗi Functional Requirement (FR) trong PRD sẽ có một file nhật ký riêng biệt để theo dõi tiến độ và quá trình phát triển.
*   **Key Results (Kết quả cần đạt):**
    *   *Kết quả 1:* Có được diary template và rules chuẩn cho việc ghi chép nhật ký phát triển tính năng.
    *   *Kết quả 2:* Phổ biến thành công cho anh em và mọi người sẵn lòng đón nhận, áp dụng tần suất hằng ngày.
    *   *Kết quả 3:* Tích hợp thành công vào AI rules để tự động nhắc nhở và hỗ trợ việc ghi chép.
    *   *Kết quả 4:* Thiết lập cơ chế kiểm tra và điều tra nguyên nhân khi thiếu functional diary.
*   **Plans (Kế hoạch hành động):**
    1.  **Viết rules và template:**
        *   Thiết kế template nhật ký cho từng FR với format chuẩn (ngày tháng, tiến độ, vấn đề, giải pháp).
        *   Xây dựng rules cho AI để tự động nhắc nhở và hỗ trợ việc ghi chép.
    2.  **Tổ chức phổ biến cho anh em:**
        *   Hướng dẫn team về cách sử dụng functional diary.
        *   Demo cách tích hợp với workflow hiện tại.
    3.  **Tích hợp vào AI workflow:**
        *   Đưa rules vào hệ thống AI để tự động nhắc nhở khi bắt đầu phát triển FR mới.
        *   Tạo cơ chế tự động tạo file diary cho FR mới.
    4.  **Thiết lập cơ chế kiểm tra:**
        *   Xây dựng quy trình review định kỳ functional diary.
        *   Thiết lập alert khi phát hiện thiếu diary hoặc cập nhật không đầy đủ.
*   **Status:** `Đã huỷ`
*   **Ngày đóng:** `2026-12-08`
*   **Thực tế (Ghi chú/Dấu vết):**
    *   2026-12-08: Đóng IP do nhu cầu lưu vết phát triển đã được hấp thụ vào `asimov-platform` (daily reports, commit digest) và quy trình `po-internal-daily`.

---

## 📚 Lessons Learned

**Trường hợp:** Huỷ *(Đã hấp thụ bởi giải pháp tốt hơn)*
**Ngày đóng:** 2026-12-08

### ❌ Lý do huỷ
- Bắt từng dev viết tay một file nhật ký riêng cho mỗi FR tốn quá nhiều công ghi chép nên khó duy trì.
- Phần lưu vết tiến độ đã có trong `asimov-platform` (daily reports, commit digest, meetings), kết hợp Daily Report trên Google Sheet (`po-internal-daily`) và `asimov-archive`.

### 📝 Ghi chú
- Không cần IP thay thế.
