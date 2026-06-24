#1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính

Trong các hệ thống thương mại điện tử như SpeedyCart, thứ tự áp dụng khuyến mãi, thuế và phí vận chuyển là yếu tố cực kỳ quan trọng vì:

Đảm bảo tuân thủ quy định thuế
Thuế VAT phải được tính trên giá trị hàng hóa sau khi áp dụng các khoản giảm giá hợp lệ.
Nếu tính VAT trước khi giảm giá sẽ làm khách hàng trả thuế cao hơn thực tế.
Tránh thất thoát doanh thu
Nếu áp dụng Loyalty Discount trước Coupon hoặc ngược lại không đúng quy định, số tiền giảm có thể tăng lên đáng kể.
Với hàng triệu đơn hàng, sai lệch nhỏ sẽ tạo ra tổn thất tài chính lớn.
Đảm bảo tính minh bạch
Khách hàng cần nhìn thấy rõ từng bước giảm giá.
Bộ phận kế toán cần dễ dàng đối soát.
Đảm bảo tính nhất quán hệ thống
Website, Mobile App, POS, ERP phải cho cùng một kết quả.
Một thuật toán chuẩn giúp tránh tranh chấp giữa các hệ thống.
#2. Prompt 
Bạn là Senior Solution Architect và Financial System Analyst có 15 năm kinh nghiệm thiết kế hệ thống thương mại điện tử.

Nhiệm vụ của bạn là phân tích và xây dựng thuật toán tính tiền cuối cùng cho đơn hàng theo phương pháp Chain-of-Thought (CoT).

Yêu cầu bắt buộc:

1. KHÔNG nhảy thẳng tới kết quả.
2. Phải suy luận từng bước theo đúng thứ tự nghiệp vụ.
3. Với mỗi bước:

   * Giải thích lý do nghiệp vụ.
   * Nêu công thức tính.
   * Tính toán kết quả trung gian.

Quy tắc nghiệp vụ:

Bước 1: Tính tổng tiền gốc của giỏ hàng.

Bước 2: Áp dụng Product Discount cho từng sản phẩm.
Công thức:
ProductDiscountAmount = UnitPrice × DiscountPercent × Quantity

SubtotalAfterProductDiscount
= OriginalSubtotal - TotalProductDiscount

Bước 3: Xét điều kiện Coupon.
Coupon chỉ được áp dụng khi:

SubtotalAfterProductDiscount >= 500000

Nếu đủ điều kiện:

CouponDiscount
= min(
SubtotalAfterProductDiscount × CouponPercent,
CouponMaxDiscount
)

hoặc sử dụng giá trị coupon cố định nếu coupon là fixed amount.

SubtotalAfterCoupon
= SubtotalAfterProductDiscount - CouponDiscount

Bước 4: Áp dụng Loyalty Discount.

Nếu Gold:
LoyaltyRate = 5%

Nếu Platinum:
LoyaltyRate = 10%

LoyaltyDiscount
= SubtotalAfterCoupon × LoyaltyRate

SubtotalAfterLoyalty
= SubtotalAfterCoupon - LoyaltyDiscount

Bước 5: Tính phí vận chuyển.

Nếu:

SubtotalAfterLoyalty > 1000000

=> ShippingFee = 0

Ngược lại:

ShippingFee = 30000

Nếu DistanceKm > 10:

ShippingFee
+= (DistanceKm - 10) × 5000

Bước 6: Tính VAT.

VATAmount
= SubtotalAfterLoyalty × 10%

Bước 7: Tính tổng tiền cuối cùng.

# FinalAmount

SubtotalAfterLoyalty

* VATAmount
* ShippingFee

Yêu cầu trình bày:

PHẦN A:

* Xác định thứ tự xử lý đúng.
* Giải thích vì sao thứ tự đó là hợp pháp và hợp lý.

PHẦN B:

* Liệt kê công thức chi tiết.

PHẦN C:

* Dry-run từng phép tính bằng văn bản.

