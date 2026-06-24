# BÁO CÁO THỰC HÀNH KỸ THUẬT CHAIN-OF-THOUGHT PROMPTING

## 1. Tầm quan trọng của thứ tự tính toán trong hệ thống tài chính

### 1.1 Giới thiệu

Trong các hệ thống thương mại điện tử, kế toán và tài chính, thứ tự thực hiện các phép tính là yếu tố cực kỳ quan trọng vì các quy tắc nghiệp vụ thường có sự phụ thuộc lẫn nhau.

Nếu xử lý sai thứ tự:

* Giảm giá có thể được áp dụng sai.
* Thuế VAT có thể bị tính không chính xác.
* Điều kiện áp dụng Coupon có thể bị vi phạm.
* Hệ thống có thể thất thoát doanh thu.
* Khách hàng có thể được hưởng lợi không đúng chính sách.

Do đó việc xác định đúng thứ tự xử lý là yêu cầu bắt buộc khi thiết kế Checkout Engine và Promotion Engine.

### 1.2 Ví dụ minh họa

Giả sử:

* Giá trị đơn hàng: 1.000.000 VNĐ
* Coupon: 100.000 VNĐ
* VAT: 10%

#### Trường hợp 1: Tính VAT trước Coupon

```text
VAT = 1.000.000 × 10%
    = 100.000

Tổng tiền:
    = 1.100.000

Sau đó trừ Coupon:
    = 1.000.000
```

#### Trường hợp 2: Trừ Coupon trước VAT

```text
1.000.000 - 100.000
= 900.000

VAT:
900.000 × 10%
= 90.000

Tổng tiền:
= 990.000
```

#### Sai lệch

```text
1.000.000 - 990.000
= 10.000 VNĐ
```

Nếu hệ thống xử lý:

```text
1.000.000 đơn hàng/ngày
```

thì sai lệch có thể lên tới:

```text
10.000 × 1.000.000
= 10.000.000.000 VNĐ/ngày
```

Từ ví dụ trên có thể thấy việc xác định đúng thứ tự tính toán có ý nghĩa rất lớn đối với độ chính xác tài chính của hệ thống.

---

# 2. Prompt Chain-of-Thought được sử dụng

## 2.1 Mục đích

Prompt được thiết kế nhằm buộc AI thực hiện suy luận từng bước trước khi đưa ra lời giải cuối cùng.

Thay vì trả lời trực tiếp, AI phải:

1. Liệt kê quy tắc nghiệp vụ.
2. Phân tích quan hệ phụ thuộc.
3. Xác định thứ tự xử lý.
4. Giải thích nguyên nhân.
5. Chứng minh hậu quả nếu thay đổi thứ tự.
6. Xây dựng công thức tính.
7. Dry-run từng bước.
8. Tự kiểm tra kết quả.
9. Kiểm tra các trường hợp biên.
10. Thiết kế thuật toán tổng quát.
11. Thiết kế kiến trúc Production.
12. Sinh mã nguồn Java hoàn chỉnh.

Đây là một ví dụ điển hình của kỹ thuật **Chain-of-Thought Prompting (CoT)** vì mô hình được yêu cầu thực hiện quá trình suy luận theo chuỗi các bước logic trước khi đưa ra đáp án cuối cùng.

## 2.2 Nội dung Prompt

> Dán nguyên Prompt đã sử dụng vào đây.

---

# 3. Minh chứng chạy thực tế

## 3.1 Phân tích quy tắc nghiệp vụ

```text
1. Product Discount áp dụng trực tiếp trên từng sản phẩm.

2. Coupon Discount chỉ được áp dụng nếu tổng tiền
   sau Product Discount đạt điều kiện tối thiểu.

3. Coupon không được làm tổng tiền âm.

4. Loyalty Discount:
   - Gold: 5%
   - Platinum: 10%

5. VAT:
   - 10%

6. Shipping Fee:
   - ≤ 10km: 30.000
   - > 10km: 30.000 + 5.000 × km vượt ngưỡng

7. Miễn phí vận chuyển nếu:
   Tổng tiền sau tất cả giảm giá nhưng trước VAT
   lớn hơn 1.000.000.
```

---

## 3.2 Phân tích phụ thuộc

```text
Product Discount
        ↓
Coupon Discount
        ↓
Loyalty Discount
        ↓
Shipping Calculation
        ↓
VAT Calculation
        ↓
Final Total
```

---

## 3.3 Dry-run chi tiết

### Product A

```text
Giá:
400.000

Số lượng:
2

Thành tiền:
400.000 × 2
= 800.000

Discount:
800.000 × 10%
= 80.000

Sau giảm:
800.000 - 80.000
= 720.000
```

### Product B

```text
Giá:
300.000

Số lượng:
1

Discount:
0%

Sau giảm:
300.000
```

### Tổng tiền sau Product Discount

```text
720.000 + 300.000
= 1.020.000
```

### Coupon Discount

```text
Coupon:
50.000

1.020.000 - 50.000
= 970.000
```

### Loyalty Discount (Gold)

```text
970.000 × 5%
= 48.500

970.000 - 48.500
= 921.500
```

### Shipping Fee

```text
Khoảng cách:
12km

Vượt ngưỡng:
12 - 10
= 2km

Shipping:
30.000 + (2 × 5.000)

= 40.000
```

### VAT

```text
Base:
921.500 + 40.000

= 961.500

VAT:
961.500 × 10%

= 96.150
```

### Final Total

```text
921.500
+ 40.000
+ 96.150

= 1.057.650
```

---

## 3.4 Kết quả cuối cùng

| Thành phần           | Giá trị (VNĐ) |
| -------------------- | ------------- |
| Sau Product Discount | 1.020.000     |
| Sau Coupon           | 970.000       |
| Sau Loyalty Discount | 921.500       |
| Shipping Fee         | 40.000        |
| VAT                  | 96.150        |
| Final Total          | 1.057.650     |

---

## 3.5 Java Source Code

### OrderCalculator

```java
public class OrderCalculator {
    // Source code được AI sinh ra
}
```

### PromotionStrategy

```java
public interface PromotionStrategy {
    // Source code được AI sinh ra
}
```

### CouponDiscountStrategy

```java
public class CouponDiscountStrategy {
    // Source code được AI sinh ra
}
```

### LoyaltyDiscountStrategy

```java
public class LoyaltyDiscountStrategy {
    // Source code được AI sinh ra
}
```

### ShippingCalculator

```java
public class ShippingCalculator {
    // Source code được AI sinh ra
}
```

### TaxCalculator

```java
public class TaxCalculator {
    // Source code được AI sinh ra
}
```

---

# 4. Kết luận

Qua bài thực hành có thể thấy kỹ thuật Chain-of-Thought Prompting giúp AI:

* Phân tích bài toán có hệ thống.
* Suy luận tuần tự.
* Hạn chế bỏ sót quy tắc nghiệp vụ.
* Dễ kiểm tra và xác minh kết quả.
* Phù hợp với các bài toán tài chính, kế toán và thiết kế phần mềm có độ phức tạp cao.

Đối với hệ thống thương mại điện tử quy mô lớn, việc xác định đúng thứ tự tính toán giữa Product Discount, Coupon Discount, Loyalty Discount, Shipping Fee và VAT là yếu tố quyết định tính chính xác của Checkout Engine.
