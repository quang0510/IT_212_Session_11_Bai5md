1. Thiết Kế Luồng Xử Lý (Input/Output/Sơ đồ xử lý)
    A. Thành phần dữ liệu (Input / Output)
    Dữ liệu đầu vào (Input):

    originalOrderAmount (kiểu số thực double hoặc số nguyên long): Tổng số tiền thanh toán của hóa đơn (VND).

    isWeekend (kiểu logic boolean): Trạng thái ngày giao dịch (True nếu là Thứ 7/Chủ Nhật, False nếu là ngày thường).

    isVip (kiểu logic boolean): Phân hạng khách hàng (True nếu là thành viên VIP, False nếu là STANDARD).

    Dữ liệu đầu ra (Output):

    finalLoyaltyPoints (kiểu số nguyên int): Tổng số điểm thưởng cuối cùng mà khách hàng nhận được sau khi áp dụng toàn bộ các hệ số nhân và điểm cộng thêm (điểm thưởng quy đổi làm tròn xuống theo đơn vị nguyên).

    B. Sơ đồ xử lý Logic (ASCII Diagram)
    Plaintext
    [Dữ liệu đầu vào] -> (amount, isWeekend, isVip)
        │
        ▼
    [Bước 1: Kiểm tra dữ liệu biên] ──(Amount <= 0)──> [Ném ngoại lệ IllegalArgumentException]
        │
        ├─(Amount >= 100,000 VNĐ)
        ▼
    [Bước 2: Tính điểm cơ sở] ───────> công thức: basePoints = (int) (amount / 100000)
        │
        ▼
    [Bước 3: Kiểm tra Ngày giao dịch]
        ├──> [Thứ Bảy / Chủ Nhật] ──> nhân đôi điểm: basePoints * 2
        └──> [Ngày thường]        ──> giữ nguyên điểm
        │
        ▼
    [Bước 4: Kiểm tra Hạng thành viên]
        ├──> [Khách hàng VIP]     ──> cộng thêm 20%: points * 1.2 (làm tròn xuống)
        └──> [Khách hàng STANDARD]──> giữ nguyên điểm
        │
        ▼
    [Điểm thưởng cuối cùng] --------> Trả về kết quả (int) finalPoints
2. Quy Trình Thiết Kế Workflow / Mega-Prompt Chuyên Dụng
    Đóng vai một AI Solution Architect kiêm Senior Java Core Developer hệ thống TechShop.

    Nhiệm vụ của bạn là hiện thực hóa tính năng "Tính điểm thưởng (Loyalty Points)" từ các yêu cầu nghiệp vụ thô của Ban giám đốc, xây dựng mã nguồn Java 17 sạch, an toàn, có Javadoc và viết bộ kiểm thử Unit Test bao phủ toàn bộ các trường hợp dị biệt (Edge Cases).

    Dưới đây là Luật Nghiệp Vụ (Business Rules) cần hiện thực hóa:
    1. Quy đổi cơ sở: Cứ tiêu 100.000 VNĐ (Original Order Amount) thì tích lũy được 1 điểm thưởng cơ sở. Phần dư dưới 100.000 VNĐ không được tính (Làm tròn xuống).
    2. Ưu đãi cuối tuần: Nếu giao dịch phát sinh vào ngày cuối tuần (Thứ 7, Chủ Nhật), tổng số điểm tích lũy được nhân đôi (x2).
    3. Đặc quyền phân hạng: Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm thưởng cuối cùng (Sau khi đã tính toán xong ưu đãi cuối tuần). Điểm thưởng cuối cùng trả về dạng số nguyên nguyên vẹn (int), làm tròn xuống nếu có phần thập phân phát sinh từ phép tính 20%.

    Hãy thực hiện trọn gói các yêu cầu sau đây trong một phản hồi duy nhất:

    YÊU CẦU 1: SINH MÃ NGUỒN PRODUCTION CLASS (Java 17)
    - Tạo một lớp tên là `LoyaltyPointCalculator` chứa phương thức `calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)`.
    - Thiết kế Defensive Programming: Kiểm tra tính hợp lệ của đầu vào. Nếu số tiền đơn hàng nhỏ hơn hoặc bằng 0 (`orderAmount <= 0`), ném ra ngoại lệ `IllegalArgumentException` kèm thông điệp cảnh báo rõ ràng.
    - Gắn Javadoc chuẩn Java: Giải thích ngắn gọn mục tiêu của hàm, ý nghĩa tham số đầu vào, cấu trúc trả về, và cơ chế xử lý trường hợp biên ngoại lệ.

    YÊU CẦU 2: SINH MÃ NGUỒN UNIT TEST CLASS (JUnit 5)
    - Tạo một lớp kiểm thử ứng dụng JUnit 5 tên là `LoyaltyPointCalculatorTest`.
    - Thiết kế các phương thức kiểm thử độc lập, đặt tên trực quan bằng tiếng Anh chỉ rõ mục tiêu test ứng với ít nhất 5 kịch bản biên sau:
    1. Đơn hàng ngày thường, khách STANDARD (Ví dụ: 250,000 VNĐ -> 2 điểm).
    2. Đơn hàng cuối tuần, khách STANDARD (Ví dụ: 300,000 VNĐ -> 3 điểm gốc * 2 = 6 điểm).
    3. Đơn hàng ngày thường, khách VIP (Ví dụ: 500,000 VNĐ -> 5 điểm gốc + 20% = 6 điểm).
    4. Đơn hàng cuối tuần, khách VIP phát sinh điểm thập phân để kiểm tra làm tròn xuống (Ví dụ: 100,000 VNĐ -> 1 điểm gốc * 2 ngày cuối tuần = 2 điểm. Cộng 20% VIP = 2.4 điểm -> Làm tròn xuống còn 2 điểm).
    5. Trường hợp biên dị biệt: Số tiền đơn hàng âm hoặc bằng 0 để assert ngoại lệ `IllegalArgumentException`.

    Quy định định dạng phản hồi: Chỉ cung cấp đúng 2 khối code block (1 khối code Java cho lớp Calculator nghiệp vụ, 1 khối code Java cho lớp JUnit 5 Test). Không giải thích hoặc thêm văn bản dông dài nằm ngoài 2 code block này.
