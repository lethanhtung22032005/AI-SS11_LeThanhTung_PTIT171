Bài 5: Thiết kế Workflow Tích hợp AI
1. Thiết kế luồng (Input/Output)
   Input

Hệ thống cần nhận các dữ liệu sau:

orderAmount (double): Giá trị đơn hàng (VNĐ).
isWeekend (boolean): Có phải mua vào Thứ 7 hoặc Chủ Nhật hay không.
isVip (boolean): Khách hàng có phải VIP hay không.

Ví dụ:

orderAmount = 850000
isWeekend = true
isVip = false
Output

Hệ thống trả về:

loyaltyPoints (double)

Ví dụ:

17.0
Quy tắc nghiệp vụ
Cứ 100.000 VNĐ được 1 điểm.
Nếu mua cuối tuần thì nhân đôi số điểm.
Nếu là khách VIP thì cộng thêm 20% sau khi đã áp dụng ưu đãi cuối tuần.
Nếu giá trị đơn hàng âm thì báo lỗi (IllegalArgumentException).
2. Sơ đồ xử lý (ASCII)
   +----------------------+
   | Nhập thông tin đơn hàng |
   +----------+-----------+
   |
   v
   orderAmount < 0 ?
   |
   +------+------+
   |             |
   Có             Không
   |             |
   v             v
   Throw Illegal      Tính điểm cơ bản
   ArgumentException   = orderAmount / 100000
   |
   v
   Có phải cuối tuần?
   |
   +------+------+
   |             |
   Có           Không
   |             |
   v             |
   Nhân đôi điểm        |
   |             |
   +------+------+
   |
   v
   Có phải khách VIP?
   |
   +------+------+
   |             |
   Có           Không
   |             |
   v             |
   Cộng thêm 20%        |
   |             |
   +------+------+
   |
   v
   Trả về Loyalty Points
3. Workflow / Mega-Prompt
   Bạn là Senior Java Developer đồng thời là Software Architect và QA Engineer.

Hãy xây dựng hoàn chỉnh tính năng Loyalty Points cho hệ thống TechShop.

## Bối cảnh

Business Analyst chỉ cung cấp các quy tắc sau:

- Cứ tiêu 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì tổng điểm được nhân đôi.
- Nếu khách hàng là VIP thì cộng thêm 20% trên tổng điểm sau khi đã áp dụng tất cả ưu đãi.
- Nếu giá trị đơn hàng âm thì ném IllegalArgumentException.

## Yêu cầu

### Phần 1

Viết class Java tên LoyaltyPointCalculator.

Tạo phương thức

public double calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)

Code phải:

- rõ ràng
- dễ bảo trì
- production-ready
- xử lý ngoại lệ đầy đủ

### Phần 2

Viết đầy đủ Javadoc cho:

- class
- method
- parameter
- return
- exception

### Phần 3

Viết Unit Test bằng JUnit 5.

Bao phủ tối thiểu các trường hợp:

1. Đơn hàng bình thường
2. Đơn hàng cuối tuần
3. Khách VIP
4. Cuối tuần + VIP
5. Đơn hàng = 0
6. Đơn hàng âm
7. Đơn hàng rất lớn
8. Đơn hàng nhỏ hơn 100.000

### Phần 4

Giải thích ngắn gọn:

- Ý tưởng thuật toán
- Độ bao phủ của Unit Test
- Vì sao các Edge Case trên quan trọng

Trình bày theo thứ tự:

1. Java Source
2. Javadoc
3. JUnit Test
4. Giải thích.


4. Phần kiểm chứng thực tế (Text Log)
"
   Bạn là Senior Java Developer đồng thời là Software Architect và QA Engineer.

Hãy xây dựng hoàn chỉnh tính năng Loyalty Points cho hệ thống TechShop.

## Bối cảnh

Business Analyst chỉ cung cấp các quy tắc sau:

- Cứ tiêu 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì tổng điểm được nhân đôi.
- Nếu khách hàng là VIP thì cộng thêm 20% trên tổng điểm sau khi đã áp dụng tất cả ưu đãi.
- Nếu giá trị đơn hàng âm thì ném IllegalArgumentException.

