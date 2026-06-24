# SS06_HW02_DoKhacQuyen_PTIT207

## BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

### 1. Giải thích tầm quan trọng của thứ tự ưu tiên tính toán

Trong các nghiệp vụ kế toán và tài chính, thứ tự thực hiện các bước tính toán là yếu tố quyết định độ chính xác và tính hợp lệ của kết quả. Nếu áp dụng sai thứ tự chiết khấu, coupon hoặc thuế, kết quả sẽ bị sai lệch, gây thiệt hại doanh thu, vi phạm chính sách khuyến mãi hoặc tính thuế sai. Vì vậy, cần một prompt CoT để AI lý giải từng bước, đảm bảo quy trình tính đơn hàng phù hợp với nghiệp vụ và tránh việc mất tiền do tính toán nhầm.

### 2. Prompt CoT thiết kế gửi cho AI

```
Bạn là chuyên gia tài chính và kỹ sư giải pháp thương mại điện tử. Hãy giải bài toán tính tổng tiền đơn hàng cho hệ thống SpeedyCart bằng cách sử dụng kỹ thuật Chain-of-thought (CoT) để suy luận rõ từng bước.

1. Phân tích và xác định thứ tự thực hiện đúng của các quy tắc tính toán dưới đây:
   - Tính tổng tiền gốc của các mặt hàng trong giỏ hàng.
   - Áp dụng Giảm giá sản phẩm (Product Discount) cho từng sản phẩm nếu có.
   - Áp dụng Mã giảm giá (Coupon Code): giảm 10% tổng đơn nhưng tối đa 100,000 VND, chỉ áp dụng nếu tổng giá gốc sau giảm giá sản phẩm >= 500,000 VND.
   - Áp dụng Chiết khấu thành viên (Loyalty Discount): Gold giảm 5%, Platinum giảm 10% trên tổng tiền đã trừ coupon.
   - Cộng Thuế VAT 10% trên tổng tiền sau khi đã trừ tất cả các chiết khấu trên.
   - Cộng Phí vận chuyển: 30,000 VND cho khoảng cách dưới 10km, mỗi km tiếp theo cộng 5,000 VND, miễn phí nếu tổng tiền sau chiết khấu và trước thuế > 1,000,000 VND.

2. Liệt kê công thức tính toán chi tiết cho từng bước; giải thích tại sao thứ tự này là hợp lý.

3. Thực hiện dry-run bằng tay với ca kiểm thử cụ thể: giỏ hàng có 2 sản phẩm A (400,000 VND/sản phẩm, giảm trực tiếp 10%) và 1 sản phẩm B (300,000 VND, không giảm); khách hàng có coupon giảm 50,000 VND (đơn hàng tối thiểu 500,000 VND); khách hàng hạng Gold (giảm 5%); khoảng cách giao hàng 12km.

4. Dựa trên phân tích, viết class Java `OrderCalculator` với phương thức `calculateTotal(Order order)` sử dụng `BigDecimal` để tính toán tiền tệ chính xác.

5. Output phải bao gồm:
   - Giải thích về tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính.
   - Prompt CoT đầy đủ.
   - Các bước phân tích logic.
   - Phép tính dry-run chi tiết.
   - Class Java `OrderCalculator` hoàn chỉnh.
```

### 3. Minh chứng chạy thực tế

Dưới đây là toàn bộ log phản hồi giả định từ AI, gồm phần phân tích logic, các phép tính dry-run chi tiết và class Java `OrderCalculator`.

---

**AI Response log:**

1. Tầm quan trọng thứ tự tính toán

Thứ tự tính toán trong nghiệp vụ thanh toán là then chốt vì mỗi bước ảnh hưởng lên giá trị của bước tiếp theo. Nếu áp dụng thuế trước chiết khấu hoặc coupon trước giảm giá sản phẩm, kết quả cuối cùng sẽ sai, gây thất thoát tài chính hoặc tính thuế không chính xác.

2. Phân tích bước và thứ tự đúng

- Bước 1: Tính tổng tiền gốc của giỏ hàng.
- Bước 2: Áp dụng giảm giá sản phẩm cho từng sản phẩm.
- Bước 3: Tính tổng sau giảm giá sản phẩm.
- Bước 4: Áp dụng coupon code lên tổng sau giảm giá sản phẩm nếu điều kiện >= 500,000 VND; coupon giảm 10% nhưng tối đa 100,000 VND.
- Bước 5: Áp dụng chiết khấu thành viên trên giá trị đã trừ coupon.
- Bước 6: Tính phí vận chuyển dựa trên khoảng cách sau khi đã áp dụng tất cả chiết khấu nhưng trước thuế, với điều kiện miễn phí nếu giá > 1,000,000 VND.
- Bước 7: Tính thuế VAT 10% trên tổng tiền sau tất cả chiết khấu và trước khi cộng phí vận chuyển.
- Bước 8: Tổng hợp tiền cuối cùng = giá sau chiết khấu + thuế VAT + phí vận chuyển.

Giải thích:

- Giảm giá sản phẩm phải áp dụng trước để xác định chính xác giá cơ sở cho coupon và chiết khấu thành viên.
- Coupon áp dụng trước chiết khấu thành viên vì quy định chiết khấu thành viên tính trên tổng sau coupon.
- Thuế phải áp dụng sau tất cả chiết khấu để tính VAT trên số tiền thực tế khách hàng phải trả.
- Phí vận chuyển dựa trên giá trị sau chiết khấu nhưng trước thuế, vì chính sách miễn phí thường xét trước khi cộng thuế.

3. Công thức chi tiết