3. Nhật Ký Phản Hồi Từ AI (Text Log Kiểm Chứng Thực Tế)
    Java
    /**
    * Lớp xử lý nghiệp vụ tính toán điểm thưởng tích lũy (Loyalty Points) cho hệ thống TechShop.
    * Đáp ứng các tiêu chuẩn Clean Code, bảo mật đầu vào và cấu trúc xử lý dữ liệu Java 17.
    */
    public class LoyaltyPointCalculator {

        /**
        * Tính toán tổng số điểm thưởng tích lũy cuối cùng dựa trên giá trị hóa đơn và các ưu đãi đi kèm.
        * <p>
        * Cơ chế xử lý logic tuân thủ các quy tắc sau:
        * 1. Quy đổi 100,000 VNĐ = 1 điểm thưởng cơ sở (Làm tròn xuống).
        * 2. Nhân đôi (x2) điểm thưởng nếu giao dịch diễn ra vào ngày cuối tuần.
        * 3. Cộng thêm 20% vào số điểm cuối cùng nếu khách hàng có phân hạng VIP (Làm tròn xuống thành số nguyên).
        * </p>
        *
        * @param orderAmount  Tổng giá trị tiền của hóa đơn thanh toán (VND)
        * @param isWeekend    Trạng thái ngày giao dịch (true: Thứ 7/Chủ Nhật, false: Ngày thường)
        * @param isVip        Hạng thành viên của tài khoản khách hàng (true: hạng VIP, false: STANDARD)
        * @return Tổng số điểm thưởng nguyên vẹn cuối cùng khách hàng tích lũy được (int)
        * @throws IllegalArgumentException Nếu giá trị đơn hàng đầu vào hợp lệ nhỏ hơn hoặc bằng 0
        */
        public int calculatePoints(double orderAmount, boolean isWeekend, boolean isVip) {
            // Kiểm tra điều kiện phòng ngự đầu vào (Defensive Programming)
            if (orderAmount <= 0) {
                throw new IllegalArgumentException("Giá trị hóa đơn không hợp lệ. Số tiền phải lớn hơn 0 VNĐ.");
            }

            // Bước 1: Tính toán số điểm tích lũy cơ sở dựa trên tỷ lệ quy đổi 100,000 VNĐ = 1 điểm
            int points = (int) (orderAmount / 100000);

            // Bước 2: Áp dụng hệ số nhân đôi nếu giao dịch phát sinh vào ngày cuối tuần
            if (isWeekend) {
                points = points * 2;
            }

            // Bước 3: Áp dụng mức cộng thêm 20% cho đối tượng thành viên VIP
            if (isVip) {
                // Ép kiểu trực tiếp về int giúp tự động loại bỏ phần thập phân phát sinh, thực hiện làm tròn xuống
                points = (int) (points * 1.2);
            }

            return points;
        }
    }
    Java
    import org.junit.jupiter.api.BeforeEach;
    import org.junit.jupiter.api.DisplayName;
    import org.junit.jupiter.api.Test;
    import static org.junit.jupiter.api.Assertions.*;

    /**
    * Lớp kiểm thử đơn vị JUnit 5 bảo phủ toàn bộ các kịch bản biên và logic
    * tính toán điểm thưởng tích lũy thuộc lớp LoyaltyPointCalculator.
    */
    class LoyaltyPointCalculatorTest {

        private LoyaltyPointCalculator calculator;

        @BeforeEach
        void setUp() {
            calculator = new LoyaltyPointCalculator();
        }

        @Test
        @DisplayName("Kịch bản 1: Tính điểm ngày thường cho khách hàng phân hạng STANDARD")
        void testCalculatePoints_RegularDay_StandardCustomer() {
            // Đơn hàng 250,000 VNĐ -> 2 điểm gốc, không có hệ số nhân hay cộng thêm
            int actualPoints = calculator.calculatePoints(250000, false, false);
            assertEquals(2, actualPoints, "Khách hàng thông thường mua ngày thường chi tiêu 250k phải nhận về 2 điểm.");
        }

        @Test
        @DisplayName("Kịch bản 2: Tính điểm ngày cuối tuần cho khách hàng phân hạng STANDARD")
        void testCalculatePoints_Weekend_StandardCustomer() {
            // Đơn hàng 300,000 VNĐ -> 3 điểm gốc. Nhân đôi ngày cuối tuần = 6 điểm
            int actualPoints = calculator.calculatePoints(300000, true, false);
            assertEquals(6, actualPoints, "Khách hàng mua ngày cuối tuần phải được nhân đôi tổng điểm tích lũy.");
        }

        @Test
        @DisplayName("Kịch bản 3: Tính điểm ngày thường cho khách hàng phân hạng thành viên VIP")
        void testCalculatePoints_RegularDay_VipCustomer() {
            // Đơn hàng 500,000 VNĐ -> 5 điểm gốc. Thêm 20% đặc quyền VIP (5 * 1.2) = 6 điểm
            int actualPoints = calculator.calculatePoints(500000, false, true);
            assertEquals(6, actualPoints, "Khách hàng VIP mua ngày thường phải được cộng thêm 20% tổng số điểm tích lũy.");
        }

        @Test
        @DisplayName("Kịch bản 4: Tính điểm ngày cuối tuần cho khách VIP - Kiểm tra cơ chế làm tròn xuống")
        void testCalculatePoints_Weekend_VipCustomer_TruncationCheck() {
            // Đơn hàng 100,000 VNĐ -> 1 điểm gốc. Cuối tuần x2 = 2 điểm. 
            // Thêm 20% VIP: 2 * 1.2 = 2.4 điểm -> Hệ thống làm tròn xuống hoàn toàn phải bằng 2 điểm.
            int actualPoints = calculator.calculatePoints(100000, true, true);
            assertEquals(2, actualPoints, "Điểm số lẻ phát sinh từ ưu đãi phần trăm VIP phải được tự động làm tròn xuống số nguyên.");
        }

        @Test
        @DisplayName("Kịch bản 5: Phát hiện đơn hàng có giá trị âm hoặc bằng 0 - Ném ngoại lệ hợp lệ")
        void testCalculatePoints_InvalidAmount_ThrowsException() {
            // Đơn hàng bằng 0 VNĐ
            IllegalArgumentException exceptionZero = assertThrows(IllegalArgumentException.class, () -> {
                calculator.calculatePoints(0, false, false);
            }, "Đơn hàng bằng 0 VNĐ phải bị coi là không hợp lệ và ném lỗi.");
            assertTrue(exceptionZero.getMessage().contains("Số tiền phải lớn hơn 0 VNĐ."));

            // Đơn hàng âm giá trị
            IllegalArgumentException exceptionNegative = assertThrows(IllegalArgumentException.class, () -> {
                calculator.calculatePoints(-150000, true, true);
            }, "Đơn hàng có số tiền âm phải bị chặn ngay từ luồng kiểm tra biên.");
            assertTrue(exceptionNegative.getMessage().contains("Giá trị hóa đơn không hợp lệ."));
        }
    }