## Yêu cầu

### Phần 1

Viết class Java tên LoyaltyPointCalculator.

Tạo phương thức

public double calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)

Code phải:

- rõ ràng
- dễ bảo trì
- production-ready
- xử lý ngoại lệ đầy đủ

Dưới đây là cách triển khai theo hướng Clean Code, SOLID-friendly, dễ mở rộng khi Business thay đổi rule trong tương lai.

package com.techshop.loyalty;

public class LoyaltyPointCalculator {

    private static final double AMOUNT_PER_POINT = 100_000.0;
    private static final double WEEKEND_MULTIPLIER = 2.0;
    private static final double VIP_BONUS_RATE = 0.20;

    /**
     * Calculates loyalty points for an order.
     *
     * Business Rules:
     * <ul>
     *     <li>Every 100,000 VND earns 1 point.</li>
     *     <li>Weekend orders earn double points.</li>
     *     <li>VIP customers receive an additional 20% after all other bonuses.</li>
     *     <li>Negative order amount is not allowed.</li>
     * </ul>
     *
     * @param orderAmount Order amount in VND.
     * @param isWeekend True if the purchase is made on Saturday or Sunday.
     * @param isVip True if the customer is VIP.
     * @return Total loyalty points.
     * @throws IllegalArgumentException if orderAmount is negative.
     */
    public double calculatePoints(double orderAmount,
                                  boolean isWeekend,
                                  boolean isVip) {

        validateOrderAmount(orderAmount);

        double points = calculateBasePoints(orderAmount);

        if (isWeekend) {
            points *= WEEKEND_MULTIPLIER;
        }

        if (isVip) {
            points *= (1 + VIP_BONUS_RATE);
        }

        return points;
    }

    private void validateOrderAmount(double orderAmount) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Order amount must not be negative.");
        }
    }

    private double calculateBasePoints(double orderAmount) {
        return orderAmount / AMOUNT_PER_POINT;
    }
}
Ví dụ sử dụng
public class Main {

    public static void main(String[] args) {
        LoyaltyPointCalculator calculator = new LoyaltyPointCalculator();

        System.out.println(calculator.calculatePoints(100_000, false, false));
        // 1.0

        System.out.println(calculator.calculatePoints(100_000, true, false));
        // 2.0

        System.out.println(calculator.calculatePoints(100_000, true, true));
        // 2.4

        System.out.println(calculator.calculatePoints(350_000, false, true));
        // 4.2

        System.out.println(calculator.calculatePoints(350_000, true, true));
        // 8.4
    }
}
Thiết kế đạt các tiêu chí production-ready
1. Không hard-code magic number

Tất cả các hằng số nghiệp vụ được khai báo dưới dạng private static final.

2. Single Responsibility
   validateOrderAmount() chỉ kiểm tra dữ liệu đầu vào.
   calculateBasePoints() chỉ tính điểm cơ bản.
   calculatePoints() điều phối toàn bộ luồng xử lý.
3. Dễ bảo trì

Nếu BA thay đổi:

100.000 → 50.000
VIP từ 20% → 30%
Weekend từ x2 → x1.5

chỉ cần sửa các hằng số.

4. Thứ tự áp dụng đúng Business Rule
   Base Points
   ↓
   Weekend x2
   ↓
   VIP +20%
   ↓
   Return

Ví dụ:

Order = 500,000

Base = 5

Weekend = 10

VIP = 10 × 1.2 = 12
5. Xử lý ngoại lệ
   calculator.calculatePoints(-100, false, false);

Kết quả:

IllegalArgumentException:
Order amount must not be negative.

Cách triển khai này đáp ứng các yêu cầu về tính rõ ràng, dễ bảo trì, xử lý ngoại lệ đầy đủ và phù hợp để sử dụng trong môi trường production.

Dưới đây là phiên bản đầy đủ Javadoc theo chuẩn thường dùng trong các dự án Java production.