- `totalBase = sum(quantity_i * unitPrice_i)`
- `discountedProductPrice_i = unitPrice_i * (1 - productDiscountRate_i)`
- `totalAfterProductDiscount = sum(quantity_i * discountedProductPrice_i)`
- `couponAmount = min(totalAfterProductDiscount * 10%, 100000)` nếu `totalAfterProductDiscount >= 500000`, ngược lại `couponAmount = 0`
- `afterCoupon = totalAfterProductDiscount - couponAmount`
- `loyaltyRate = 0.05 nếu Gold; 0.10 nếu Platinum; 0 nếu khác`
- `loyaltyAmount = afterCoupon * loyaltyRate`
- `afterLoyalty = afterCoupon - loyaltyAmount`
- `shippingFee = 0 nếu afterLoyalty > 1000000; ngược lại 30000 + max(0, distance - 10) * 5000`
- `vatAmount = afterLoyalty * 10%`
- `finalTotal = afterLoyalty + vatAmount + shippingFee`

4. Dry-run với dữ liệu cụ thể

- Sản phẩm A: giá gốc 400,000 VND, giảm 10%, số lượng 2.
- Sản phẩm B: giá gốc 300,000 VND, không giảm, số lượng 1.
- Coupon: giảm 10% nhưng tối đa 100,000 VND, điều kiện tổng sau giảm sản phẩm >= 500,000 VND.
- Loyalty: Gold giảm 5%.
- Khoảng cách: 12km.

Bước 1: Tổng tiền gốc:

- A: 2 \* 400,000 = 800,000 VND
- B: 1 \* 300,000 = 300,000 VND
- `totalBase = 1,100,000 VND`

Bước 2: Áp dụng giảm giá sản phẩm:

- A giảm 10%: giá sau giảm mỗi chiếc = 400,000 \* 0.90 = 360,000 VND
- A tổng = 2 \* 360,000 = 720,000 VND
- B không giảm = 300,000 VND
- `totalAfterProductDiscount = 720,000 + 300,000 = 1,020,000 VND`

Bước 3: Áp dụng coupon:

- Coupon 10% của 1,020,000 = 102,000 VND nhưng tối đa 100,000 VND
- `couponAmount = 100,000 VND`
- `afterCoupon = 1,020,000 - 100,000 = 920,000 VND`

Bước 4: Áp dụng chiết khấu thành viên Gold 5%:

- `loyaltyAmount = 920,000 * 0.05 = 46,000 VND`
- `afterLoyalty = 920,000 - 46,000 = 874,000 VND`

Bước 5: Tính phí vận chuyển:

- Giá sau chiết khấu và trước thuế = 874,000 VND
- Vì nhỏ hơn 1,000,000 VND, phí vận chuyển = 30,000 + (12 - 10) \* 5,000 = 40,000 VND

Bước 6: Tính thuế VAT 10%:

- `vatAmount = 874,000 * 0.10 = 87,400 VND`

Bước 7: Tổng tiền cuối cùng:

- `finalTotal = 874,000 + 87,400 + 40,000 = 1,001,400 VND`

5. Class Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    private static final BigDecimal PERCENT_10 = new BigDecimal("0.10");
    private static final BigDecimal PERCENT_05 = new BigDecimal("0.05");
    private static final BigDecimal MAX_COUPON = new BigDecimal("100000");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_KM_FEE = new BigDecimal("5000");
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {
        BigDecimal totalAfterProductDiscount = order.getItems().stream()
            .map(item -> {
                BigDecimal discountMultiplier = BigDecimal.ONE.subtract(item.getProductDiscountRate());
                BigDecimal discountedPrice = item.getUnitPrice().multiply(discountMultiplier);
                return discountedPrice.multiply(new BigDecimal(item.getQuantity()));
            })
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        BigDecimal couponAmount = BigDecimal.ZERO;
        if (totalAfterProductDiscount.compareTo(new BigDecimal("500000")) >= 0 && order.getCouponCode() != null) {
            couponAmount = totalAfterProductDiscount.multiply(PERCENT_10)
                .min(MAX_COUPON)
                .setScale(0, RoundingMode.HALF_UP);
        }

        BigDecimal afterCoupon = totalAfterProductDiscount.subtract(couponAmount);

        BigDecimal loyaltyRate = getLoyaltyRate(order.getLoyaltyTier());
        BigDecimal loyaltyAmount = afterCoupon.multiply(loyaltyRate).setScale(0, RoundingMode.HALF_UP);
        BigDecimal afterLoyalty = afterCoupon.subtract(loyaltyAmount);

        BigDecimal shippingFee = calculateShippingFee(afterLoyalty, order.getDistanceKm());
        BigDecimal vatAmount = afterLoyalty.multiply(VAT_RATE).setScale(0, RoundingMode.HALF_UP);

        return afterLoyalty.add(vatAmount).add(shippingFee);
    }

    private BigDecimal getLoyaltyRate(String loyaltyTier) {
        if ("PLATINUM".equalsIgnoreCase(loyaltyTier)) {
            return new BigDecimal("0.10");
        }
        if ("GOLD".equalsIgnoreCase(loyaltyTier)) {
            return PERCENT_05;
        }
        return BigDecimal.ZERO;
    }

    private BigDecimal calculateShippingFee(BigDecimal afterDiscountBeforeTax, int distanceKm) {
        if (afterDiscountBeforeTax.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return BigDecimal.ZERO;
        }
        int extraKm = Math.max(0, distanceKm - 10);
        return BASE_SHIPPING_FEE.add(EXTRA_KM_FEE.multiply(new BigDecimal(extraKm)));
    }
}
```

---

**Kết luận**

Prompt CoT được thiết kế để buộc AI suy luận theo từng bước, xác định thứ tự tính toán đúng và xuất ra cả phép tính tay và đoạn mã Java chính xác cho bài toán khuyến mãi phức tạp này.