PHẦN D:

* Sinh class Java OrderCalculator hoàn chỉnh.
* Sử dụng BigDecimal cho toàn bộ phép tính tiền.
* Không sử dụng double hoặc float.
* Có phương thức:

public BigDecimal calculateTotal(Order order)

* Tuân thủ clean code.
* Có comment giải thích từng bước nghiệp vụ.
* Sử dụng RoundingMode.HALF_UP khi cần làm tròn.

#3. Text phản hồi từ AI

PHẦN A — Phân tích thứ tự xử lý nghiệp vụ
Bước 1. Tính tổng tiền gốc (Original Subtotal)
Lý do nghiệp vụ

Đây là giá trị ban đầu của giỏ hàng trước khi áp dụng bất kỳ ưu đãi nào.

Công thức
OriginalSubtotal
= Σ(UnitPrice × Quantity)
Bước 2. Áp dụng Product Discount
Lý do nghiệp vụ

Giảm giá sản phẩm là ưu đãi cấp thấp nhất (item-level discount).

Mọi chương trình giảm giá tiếp theo phải dựa trên số tiền đã được giảm từ sản phẩm.

Công thức
ProductDiscountAmount
= UnitPrice × DiscountPercent × Quantity
TotalProductDiscount
= Σ(ProductDiscountAmount)
SubtotalAfterProductDiscount
= OriginalSubtotal - TotalProductDiscount
Bước 3. Áp dụng Coupon
Lý do nghiệp vụ

Coupon thường có điều kiện tối thiểu đơn hàng.

Do đó phải kiểm tra trên giá trị sau Product Discount.

Nếu áp dụng trước Product Discount sẽ có thể sai điều kiện coupon.

Công thức

Điều kiện:

SubtotalAfterProductDiscount >= 500000

Nếu coupon theo phần trăm:

CouponDiscount
=
min(
SubtotalAfterProductDiscount × CouponPercent,
CouponMaxDiscount
)

Nếu coupon cố định:

CouponDiscount
= FixedAmount
SubtotalAfterCoupon
=
SubtotalAfterProductDiscount - CouponDiscount
Bước 4. Áp dụng Loyalty Discount
Lý do nghiệp vụ

Loyalty là quyền lợi khách hàng thân thiết.

Thông thường sẽ được tính sau khi đã áp dụng các chương trình khuyến mại khác.

Công thức

Gold:

LoyaltyRate = 5%

Platinum:

LoyaltyRate = 10%
LoyaltyDiscount
=
SubtotalAfterCoupon × LoyaltyRate
SubtotalAfterLoyalty
=
SubtotalAfterCoupon - LoyaltyDiscount
Bước 5. Tính phí vận chuyển
Lý do nghiệp vụ

Phí ship được xác định dựa trên giá trị đơn hàng cuối cùng sau giảm giá.

Công thức

Miễn phí ship:

SubtotalAfterLoyalty > 1,000,000
ShippingFee = 0

Ngược lại:

ShippingFee = 30,000

Nếu khoảng cách vượt quá 10 km:

ExtraShipping
=
(DistanceKm - 10) × 5000
ShippingFee
=
ShippingFee + ExtraShipping
Bước 6. Tính VAT
Lý do nghiệp vụ

VAT được tính trên giá trị hàng hóa sau khi đã áp dụng toàn bộ chương trình giảm giá.

Công thức
VATAmount
=
SubtotalAfterLoyalty × 10%
Bước 7. Tính tổng tiền cuối cùng
Công thức
FinalAmount
=
SubtotalAfterLoyalty
+ VATAmount
+ ShippingFee
Vì sao thứ tự này là hợp pháp?
Original Price
      ↓
Product Discount
      ↓
Coupon
      ↓
Loyalty
      ↓
Shipping
      ↓
VAT
      ↓
Final Amount

Lý do:

