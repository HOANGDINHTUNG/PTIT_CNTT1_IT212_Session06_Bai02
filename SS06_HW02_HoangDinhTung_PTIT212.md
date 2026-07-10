# MÔN HỌC: AI APPLICATION IN ACTION

# BÀI TẬP VỀ NHÀ SESSION 06 - HW 02

# HỌC VIÊN: HOÀNG ĐÌNH TÙNG - PTIT212

---

# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán

Trong tài chính, việc thiết lập chuẩn xác thứ tự thực hiện các phép tính (discount, coupon, tax, fee) là bài toán sống còn. Nếu tính sai thứ tự:

- **Vi phạm pháp luật/Biến động báo cáo:** Tính thuế VAT trước khi trừ các khoản giảm giá, khiến thuế bị thu khống làm thất thoát cho người tiêu dùng và sai lệch hệ thống kế toán.
- **Thiệt hại tài chính sâu:** Áp dụng mã Coupon cứng (giảm 100k) trên tổng số tiền có cả phí Shipping sẽ khiến doanh nghiệp gánh thiệt thòi cước phí hộ người kinh doanh vận tải. Cấu hình sai thứ tự làm thất thoát trực tiếp vào biên lợi nhuận (Profit Margin).

## 2. Nội dung Prompt CoT

```text
[Vai trò]: Bạn là một Technical Lead backend cho hệ thống e-commerce với chuyên môn sâu về tính toán tài chính và lập trình Java.

[Bối cảnh]: Hệ thống SpeedyCart cần một thuật toán tính tiền (calculateTotal). Các quy tắc:
1. Tổng tiền mặt hàng.
2. Giảm giá trực tiếp SP.
3. Mã Coupon: Giảm 10% tổng đơn (Max 100,000đ), chỉ áp dụng nếu giá trị mặt hàng (sau khi giảm giá SP) > 500,000đ.
4. Loyalty Coupon: Hạng Gold giảm 5%, Platinum giảm 10% tính trên tổng tiền ĐÃ TRỪ coupon.
5. Thuế VAT: Cộng thêm 10% tính trên lượng giá trị hàng hóa thực thanh toán (đã trừ hết giảm giá).
6. Phí vận chuyển: Mặc định 30,000 VND (<10km), >10km cộng 5,000đ/1km định tuyến. Miễn phí vận chuyển nếu lượng giá trị hàng hóa thực thanh toán > 1,000,000đ.

[Nhiệm vụ]:
Áp dụng Chain-of-thought (CoT - Từng bước suy luận):
- Bước 1: Xác định rõ thứ tự logic các bước tính để tuân thủ nghiệm ngặt nguyên tắc kế toán không bị nộp thuế oan.
- Bước 2: Thực hiện Dry-run (Chạy thử bằng tay) cho ca sau: Giỏ có 2x SP(A) giá gốc 400k (đang sale 10%) và 1x SP(B) giá gốc 300k. Coupon hợp lệ. Khách hạng Gold. Giao hàng 12km.
- Bước 3: Đưa ra mã nguồn Java `OrderCalculator.calculateTotal(Order)` áp dụng hoàn toàn kiểu `BigDecimal` nhằm chống mọi sai số dấu phẩy động.
```

## 3. Minh chứng chạy thực tế (Log phản hồi của AI)