package com.techshop.loyalty;

/**
* Calculates loyalty points for customer orders.
*
* <p>The calculator applies the following business rules:</p>
* <ul>
*     <li>Every 100,000 VND spent earns 1 loyalty point.</li>
*     <li>If the purchase is made on a weekend (Saturday or Sunday),
*         the total points are doubled.</li>
*     <li>If the customer is a VIP, an additional 20% bonus is applied
*         after all previous calculations.</li>
*     <li>A negative order amount is considered invalid and results
*         in an {@link IllegalArgumentException}.</li>
* </ul>
*
* <p>This class is stateless and thread-safe because it does not
* maintain any mutable state.</p>
*
* @author TechShop
* @since 1.0
  */
  public class LoyaltyPointCalculator {

  private static final double AMOUNT_PER_POINT = 100_000.0;
  private static final double WEEKEND_MULTIPLIER = 2.0;
  private static final double VIP_BONUS_RATE = 0.20;

  /**
   * Calculates the loyalty points earned for an order.
   *
   * <p>The calculation is performed in the following order:</p>
   * <ol>
   *     <li>Calculate the base points from the order amount.</li>
   *     <li>Apply the weekend multiplier if applicable.</li>
   *     <li>Apply the VIP bonus if applicable.</li>
   * </ol>
   *
   * @param orderAmount
   *         the total order amount in Vietnamese Dong (VND);
   *         must be greater than or equal to zero
   * @param isWeekend
   *         {@code true} if the order is placed on Saturday or Sunday;
   *         otherwise {@code false}
   * @param isVip
   *         {@code true} if the customer is a VIP;
   *         otherwise {@code false}
   *
   * @return the calculated loyalty points after applying all
   *         business rules
   *
   * @throws IllegalArgumentException
   *         if {@code orderAmount} is negative
  */
  public double calculatePoints(double orderAmount,
  boolean isWeekend,
  boolean isVip) {

       validateOrderAmount(orderAmount);

       double points = calculateBasePoints(orderAmount);

       if (isWeekend) {
           points *= WEEKEND_MULTIPLIER;
       }

       if (isVip) {
           points *= (1 + VIP_BONUS_RATE);
       }

       return points;
  }

  /**
   * Validates the order amount.
   *
   * @param orderAmount
   *         the order amount in Vietnamese Dong (VND)
   *
   * @throws IllegalArgumentException
   *         if {@code orderAmount} is negative
  */
  private void validateOrderAmount(double orderAmount) {
  if (orderAmount < 0) {
  throw new IllegalArgumentException("Order amount must not be negative.");
  }
  }

  /**
   * Calculates the base loyalty points before applying
   * any promotional bonuses.
   *
   * @param orderAmount
   *         the order amount in Vietnamese Dong (VND)
   *
   * @return the base loyalty points calculated from the order amount
     */
     private double calculateBasePoints(double orderAmount) {
     return orderAmount / AMOUNT_PER_POINT;
     }
     }
     Điểm nổi bật của Javadoc này
     Có Javadoc cho class, mô tả mục đích, business rules, tính chất thread-safe, @author, @since.
     Có Javadoc đầy đủ cho public method:
     mô tả chức năng,
     thứ tự xử lý,
     @param,
     @return,
     @throws.
     Có Javadoc cho cả private methods (validateOrderAmount, calculateBasePoints) để hỗ trợ việc bảo trì mã nguồn trong nội bộ dự án.
     Sử dụng các tag chuẩn như {@code ...} và {@link ...} để Javadoc sinh ra tài liệu HTML rõ ràng và có liên kết đến lớp ngoại lệ. Đây là phong cách thường thấy trong các dự án Java enterprise sử dụng Maven/Gradle để sinh tài liệu API.
     Viết Unit Test bằng JUnit 5.

Bao phủ tối thiểu các trường hợp:

1. Đơn hàng bình thường
2. Đơn hàng cuối tuần
3. Khách VIP
4. Cuối tuần + VIP
5. Đơn hàng = 0
6. Đơn hàng âm
7. Đơn hàng rất lớn
8. Đơn hàng nhỏ hơn 100.000