Product Discount là giảm giá cấp sản phẩm.
Coupon kiểm tra điều kiện trên giá trị đã giảm sản phẩm.
Loyalty áp dụng sau toàn bộ khuyến mãi.
Shipping phụ thuộc giá trị đơn hàng thực tế.
VAT tính trên giá trị hàng hóa sau giảm giá.
Final Amount cộng VAT và Shipping vào cuối cùng.
PHẦN B — Tóm tắt công thức
OriginalSubtotal
=
Σ(UnitPrice × Quantity)
ProductDiscountAmount
=
UnitPrice × DiscountPercent × Quantity
SubtotalAfterProductDiscount
=
OriginalSubtotal - TotalProductDiscount
CouponDiscount
=
min(
SubtotalAfterProductDiscount × CouponPercent,
CouponMaxDiscount
)

hoặc

CouponDiscount = FixedAmount
SubtotalAfterCoupon
=
SubtotalAfterProductDiscount - CouponDiscount
LoyaltyDiscount
=
SubtotalAfterCoupon × LoyaltyRate
SubtotalAfterLoyalty
=
SubtotalAfterCoupon - LoyaltyDiscount
ShippingFee
=
0
if SubtotalAfterLoyalty > 1000000
ShippingFee
=
30000 + max(0, DistanceKm - 10) × 5000
VATAmount
=
SubtotalAfterLoyalty × 10%
FinalAmount
=
SubtotalAfterLoyalty
+ VATAmount
+ ShippingFee
PHẦN C — Dry Run minh họa

Giả sử:

Laptop:
Price = 15,000,000
Qty = 1
Discount = 10%

Mouse:
Price = 500,000
Qty = 2
Discount = 5%

Coupon:
10%
Max = 1,000,000

Customer:
Gold

Distance:
15 km
Bước 1
Laptop
=
15,000,000 × 1
=
15,000,000

Mouse
=
500,000 × 2
=
1,000,000
OriginalSubtotal
=
16,000,000
Bước 2

Laptop discount:

15,000,000 × 10%
=
1,500,000

Mouse discount:

500,000 × 5% × 2
=
50,000
TotalProductDiscount
=
1,550,000
SubtotalAfterProductDiscount
=
16,000,000 - 1,550,000
=
14,450,000
Bước 3

Coupon:

14,450,000 × 10%
=
1,445,000

Max:

1,000,000
CouponDiscount
=
1,000,000
SubtotalAfterCoupon
=
14,450,000 - 1,000,000
=
13,450,000
Bước 4

Gold:

5%
LoyaltyDiscount
=
13,450,000 × 5%
=
672,500
SubtotalAfterLoyalty
=
13,450,000 - 672,500
=
12,777,500
Bước 5
12,777,500 > 1,000,000

=> Free shipping

