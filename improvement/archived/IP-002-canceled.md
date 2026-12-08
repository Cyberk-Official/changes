---
type: ip
tags: [documentation]
status: canceled
created-date: 2026-04-08
updated-date: 2026-12-08
author: neo
---

> **Hủy — Đã hấp thụ bởi Asimov (2026-12-08, Anderson duyệt):** Toàn bộ bài toán viết và quản lý BRD chuẩn hóa đã được hấp thụ trực tiếp vào quy trình `asimov-brd` và cấu trúc `docs/brd/` trong hệ sinh thái Asimov.

# Cải tiến 2 (IP-002): Bổ sung tài liệu BRD cho các Key Features

*   **Mục tiêu:** Đảm bảo 100% các `key features` (xem định nghĩa ở Phụ lục) trong tất cả dự án đều có tài liệu Business Requirements Document (BRD) chi tiết.
*   **Lý do (Tại sao):** BRD giúp làm rõ yêu cầu nghiệp vụ phía sau một tính năng, đảm bảo team kỹ thuật hiểu đúng "linh hồn" của yêu cầu, không chỉ là các chức năng bề mặt. Điều này đặc biệt quan trọng cho các tính năng chủ chốt, giúp chúng được phát triển đúng hướng và mang lại giá trị cao nhất.
*   **Key Results (Kết quả cần đạt):**
    *   *Kết quả 1:* Mẫu BRD chuẩn được ban hành (hoặc tái xác nhận).
    *   *Kết quả 2:* Tất cả các dự án hiện tại đã xác định được danh sách `key features` của mình.
    *   *Kết quả 3:* 100% các `key features` đã được xác định có BRD tương ứng.
*   **Plans (Kế hoạch hành động):**
    1.  Tổ chức một buổi họp với các PM/lead để thống nhất định nghĩa và cách xác định `key features`.
    2.  Yêu cầu các PM/lead lập danh sách `key features` cho dự án của họ và trình bày để review chéo.
    3.  Phân công và đặt deadline cho việc viết BRD cho các `key features` còn thiếu.
*   **Status:** `Đã huỷ`
*   **Ngày đóng:** `2026-12-08`
*   **Thực tế (Ghi chú/Dấu vết):**
    *   2026-12-08: Đóng IP do đã được hấp thụ hoàn toàn vào `asimov-brd` (`docs/brd/`) và quy trình PO Feature Request (`handbook/05-product-owner/po-feature-request/`).

---

## 📚 Lessons Learned

**Trường hợp:** Huỷ *(Đã hấp thụ bởi giải pháp tốt hơn)*
**Ngày đóng:** 2026-12-08

### ❌ Lý do huỷ
- Kế hoạch cũ dựa trên họp thủ công và viết tay từng file BRD chưa từng chạy từ lúc chuyển sang `pending/`.
- Việc viết và theo dõi BRD đã chuyển sang `asimov-brd` (`docs/brd/`) cùng quy trình `po-feature-request`.

### 📝 Ghi chú
- Thay vì ép viết tay bằng mẫu rời, chuyển sang dùng skill `asimov-brd` làm việc cùng AI Agent.
- Không cần IP thay thế.