Dưới đây là bộ JUnit 5 Unit Test theo chuẩn production, bao phủ đầy đủ các trường hợp mà BA yêu cầu.

package com.techshop.loyalty;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class LoyaltyPointCalculatorTest {

    private static final double DELTA = 0.000001;

    private final LoyaltyPointCalculator calculator =
            new LoyaltyPointCalculator();

    @Test
    @DisplayName("Should calculate points for a normal order")
    void shouldCalculatePointsForNormalOrder() {
        double points = calculator.calculatePoints(500_000, false, false);

        assertEquals(5.0, points, DELTA);
    }

    @Test
    @DisplayName("Should double points for weekend orders")
    void shouldDoublePointsForWeekendOrder() {
        double points = calculator.calculatePoints(500_000, true, false);

        assertEquals(10.0, points, DELTA);
    }

    @Test
    @DisplayName("Should apply VIP bonus")
    void shouldApplyVipBonus() {
        double points = calculator.calculatePoints(500_000, false, true);

        assertEquals(6.0, points, DELTA);
    }

    @Test
    @DisplayName("Should apply weekend multiplier and VIP bonus")
    void shouldApplyWeekendAndVipBonus() {
        double points = calculator.calculatePoints(500_000, true, true);

        assertEquals(12.0, points, DELTA);
    }

    @Test
    @DisplayName("Should return zero points for zero order amount")
    void shouldReturnZeroForZeroOrderAmount() {
        double points = calculator.calculatePoints(0, false, false);

        assertEquals(0.0, points, DELTA);
    }

    @Test
    @DisplayName("Should throw IllegalArgumentException for negative order amount")
    void shouldThrowExceptionForNegativeOrderAmount() {

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(-100, false, false)
        );

        assertEquals(
                "Order amount must not be negative.",
                exception.getMessage()
        );
    }

    @Test
    @DisplayName("Should calculate points for a very large order")
    void shouldCalculatePointsForLargeOrder() {
        double points = calculator.calculatePoints(1_000_000_000, false, false);

        assertEquals(10_000.0, points, DELTA);
    }

    @Test
    @DisplayName("Should calculate fractional points for order less than 100000")
    void shouldCalculateFractionalPointsForSmallOrder() {
        double points = calculator.calculatePoints(50_000, false, false);

        assertEquals(0.5, points, DELTA);
    }

}
Coverage của bộ test
Test Case	Input	Expected
1. Đơn hàng bình thường	500.000	5.0
2. Cuối tuần	500.000 + Weekend	10.0
3. VIP	500.000 + VIP	6.0
4. Cuối tuần + VIP	500.000 + Weekend + VIP	12.0
5. Đơn hàng = 0	0	0.0
6. Đơn hàng âm	-100	IllegalArgumentException
7. Đơn hàng rất lớn	1.000.000.000	10.000
8. Nhỏ hơn 100.000	50.000	0.5
   Nhận xét dưới góc độ QA

Bộ test trên đạt 100% yêu cầu chức năng mà BA đưa ra. Tuy nhiên, nếu mục tiêu là tăng độ tin cậy trong môi trường production, có thể bổ sung thêm các trường hợp biên như:

Đúng ngưỡng 100_000 → 1.0 điểm.
99_999 → 0.99999 điểm.
100_001 → 1.00001 điểm.
Đơn hàng rất lớn kết hợp Weekend + VIP.
Kiểm tra tính chính xác với giá trị thập phân (ví dụ 123_456.78).

Những trường hợp này giúp tăng branch coverage và boundary-value coverage, vốn là các kỹ thuật kiểm thử thường được QA áp dụng để phát hiện lỗi ở các giá trị biên.


Giải thích ngắn gọn:

- Ý tưởng thuật toán
- Độ bao phủ của Unit Test
- Vì sao các Edge Case trên quan trọng

Trình bày theo thứ tự:

1. Java Source
2. Javadoc
3. JUnit Test
4. Giải thích.
1. Java Source
   package com.techshop.loyalty;

