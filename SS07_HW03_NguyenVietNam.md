# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

### 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Mã nguồn `ReportGenerator` ban đầu gặp phải các vấn đề nghiêm trọng sau:
*   **Vi phạm nguyên tắc Đơn nhiệm (SRP):** Hàm `gen` thực hiện quá nhiều việc: đọc file, phân tích dữ liệu, lọc dữ liệu, tính toán và ghi file kết quả.
*   **Đặt tên biến không rõ nghĩa:** Các tên biến như `f`, `out`, `r`, `l`, `t`, `p`, `amt`, `w` gây khó hiểu và khó bảo trì.
*   **Hardcoded values:** Các giá trị như dấu phẩy `,`, trạng thái `"COMPLETED"`, và ngưỡng số tiền `100` bị ghi cứng trong code.
*   **Thiếu xử lý ngoại lệ an toàn:** Chỉ khai báo `throws Exception` chung chung. Không sử dụng try-with-resources để tự động đóng các luồng I/O, dẫn đến nguy cơ rò rỉ tài nguyên.
*   **Cấu trúc lồng nhau (Deep Nesting):** Các khối `while`, `if`, `if` lồng nhau khiến mã nguồn khó đọc (Arrow code).
*   **Sử dụng System.out.println:** Không phù hợp cho ứng dụng doanh nghiệp; thiếu thông tin về thời điểm và mức độ nghiêm trọng của log.

---

### 2. Chi tiết nội dung 3 lượt Prompt (Refinement Chain)

#### **Vòng 1: Cải thiện tính ổn định (Robustness)**
> **Prompt:** "Hãy giúp tôi cải thiện tính ổn định cho lớp `ReportGenerator` này. Cụ thể: 1. Sử dụng try-with-resources để quản lý `BufferedReader` và `PrintWriter` an toàn. 2. Thêm kiểm tra null/rỗng cho tham số đầu vào. 3. Xử lý ngoại lệ `IOException` và `NumberFormatException` sao cho nếu một dòng dữ liệu bị lỗi định dạng, chương trình sẽ log cảnh báo, bỏ qua dòng đó và tiếp tục xử lý các dòng khác thay vì dừng toàn bộ chương trình."

#### **Vòng 2: Áp dụng Clean Code & SRP**
> **Prompt:** "Dựa trên code ở bước trước, hãy tái cấu trúc theo nguyên tắc Clean Code và SRP: 1. Tách phương thức `gen` thành các phương thức nhỏ: `readOrders`, `processData`, và `writeReport`. 2. Thay đổi toàn bộ tên biến và phương thức sang CamelCase rõ nghĩa (ví dụ: `f` thành `inputPath`, `t` thành `totalAmount`). 3. Sử dụng Java Stream API để xử lý danh sách thay vì các vòng lặp và if-else lồng nhau."

#### **Vòng 3: Tích hợp Logging & Context Tuning**
> **Prompt:** "Hoàn thiện mã nguồn theo tiêu chuẩn doanh nghiệp: 1. Sử dụng thư viện Lombok với annotation `@Slf4j` để thay thế `System.out.println`. 2. Trích xuất các tham số hardcode (như trạng thái 'COMPLETED', ngưỡng '100') thành các hằng số `static final`. 3. Sử dụng Java 17 Record để đại diện cho đối tượng Order. Đảm bảo mã nguồn chuyên nghiệp, dễ mở rộng."

---

### 3. Mã nguồn Java hoàn chỉnh sau tối ưu

```java
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Lớp xuất báo cáo đơn hàng đã được tối ưu theo tiêu chuẩn Clean Code.
 */
@Slf4j
public class ReportGenerator {

    // Trích xuất các tham số cấu hình thành hằng số
    private static final String COMPLETED_STATUS = "COMPLETED";
    private static final double MIN_AMOUNT_THRESHOLD = 100.0;
    private static final String CSV_SEPARATOR = ",";

    /**
     * Quy trình chính để tạo báo cáo.
     */
    public void generateReport(String inputPath, String outputPath) {
        if (inputPath == null || outputPath == null || inputPath.isBlank() || outputPath.isBlank()) {
            log.error("Input path or output path is invalid.");
            return;
        }

        try {
            List<Order> validOrders = readValidOrders(inputPath);
            double totalAmount = calculateTotal(validOrders);
            List<String> filteredOrderIds = validOrders.stream()
                    .map(Order::id)
                    .collect(Collectors.toList());

            writeReport(outputPath, totalAmount, filteredOrderIds);
            log.info("Report generation completed successfully. Input: {}, Output: {}", inputPath, outputPath);
        } catch (IOException e) {
            log.error("Critical I/O error during report generation: {}", e.getMessage(), e);
        }
    }

    private List<Order> readValidOrders(String path) throws IOException {
        List<Order> orders = new ArrayList<>();
        try (BufferedReader reader = Files.newBufferedReader(Paths.get(path))) {
            String line;
            while ((line = reader.readLine()) != null) {
                parseOrderLine(line).ifPresent(orders::add);
            }
        }
        return orders;
    }

    private Optional<Order> parseOrderLine(String line) {
        if (line == null || line.isBlank()) return Optional.empty();

        try {
            String[] parts = line.split(CSV_SEPARATOR);
            if (parts.length < 3) {
                log.warn("Skipping invalid line (insufficient data): {}", line);
                return Optional.empty();
            }

            String id = parts[0].trim();
            double amount = Double.parseDouble(parts[1].trim());
            String status = parts[2].trim();

            if (COMPLETED_STATUS.equalsIgnoreCase(status) && amount > MIN_AMOUNT_THRESHOLD) {
                return Optional.of(new Order(id, amount, status));
            }
        } catch (NumberFormatException e) {
            log.warn("Skipping line due to invalid amount format: {}", line);
        }
        return Optional.empty();
    }

    private double calculateTotal(List<Order> orders) {
        return orders.stream()
                .mapToDouble(Order::amount)
                .sum();
    }

    private void writeReport(String path, double total, List<String> orderIds) throws IOException {
        try (BufferedWriter writer = Files.newBufferedWriter(Paths.get(path));
             PrintWriter printWriter = new PrintWriter(writer)) {
            
            printWriter.println("Total Amount: " + total);
            orderIds.forEach(id -> printWriter.println("Order ID: " + id));
        }
    }

    /**
     * Đối tượng Order sử dụng Java Record (Java 17+)
     */
    private record Order(String id, double amount, String status) {}
}
```