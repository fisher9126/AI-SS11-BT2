# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

**Sinh viên:** Nguyen Quang Huy
**Mã sinh viên:** PTIT022

---

## 1. Phân tích lỗ hổng của prompt thô sơ

Prompt cũ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*

Các lỗ hổng chính:

- **Thiếu Vai trò (Role):** Không định vị AI là chuyên gia trong lĩnh vực nào → AI trả lời ở mức phổ thông, không có góc nhìn của một Senior Developer hiểu nghiệp vụ.
- **Thiếu Ngữ cảnh nghiệp vụ (Context):** Không cho AI biết đây là hàm tính chiết khấu, không giải thích ý nghĩa các biến `a`, `b`, `c` → AI chỉ đoán mò theo cú pháp, kết quả chung chung, không khớp ngôn ngữ nghiệp vụ của dự án (không biết `b=1` là Silver, `b=2` là Gold, `c` là voucher freeship).
- **Thiếu Ràng buộc (Constraints):** Không yêu cầu chuẩn Javadoc, không yêu cầu comment inline cho dòng phức tạp, không yêu cầu map biến → AI thêm comment tùy ý, thiếu tính hệ thống.
- **Thiếu Định dạng đầu ra (Output format):** Không nêu rõ muốn nhận Javadoc + comment inline trong code block → khó tái sử dụng.
- **Hệ quả:** Kết quả mơ hồ, không phản ánh đúng nghiệp vụ chiết khấu, đội ngũ vẫn không dám chỉnh sửa code vì lời giải thích không đáng tin cậy.

---

## 2. Prompt tối ưu (áp dụng đủ 5 thành phần)

```text
Vai trò: Bạn là một Senior Java Developer chuyên bảo trì hệ thống thương mại điện tử,
có kinh nghiệm đọc hiểu và tài liệu hóa code legacy (code cũ không có comment).

Mục tiêu: Dịch ngược logic của hàm cD (hàm tính chiết khấu) được viết bởi một developer
đã nghỉ việc, giải thích rõ nghiệp vụ và bổ sung tài liệu để đội ngũ hiện tại có thể
bảo trì an toàn mà không gây regression bug.

Ngữ cảnh: Đây là hàm tính chiết khấu trong hệ thống E-commerce. Các biến được đặt tên
vô nghĩa với ý nghĩa nghiệp vụ như sau:
- b = 1 → khách hàng hạng Silver
- b = 2 → khách hàng hạng Gold
- c → khách hàng có áp dụng voucher freeship (miễn phí vận chuyển)

Ràng buộc:
1. KHÔNG được thay đổi logic hay hành vi của code gốc (chỉ thêm tài liệu).
2. Sinh Javadoc chuẩn cho hàm (mô tả chức năng, @param cho từng tham số theo đúng
   ý nghĩa nghiệp vụ ở trên, @return).
3. Thêm comment inline (// ...) giải thích cho các dòng logic phức tạp hoặc các nhánh
   điều kiện tính chiết khấu.
4. Diễn giải theo đúng ngôn ngữ nghiệp vụ (Silver/Gold/voucher freeship), không dùng
   thuật ngữ chung chung như "biến b", "biến c".

Định dạng: Trả về toàn bộ mã nguồn Java hoàn chỉnh trong MỘT code block duy nhất, đã
kèm Javadoc phía trên hàm và comment inline bên trong. Bên dưới code block, thêm một
đoạn giải thích ngắn gọn bằng tiếng Việt về nghiệp vụ của hàm.

Đoạn code cần xử lý:
[Dán đoạn code hàm cD vào đây]
```

---

## 3. Kết quả AI sinh ra (chạy thử với Gemini)

Giả định hàm gốc `cD` nhận vào tổng tiền đơn hàng, hạng khách hàng và cờ voucher freeship:

```java
/**
 * Tính toán số tiền chiết khấu cuối cùng cho một đơn hàng dựa trên hạng khách hàng
 * và điều kiện áp dụng voucher miễn phí vận chuyển (freeship).
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *   <li>Khách hàng hạng Silver (b = 1): giảm 5% giá trị đơn hàng.</li>
 *   <li>Khách hàng hạng Gold (b = 2): giảm 10% giá trị đơn hàng.</li>
 *   <li>Nếu có áp dụng voucher freeship (c = true): giảm thêm 15.000đ phí vận chuyển.</li>
 * </ul>
 *
 * @param a Tổng giá trị đơn hàng gốc (đơn vị: VND) trước khi chiết khấu.
 * @param b Hạng khách hàng: 1 = Silver, 2 = Gold.
 * @param c Cờ áp dụng voucher freeship: true = được miễn phí vận chuyển.
 * @return Số tiền khách hàng phải thanh toán sau khi đã áp dụng chiết khấu.
 */
public double cD(double a, int b, boolean c) {
    double d = a; // d: số tiền sau chiết khấu, khởi tạo bằng tổng đơn hàng gốc

    // Áp dụng chiết khấu theo hạng khách hàng
    if (b == 1) {
        d = a * 0.95; // Silver: giảm 5%
    } else if (b == 2) {
        d = a * 0.90; // Gold: giảm 10%
    }

    // Nếu khách có voucher freeship, trừ thêm phí vận chuyển cố định 15.000đ
    if (c) {
        d = d - 15000; // Giảm phí ship cho khách dùng voucher freeship
    }

    return d; // Trả về số tiền cuối cùng khách phải trả
}
```

**Giải thích nghiệp vụ:** Hàm `cD` (viết tắt của *calculateDiscount*) tính số tiền cuối cùng khách phải trả. Đầu tiên xác định mức giảm theo hạng thành viên: Silver được giảm 5%, Gold được giảm 10%. Sau đó, nếu khách hàng có áp dụng voucher freeship thì trừ thêm 15.000đ phí vận chuyển. Kết quả trả về là số tiền thanh toán cuối cùng sau tất cả các bước chiết khấu.

---

## Kết luận

Prompt tối ưu bổ sung đầy đủ Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng, đặc biệt là phần **map biến sang ngôn ngữ nghiệp vụ** (Silver/Gold/voucher freeship). Nhờ đó AI không còn giải thích chung chung mà sinh ra Javadoc chuẩn và comment inline khớp đúng nghiệp vụ dự án, giúp đội ngũ tự tin bảo trì code mà không sợ gây regression bug.
