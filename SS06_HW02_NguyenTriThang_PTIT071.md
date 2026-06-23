Giải thích

Trong các hệ thống thương mại điện tử, kế toán và tài chính, thứ tự thực hiện các phép tính có vai trò đặc biệt quan trọng. Chỉ cần thay đổi thứ tự áp dụng khuyến mãi, thuế hoặc phí vận chuyển thì kết quả cuối cùng có thể thay đổi đáng kể, gây thất thoát doanh thu hoặc tính sai nghĩa vụ thuế. Vì vậy, việc xác định đúng trình tự xử lý là yêu cầu bắt buộc để đảm bảo tính chính xác và tính hợp pháp của hệ thống.

Đối với bài toán của SpeedyCart, các quy tắc khuyến mãi có sự phụ thuộc lẫn nhau. Coupon chỉ được áp dụng sau khi đã giảm giá trực tiếp trên sản phẩm. Chiết khấu thành viên được tính trên số tiền sau khi đã áp dụng coupon. Thuế VAT được tính sau khi đã trừ toàn bộ các loại giảm giá. Ngoài ra, điều kiện miễn phí vận chuyển cũng phụ thuộc vào tổng tiền sau chiết khấu và trước thuế. Vì vậy, cần áp dụng kỹ thuật Chain-of-Thought để AI phân tích từng bước trước khi sinh mã nguồn.

Nội dung Prompt CoT
Hãy đóng vai trò là một Senior Java Developer kiêm chuyên gia nghiệp vụ tài chính thương mại điện tử.

Đừng viết code ngay.

Bối cảnh:
Hệ thống SpeedyCart cần tính tổng số tiền cuối cùng của đơn hàng với nhiều quy tắc khuyến mãi và thuế khác nhau.

Nhiệm vụ:

1. Hãy phân tích và xác định thứ tự thực hiện đúng của các bước tính toán.

2. Liệt kê công thức chi tiết cho từng bước.

3. Giải thích lý do nghiệp vụ của từng bước và sự phụ thuộc giữa chúng.

4. Thực hiện Dry-run bằng văn bản với dữ liệu:

- 2 sản phẩm A giá 400000 VND/sản phẩm, giảm giá trực tiếp 10%.
- 1 sản phẩm B giá 300000 VND, không giảm.
- Coupon giảm 50000 VND.
- Thành viên Gold giảm thêm 5%.
- Khoảng cách giao hàng 12 km.

5. Trình bày đầy đủ các phép tính trung gian.

6. Cuối cùng sinh class Java OrderCalculator với phương thức:

calculateTotal(Order order)

Sử dụng BigDecimal để đảm bảo độ chính xác tuyệt đối của tiền tệ.
Minh chứng chạy thực tế
Phân tích logic
Bước 1: Tính tổng tiền gốc.

Bước 2: Áp dụng giảm giá trực tiếp trên từng sản phẩm.

Bước 3: Kiểm tra điều kiện sử dụng coupon và áp dụng coupon.

Bước 4: Áp dụng chiết khấu thành viên.

Bước 5: Kiểm tra điều kiện miễn phí vận chuyển và tính phí ship.

Bước 6: Tính thuế VAT trên tổng tiền sau khi đã trừ mọi loại chiết khấu.

Bước 7: Cộng VAT và phí vận chuyển để thu được tổng thanh toán cuối cùng.
Dry-run chi tiết
Tổng tiền gốc:

2 x 400000 + 300000
= 1100000 VND

Giảm giá sản phẩm A:

400000 x 10%
= 40000

Giá sau giảm của 2 sản phẩm A:

2 x 360000
= 720000

Tổng đơn hàng sau giảm giá sản phẩm:

720000 + 300000
= 1020000 VND

Áp dụng coupon:

1020000 - 50000
= 970000 VND

Chiết khấu thành viên Gold:

970000 x 5%
= 48500

Tiền sau chiết khấu:

970000 - 48500
= 921500 VND

Tính phí vận chuyển:

Khoảng cách 12 km

30000 + (2 x 5000)
= 40000 VND

Tính VAT:

921500 x 10%
= 92150 VND

Tổng thanh toán cuối cùng:

921500 + 92150 + 40000
= 1053650 VND
Class OrderCalculator
import java.math.BigDecimal;

public class OrderCalculator {

    public BigDecimal calculateTotal(Order order) {

        BigDecimal totalAfterDiscount = order.getAmountAfterDiscount();

        BigDecimal vat =
                totalAfterDiscount.multiply(
                        new BigDecimal("0.10"));

        BigDecimal shippingFee;

        if (totalAfterDiscount.compareTo(
                new BigDecimal("1000000")) > 0) {

            shippingFee = BigDecimal.ZERO;

        } else {

            int extraKm = Math.max(0,
                    order.getDistanceKm() - 10);

            shippingFee =
                    new BigDecimal("30000")
                            .add(new BigDecimal(extraKm * 5000));
        }

        return totalAfterDiscount
                .add(vat)
                .add(shippingFee);
    }
}