> **PHẢN HỒI TỪ AI:**
>
> ### Bước 1: Trình tự tính toán chuẩn luồng kế toán
>
> 1. Tính **Subtotal_1** = Tổng giá tiền hàng hóa sau khi giảm giá mặt hàng.
> 2. Tính **Subtotal_2** = Subtotal_1 - Coupon (chỉ giảm nếu đạt Min order).
> 3. Tính **Subtotal_3 (Goods Total)** = Subtotal_2 - Tiền giảm hạng thành viên Loyalty.
> 4. Tính **Shipping Fee** = Phụ thuộc vào Subtotal_3 và Distance.
> 5. Tính **VAT** = Thuế thu trên phần giá trị hàng hóa thanh toán thực tế (Subtotal_3 \* 10%).
> 6. Vậy **Grand Total** = Subtotal_3 + VAT + Shipping Fee.
>
> ### Bước 2: Dry-run Chạy nhẩm với Data Test
>
> - Dữ liệu giỏ: 2x SP_A (400k, x 0.9 = 360k) & 1x SP_B (300k, giữ nguyên). Hạng Gold (5%), Ship 12km.
> - **1. Giá trị ban đầu (Subtotal_1):** $(360,000 \times 2) + (300,000 \times 1) = 1,020,000$ đ.
> - **2. Phạt Cookie Coupon:** Đơn $> 500k$ (Thỏa mãn). Tính giảm 10%: $1,020,000 \times 0.1 = 102,000$ đ. Vì $102k > 100k$ (Max), lấy mức = $100,000$.
>   $-> \text{Subtotal\_2} = 1,020,000 - 100,000 = 920,000$ đ.
> - **3. Chiết khấu Loyalty (Gold là 5%):**
>   Mức tiết kiệm tiền = $920,000 \times 0.05 = 46,000$ đ.
>   $-> \text{Subtotal\_3} = 920,000 - 46,000 = 874,000$ đ.
> - **4. Tiền Vận Chuyển:** Subtotal_3 là 874k không thỏa mãn Freeship $> 1,000,000$.
>   Quãng đường 12km (Dư 2km). Ship = $30,000 + (2 \times 5,000) = 40,000$ đ.
> - **5. Thuế VAT 10%:**
>   $VAT = 874,000 \times 0.1 = 87,400$ đ.
> - **6. Tổng tiền phải gánh (Grand Total):**
>   $Total = 874,000 \text{ (hàng)} + 40,000 \text{ (ship)} + 87,400 \text{ (thuế)} = 1,001,400$ VNĐ.
>
> ### Bước 3: Lập trình OOP bằng BigDecimal
>
> ```java
> import java.math.BigDecimal;
> import java.math.RoundingMode;
>
> public class OrderCalculator {
>
>     public BigDecimal calculateTotal(Order order, Customer customer, boolean hasActiveCoupon, double distanceKm) {
>         // 1. Product Discounts Subtotal
>         BigDecimal subtotal = BigDecimal.ZERO;
>         for (OrderItem item : order.getItems()) {
>             BigDecimal discountRate = item.getDiscountRate() != null ? item.getDiscountRate() : BigDecimal.ZERO;
>             BigDecimal discountedPrice = item.getUnitPrice().multiply(BigDecimal.ONE.subtract(discountRate));
>             subtotal = subtotal.add(discountedPrice.multiply(BigDecimal.valueOf(item.getQuantity())));
>         }
>
>         // 2. Coupon Discount
>         BigDecimal amountAfterCoupon = subtotal;
>         if (hasActiveCoupon && subtotal.compareTo(new BigDecimal("500000")) >= 0) {
>             BigDecimal calculated = subtotal.multiply(new BigDecimal("0.10"));
>             BigDecimal couponDiscount = calculated.min(new BigDecimal("100000"));
>             amountAfterCoupon = amountAfterCoupon.subtract(couponDiscount);
>         }
>
>         // 3. Loyalty Discount
>         BigDecimal amountAfterLoyalty = amountAfterCoupon;
>         if ("PLATINUM".equalsIgnoreCase(customer.getTier())) {
>             amountAfterLoyalty = amountAfterLoyalty.multiply(new BigDecimal("0.90"));
>         } else if ("GOLD".equalsIgnoreCase(customer.getTier())) {
>             amountAfterLoyalty = amountAfterLoyalty.multiply(new BigDecimal("0.95"));
>         }
>
>         // 4. Shipping Fee
>         BigDecimal shippingFee = BigDecimal.ZERO;
>         if (amountAfterLoyalty.compareTo(new BigDecimal("1000000")) <= 0) {
>             shippingFee = new BigDecimal("30000");
>             if (distanceKm > 10) {
>                 BigDecimal extraKm = BigDecimal.valueOf(distanceKm - 10);
>                 shippingFee = shippingFee.add(extraKm.multiply(new BigDecimal("5000")));
>             }
>         }
>
>         // 5. VAT Tax
>         BigDecimal vatTax = amountAfterLoyalty.multiply(new BigDecimal("0.10"));
>
>         // 6. Grand total processing (Làm tròn kế toán)
>         BigDecimal grandTotal = amountAfterLoyalty.add(shippingFee).add(vatTax);
>         return grandTotal.setScale(0, RoundingMode.HALF_UP);
>     }
> }
> ```