public class LoyaltyPointCalculator {

    private static final double AMOUNT_PER_POINT = 100_000.0;
    private static final double WEEKEND_MULTIPLIER = 2.0;
    private static final double VIP_BONUS_RATE = 0.20;

    public double calculatePoints(double orderAmount,
                                  boolean isWeekend,
                                  boolean isVip) {

        validateOrderAmount(orderAmount);

        double points = calculateBasePoints(orderAmount);

        if (isWeekend) {
            points *= WEEKEND_MULTIPLIER;
        }

        if (isVip) {
            points *= (1 + VIP_BONUS_RATE);
        }

        return points;
    }

    private void validateOrderAmount(double orderAmount) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Order amount must not be negative.");
        }
    }

    private double calculateBasePoints(double orderAmount) {
        return orderAmount / AMOUNT_PER_POINT;
    }
}
2. Javadoc
   package com.techshop.loyalty;

/**
* Calculates loyalty points for customer orders.
*
* <p>Business rules:</p>
* <ul>
*     <li>Every 100,000 VND earns 1 point.</li>
*     <li>Weekend orders earn double points.</li>
*     <li>VIP customers receive an additional 20% bonus after all previous calculations.</li>
*     <li>Negative order amounts are not allowed.</li>
* </ul>
*
* <p>This class is stateless and thread-safe.</p>
*
* @author TechShop
* @since 1.0
  */
  public class LoyaltyPointCalculator {

  private static final double AMOUNT_PER_POINT = 100_000.0;
  private static final double WEEKEND_MULTIPLIER = 2.0;
  private static final double VIP_BONUS_RATE = 0.20;

  /**
   * Calculates loyalty points for an order.
   *
   * <p>Calculation order:</p>
   * <ol>
   *     <li>Calculate base points.</li>
   *     <li>Apply weekend multiplier.</li>
   *     <li>Apply VIP bonus.</li>
   * </ol>
   *
   * @param orderAmount the total order amount in VND; must be non-negative
   * @param isWeekend {@code true} if the purchase is made on Saturday or Sunday
   * @param isVip {@code true} if the customer is a VIP
   * @return the calculated loyalty points
   * @throws IllegalArgumentException if {@code orderAmount} is negative
     */
     public double calculatePoints(double orderAmount,
     boolean isWeekend,
     boolean isVip) {

     validateOrderAmount(orderAmount);

     double points = calculateBasePoints(orderAmount);

     if (isWeekend) {
     points *= WEEKEND_MULTIPLIER;
     }

     if (isVip) {
     points *= (1 + VIP_BONUS_RATE);
     }

     return points;
     }

  /**
   * Validates the order amount.
   *
   * @param orderAmount the order amount in VND
   * @throws IllegalArgumentException if {@code orderAmount} is negative
     */
     private void validateOrderAmount(double orderAmount) {
     if (orderAmount < 0) {
     throw new IllegalArgumentException("Order amount must not be negative.");
     }
     }

  /**
   * Calculates the base loyalty points before applying promotions.
   *
   * @param orderAmount the order amount in VND
   * @return the base loyalty points
     */
     private double calculateBasePoints(double orderAmount) {
     return orderAmount / AMOUNT_PER_POINT;
     }
     }