ShippingFee = 0
Bước 6
VAT
=
12,777,500 × 10%
=
1,277,750
Bước 7
FinalAmount
=
12,777,500
+ 1,277,750
+ 0
=
14,055,250
PHẦN D — Java Class OrderCalculator (BigDecimal)
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal ONE_HUNDRED =
            new BigDecimal("100");

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal COUPON_THRESHOLD =
            new BigDecimal("500000");

    private static final BigDecimal FREE_SHIPPING_THRESHOLD =
            new BigDecimal("1000000");

    private static final BigDecimal BASE_SHIPPING_FEE =
            new BigDecimal("30000");

    private static final BigDecimal EXTRA_KM_FEE =
            new BigDecimal("5000");

    /**
     * Main business method.
     */
    public BigDecimal calculateTotal(Order order) {

        // Step 1: Original subtotal
        BigDecimal originalSubtotal =
                calculateOriginalSubtotal(order);

        // Step 2: Product discount
        BigDecimal productDiscount =
                calculateTotalProductDiscount(order);

        BigDecimal subtotalAfterProductDiscount =
                originalSubtotal.subtract(productDiscount);

        // Step 3: Coupon
        BigDecimal couponDiscount =
                calculateCouponDiscount(
                        subtotalAfterProductDiscount,
                        order.getCoupon());

        BigDecimal subtotalAfterCoupon =
                subtotalAfterProductDiscount.subtract(couponDiscount);

        // Step 4: Loyalty
        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(
                        subtotalAfterCoupon,
                        order.getCustomerTier());

        BigDecimal subtotalAfterLoyalty =
                subtotalAfterCoupon.subtract(loyaltyDiscount);

        // Step 5: Shipping
        BigDecimal shippingFee =
                calculateShippingFee(
                        subtotalAfterLoyalty,
                        order.getDistanceKm());

        // Step 6: VAT
        BigDecimal vatAmount =
                subtotalAfterLoyalty
                        .multiply(VAT_RATE)
                        .setScale(0, RoundingMode.HALF_UP);

        // Step 7: Final amount
        return subtotalAfterLoyalty
                .add(vatAmount)
                .add(shippingFee);
    }

    private BigDecimal calculateOriginalSubtotal(Order order) {

        BigDecimal subtotal = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {

            BigDecimal itemAmount =
                    item.getUnitPrice()
                            .multiply(
                                    BigDecimal.valueOf(item.getQuantity()));

            subtotal = subtotal.add(itemAmount);
        }

        return subtotal;
    }

    private BigDecimal calculateTotalProductDiscount(Order order) {

        BigDecimal totalDiscount = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {

            BigDecimal discountRate =
                    item.getDiscountPercent()
                            .divide(
                                    ONE_HUNDRED,
                                    6,
                                    RoundingMode.HALF_UP);

            BigDecimal discount =
                    item.getUnitPrice()
                            .multiply(discountRate)
                            .multiply(
                                    BigDecimal.valueOf(item.getQuantity()));

            totalDiscount = totalDiscount.add(discount);
        }

        return totalDiscount;
    }

    private BigDecimal calculateCouponDiscount(
            BigDecimal subtotal,
            Coupon coupon) {

        if (coupon == null) {
            return BigDecimal.ZERO;
        }

        if (subtotal.compareTo(COUPON_THRESHOLD) < 0) {
            return BigDecimal.ZERO;
        }

        if (coupon.getType() == CouponType.FIXED) {
            return coupon.getFixedAmount();
        }

        BigDecimal percentDiscount =
                subtotal.multiply(coupon.getPercentRate());

        return percentDiscount.min(coupon.getMaxDiscount());
    }

    private BigDecimal calculateLoyaltyDiscount(
            BigDecimal subtotal,
            CustomerTier tier) {

        BigDecimal rate = BigDecimal.ZERO;

        switch (tier) {

            case GOLD:
                rate = GOLD_RATE;
                break;

            case PLATINUM:
                rate = PLATINUM_RATE;
                break;

            default:
                return BigDecimal.ZERO;
        }

        return subtotal.multiply(rate);
    }

    private BigDecimal calculateShippingFee(
            BigDecimal subtotalAfterLoyalty,
            int distanceKm) {

        BigDecimal shippingFee;

        if (subtotalAfterLoyalty
                .compareTo(FREE_SHIPPING_THRESHOLD) > 0) {

            shippingFee = BigDecimal.ZERO;

        } else {

            shippingFee = BASE_SHIPPING_FEE;
        }

        if (distanceKm > 10) {

            int extraKm = distanceKm - 10;

            shippingFee =
                    shippingFee.add(
                            EXTRA_KM_FEE.multiply(
                                    BigDecimal.valueOf(extraKm)));
        }

        return shippingFee;
    }
}
Độ phức tạp
Time Complexity: O(n)

n = số lượng OrderItem
Space Complexity: O(1)

Thiết kế này phù hợp cho hệ thống e-commerce thực tế vì:

Tránh sai số tiền tệ nhờ BigDecimal.
Tách từng bước nghiệp vụ thành method riêng.
Dễ unit test từng rule (coupon, loyalty, shipping, VAT).
Dễ mở rộng khi thêm Flash Sale, Voucher Stack, Membership Tier mới trong tương lai.