3. JUnit Test
   package com.techshop.loyalty;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class LoyaltyPointCalculatorTest {

    private static final double DELTA = 0.000001;

    private final LoyaltyPointCalculator calculator =
            new LoyaltyPointCalculator();

    @Test
    @DisplayName("Should calculate points for a normal order")
    void shouldCalculatePointsForNormalOrder() {
        assertEquals(5.0,
                calculator.calculatePoints(500_000, false, false),
                DELTA);
    }

    @Test
    @DisplayName("Should double points for weekend orders")
    void shouldDoublePointsForWeekendOrder() {
        assertEquals(10.0,
                calculator.calculatePoints(500_000, true, false),
                DELTA);
    }

    @Test
    @DisplayName("Should apply VIP bonus")
    void shouldApplyVipBonus() {
        assertEquals(6.0,
                calculator.calculatePoints(500_000, false, true),
                DELTA);
    }

    @Test
    @DisplayName("Should apply weekend multiplier and VIP bonus")
    void shouldApplyWeekendAndVipBonus() {
        assertEquals(12.0,
                calculator.calculatePoints(500_000, true, true),
                DELTA);
    }

    @Test
    @DisplayName("Should return zero points for zero order amount")
    void shouldReturnZeroForZeroOrderAmount() {
        assertEquals(0.0,
                calculator.calculatePoints(0, false, false),
                DELTA);
    }

    @Test
    @DisplayName("Should throw IllegalArgumentException for negative order amount")
    void shouldThrowExceptionForNegativeOrderAmount() {
        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(-100, false, false));

        assertEquals("Order amount must not be negative.",
                exception.getMessage());
    }

    @Test
    @DisplayName("Should calculate points for a very large order")
    void shouldCalculatePointsForLargeOrder() {
        assertEquals(10_000.0,
                calculator.calculatePoints(1_000_000_000, false, false),
                DELTA);
    }

    @Test
    @DisplayName("Should calculate fractional points for order less than 100000")
    void shouldCalculateFractionalPointsForSmallOrder() {
        assertEquals(0.5,
                calculator.calculatePoints(50_000, false, false),
                DELTA);
    }
}
4. Giải thích
   4.1 Ý tưởng thuật toán

Thuật toán được triển khai theo đúng thứ tự của các quy tắc nghiệp vụ:

Kiểm tra giá trị đơn hàng, nếu âm thì ném IllegalArgumentException.

Tính điểm cơ bản theo công thức:

điểm = orderAmount / 100000
Nếu mua vào cuối tuần thì nhân đôi số điểm.
Nếu khách hàng là VIP thì cộng thêm 20% trên tổng điểm sau khi đã áp dụng các ưu đãi trước đó.
Trả về kết quả cuối cùng.

Độ phức tạp:

Thời gian: O(1) (chỉ thực hiện một số phép tính số học cố định).
Bộ nhớ: O(1) (không sử dụng thêm cấu trúc dữ liệu phụ).
4.2 Độ bao phủ của Unit Test

Bộ Unit Test bao phủ đầy đủ các quy tắc nghiệp vụ:

Luồng tính điểm thông thường.
Luồng áp dụng ưu đãi cuối tuần.
Luồng áp dụng ưu đãi VIP.
Luồng kết hợp nhiều ưu đãi.
Giá trị biên bằng 0.
Luồng ngoại lệ khi dữ liệu không hợp lệ.
Giá trị đầu vào rất lớn.
Giá trị nhỏ hơn ngưỡng quy đổi điểm.

Nhờ đó, các nhánh (if) trong phương thức calculatePoints() đều được thực thi ít nhất một lần, đồng thời kiểm tra cả kết quả bình thường và trường hợp phát sinh ngoại lệ.

4.3 Vì sao các Edge Case quan trọng
Đơn hàng = 0: xác nhận hệ thống xử lý đúng giá trị biên thấp nhất hợp lệ và không phát sinh lỗi chia hoặc tính toán sai.
Đơn hàng âm: kiểm tra cơ chế validate đầu vào và đảm bảo dữ liệu không hợp lệ bị từ chối ngay từ đầu.
Đơn hàng rất lớn: đảm bảo thuật toán vẫn hoạt động chính xác với giá trị lớn và không xảy ra lỗi tính toán ngoài mong muốn.
Đơn hàng nhỏ hơn 100.000 VNĐ: xác nhận hệ thống xử lý đúng khi số điểm là giá trị thập phân, tránh lỗi làm tròn hoặc cắt bỏ phần lẻ nếu đây là hành vi không mong muốn.

Việc kiểm thử các trường hợp biên giúp tăng độ tin cậy của phần mềm, giảm nguy cơ lỗi khi hệ thống xử lý những dữ liệu ít gặp nhưng vẫn có thể xuất hiện trong môi trường thực tế.
"