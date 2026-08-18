# BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số (Mức độ Giỏi)

---

## Phân tích các lỗi logic và điểm yếu

Đoạn mã nguồn ban đầu của lập trình viên tập sự vi phạm nghiêm trọng các nguyên tắc về **Lập trình phòng thủ (Defensive Programming)** và cơ chế hoạt động của Spring AI Function Calling, dẫn đến các lỗ hổng hệ thống sau:

```java
// Mã nguồn ban đầu chứa nhiều lỗ hổng
@Service
public class BookingService {

    @Tool(description = "Kiểm tra phòng trống khách sạn")
    public String getRoomAvailability(String checkIn, String checkOut, String roomType) {
        LocalDate start = LocalDate.parse(checkIn);
        LocalDate end = LocalDate.parse(checkOut);

        if (start.isAfter(end)) {
            throw new IllegalArgumentException("Ngày nhận phòng không thể sau ngày trả phòng.");
        }

        boolean isAvailable = "Deluxe".equalsIgnoreCase(roomType);
        return isAvailable ? "Còn phòng trống" : "Hết phòng";
    }
}
```

### 1. Lỗi `NullPointerException` (NPE) khi khách hàng cung cấp thiếu tham số
* **Nguyên nhân:** LLM trích xuất dữ liệu từ tin nhắn người dùng theo dạng best-effort. Nếu người dùng hỏi: *"Khách sạn còn phòng Deluxe từ ngày 20/08 không?"* (thiếu ngày checkout), LLM sẽ gọi Tool và truyền `checkOut = null` hoặc `roomType = null`.
* **Tác động:** Việc gọi trực tiếp `LocalDate.parse(checkOut)` khi `checkOut == null` hoặc `"Deluxe".equalsIgnoreCase(roomType)` khi `roomType == null` sẽ gây ra lỗi `NullPointerException` ngay tại dòng đầu tiên của hàm.

### 2. Lỗi `DateTimeParseException` do ảo tưởng định dạng ngày tháng
* **Nguyên nhân:** LLM có thể trích xuất tham số ngày ở các dạng không chuẩn ISO-8601 như `"15-07-2026"`, `"20/07/2026"`, `"Tomorrow"`, hoặc một ngày không tồn tại (như `"2026-02-30"`).
* **Tác động:** Hàm `LocalDate.parse()` mặc định chỉ chấp nhận định dạng ISO `yyyy-MM-dd`. Khi nhận chuỗi khác định dạng, Java sẽ ném ra lỗi `DateTimeParseException`.

### 3. Ngắt sập luồng API hệ thống (HTTP 500) do ném Unhandled Exception
* **Nguyên nhân:** Đoạn mã cũ trực tiếp ném ra `throw new IllegalArgumentException(...)` khi `start.isAfter(end)`. 
* **Tác động trong Spring AI Engine:** Khi một Tool được invoke bởi Spring AI ném ra Exception, Spring AI Engine sẽ coi đây là lỗi hệ thống nghiêm trọng và hủy bỏ luồng gọi hàm (`ToolExecutionException`). Ứng dụng Spring Boot sẽ trả về phản hồi **HTTP 500 Internal Server Error** cho client, ngắt đứt phiên trò chuyện thay vì cho phép AI nhận biết lỗi và tương tác tiếp với người dùng.

### 4. Sử dụng tham số String thô (Primitive Parameter Antipattern)
* **Nguyên nhân:** Hàm nhận 3 biến String rời rạc (`String checkIn, String checkOut, String roomType`).
* **Tác động:** Spring AI khi tự động tạo JSON Schema cho OpenAI/Gemini/Claude từ các tham số thô sẽ thiếu thông tin mô tả chi tiết từng thuộc tính, làm giảm khả năng trích xuất chính xác tham số của LLM.

---

## Giải trình giải pháp validate dữ liệu phòng thủ

Để giải quyết triệt để các rủi ro trên và đảm bảo hệ thống đạt tiêu chuẩn doanh nghiệp (Production-ready), chúng ta áp dụng các kỹ thuật lập trình phòng thủ như sau:

### 1. Đóng gói DTO với Java Record (`RoomCheckRequest` & `RoomCheckResponse`)
* **`RoomCheckRequest` (Input DTO):** Đóng gói tất cả tham số đầu vào vào một Java Record duy nhất. Điều này giúp Spring AI tạo ra JSON Schema dạng Object với tên thuộc tính và kiểu dữ liệu rõ ràng gửi cho LLM.
* **`RoomCheckResponse` (Output DTO):** Đóng gói kết quả trả về gồm:
  * `boolean isSuccess`: Cờ báo hiệu Tool xử lý tham số hợp lệ hay bị lỗi validation.
  * `boolean isAvailable`: Cờ báo hiệu phòng còn trống hay đã hết.
  * `double pricePerNight`: Đơn giá mỗi đêm.
  * `String message`: Thông điệp phản hồi chi tiết (chứa lý do lỗi hoặc kết quả đặt phòng).

### 2. Chiến lược Validate dữ liệu nhiều tầng (Multi-tier Validation)
* **Tầng 1 - Null & Blank Check:** Kiểm tra đối tượng request và từng trường string trước khi thao tác (`isNull` hoặc `isBlank()`).
* **Tầng 2 - Regex Pattern Check:** Sử dụng Regular Expression `^\d{4}-\d{2}-\d{2}$` để kiểm tra hình thức chuỗi ngày trước khi đưa vào hàm parse của Java.
* **Tầng 3 - Safe Date Parsing (Try-Catch Block):** Bọc hàm `LocalDate.parse()` trong khối `try-catch` để bắt lỗi `DateTimeParseException` đối với các ngày không có trong thực tế (như ngày 30/02).
* **Tầng 4 - Business Rules Check:** Kiểm tra logic nhận/trả phòng: `start` không được sau `end`, và khách phải ở tối thiểu 1 đêm (`start` không trùng `end`).

### 3. Nguyên tắc "Zero Exception Leakage" (Không để lọt Exception ra ngoài)
* Thay vì `throw new Exception()`, mọi lỗi validation hoặc lỗi nghiệp vụ đều được bắt lại và đóng gói thành một đối tượng `RoomCheckResponse` với `isSuccess = false` và thông điệp hướng dẫn rõ ràng.
* Khi LLM nhận được response có `isSuccess = false`, nhờ vào cơ chế Re-Act (Reasoning + Acting) của Spring AI, LLM sẽ đọc `message` lỗi và đóng vai trợ lý thông minh để nhắn lại cho khách hàng: *"Ngày nhận phòng không thể sau ngày trả phòng, quý khách vui lòng cung cấp lại thông tin ngày nhận phòng đúng ạ!"*.

---

## Mã nguồn Java sau khi refactor thành công

### 1. Java Record DTO Đầu vào (`RoomCheckRequest.java`)

```java
package com.rikkei.dto;

import org.springframework.ai.tool.annotation.ToolParam;

/**
 * Record đóng gói các tham số đầu vào cho Tool getRoomAvailability.
 */
public record RoomCheckRequest(
        @ToolParam(description = "Ngày nhận phòng, định dạng yyyy-MM-dd (Ví dụ: 2026-08-19)")
        String checkIn,

        @ToolParam(description = "Ngày trả phòng, định dạng yyyy-MM-dd (Ví dụ: 2026-08-22)")
        String checkOut,

        @ToolParam(description = "Loại phòng khách muốn đặt (ví dụ: Deluxe, Standard, Suite)")
        String roomType
) {}
```

### 2. Java Record DTO Đầu ra (`RoomCheckResponse.java`)

```java
package com.rikkei.dto;

/**
 * Record đóng gói kết quả phản hồi an toàn từ Tool getRoomAvailability.
 */
public record RoomCheckResponse(
        boolean isSuccess,
        boolean isAvailable,
        double pricePerNight,
        String message
) {
    // Factory method tiện ích cho trường hợp thất bại / lỗi validation
    public static RoomCheckResponse error(String errorMessage) {
        return new RoomCheckResponse(false, false, 0.0, errorMessage);
    }

    // Factory method tiện ích cho trường hợp xử lý thành công
    public static RoomCheckResponse success(boolean isAvailable, double pricePerNight, String message) {
        return new RoomCheckResponse(true, isAvailable, pricePerNight, message);
    }
}
```

### 3. Java Service triển khai Tool an toàn (`BookingService.java`)

```java
package com.rikkei.service;

import com.rikkei.dto.RoomCheckRequest;
import com.rikkei.dto.RoomCheckResponse;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

@Service
public class BookingService {

    // Regex kiểm tra định dạng chuẩn ISO-8601: yyyy-MM-dd
    private static final Pattern DATE_PATTERN = Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE;

    @Tool(description = "Kiểm tra tình trạng phòng trống và đơn giá của khách sạn dựa trên thông tin ngày nhận phòng (checkIn), ngày trả phòng (checkOut) và loại phòng (roomType). Trả về phản hồi chi tiết bao gồm trạng thái xử lý, phòng khả dụng và thông điệp hướng dẫn.")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {
        // Step 1: Kiểm tra null an toàn đối với đối tượng Request
        if (request == null) {
            return RoomCheckResponse.error("Lỗi hệ thống: Đối tượng thông tin yêu cầu (request) bị null.");
        }

        String checkInStr = request.checkIn();
        String checkOutStr = request.checkOut();
        String roomType = request.roomType();

        // Step 2: Validation kiểm tra thiếu tham số (Null & Blank Check)
        if (checkInStr == null || checkInStr.isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin: Ngày nhận phòng (checkIn) chưa được cung cấp. Vui lòng hỏi lại khách hàng.");
        }

        if (checkOutStr == null || checkOutStr.isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin: Ngày trả phòng (checkOut) chưa được cung cấp. Vui lòng hỏi lại khách hàng.");
        }

        if (roomType == null || roomType.isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin: Loại phòng (roomType) chưa được cung cấp. Vui lòng hỏi khách chọn loại phòng nào (Deluxe, Standard, Suite).");
        }

        // Step 3: Validation kiểm tra cấu trúc định dạng ngày (Regex check)
        if (!DATE_PATTERN.matcher(checkInStr.trim()).matches()) {
            return RoomCheckResponse.error("Lỗi định dạng: Ngày nhận phòng ('" + checkInStr + "') không đúng định dạng yyyy-MM-dd. Hãy đính chính với khách hàng.");
        }

        if (!DATE_PATTERN.matcher(checkOutStr.trim()).matches()) {
            return RoomCheckResponse.error("Lỗi định dạng: Ngày trả phòng ('" + checkOutStr + "') không đúng định dạng yyyy-MM-dd. Hãy đính chính với khách hàng.");
        }

        // Step 4: Safe Parse ngày tháng (Bắt lỗi ngày không có trong thực tế như 30/02)
        LocalDate start;
        LocalDate end;
        try {
            start = LocalDate.parse(checkInStr.trim(), DATE_FORMATTER);
            end = LocalDate.parse(checkOutStr.trim(), DATE_FORMATTER);
        } catch (DateTimeParseException e) {
            return RoomCheckResponse.error("Lỗi ngày tháng: Ngày cung cấp không hợp lệ trong thực tế (Ví dụ ngày 30/02 hoặc 31/04).");
        }

        // Step 5: Validation kiểm tra Logic nghiệp vụ (Business Rules Check)
        if (start.isAfter(end)) {
            return RoomCheckResponse.error("Lỗi nghiệp vụ: Ngày nhận phòng (" + checkInStr + ") không thể sau ngày trả phòng (" + checkOutStr + "). Hãy nhờ khách hàng đính chính lại.");
        }

        if (start.isEqual(end)) {
            return RoomCheckResponse.error("Lỗi nghiệp vụ: Ngày nhận phòng và ngày trả phòng không thể trùng nhau. Thời gian lưu trú tối thiểu là 1 đêm.");
        }

        // Step 6: Xử lý logic tra cứu nghiệp vụ (Giả lập database check)
        String normalizedRoomType = roomType.trim();
        boolean isAvailable;
        double pricePerNight;

        if ("Deluxe".equalsIgnoreCase(normalizedRoomType)) {
            isAvailable = true;
            pricePerNight = 120.0;
        } else if ("Standard".equalsIgnoreCase(normalizedRoomType)) {
            isAvailable = true;
            pricePerNight = 80.0;
        } else if ("Suite".equalsIgnoreCase(normalizedRoomType)) {
            isAvailable = false; // Hết phòng
            pricePerNight = 250.0;
        } else {
            return RoomCheckResponse.error("Loại phòng '" + roomType + "' không tồn tại trong hệ thống. Các loại phòng khả dụng: Deluxe, Standard, Suite.");
        }

        // Step 7: Trả về kết quả thành công an toàn
        String successMessage = isAvailable
                ? "Còn phòng " + normalizedRoomType + " từ " + checkInStr + " đến " + checkOutStr + " với giá $" + pricePerNight + "/đêm."
                : "Phòng " + normalizedRoomType + " đã hết phòng trong khoảng thời gian từ " + checkInStr + " đến " + checkOutStr + ".";

        return RoomCheckResponse.success(isAvailable, pricePerNight, successMessage);
    }
}
```

---

## Bảng so sánh luồng xử lý trước và sau Refactor

| Kịch bản sự cố | Luồng xử lý cũ (Chưa refactor) | Luồng xử lý mới (Đã refactor an toàn) |
| :--- | :--- | :--- |
| **Khách quên nói ngày Checkout** | `checkOut = null` $\rightarrow$ Nổ `NullPointerException` $\rightarrow$ API sập **HTTP 500** | Trả về `RoomCheckResponse(isSuccess=false, message="Thiếu thông tin: Ngày trả phòng...")` $\rightarrow$ AI đọc và hỏi lại khách hàng nhẹ nhàng. |
| **LLM truyền "15/08/2026"** | Nổ `DateTimeParseException` $\rightarrow$ API sập **HTTP 500** | Regex & catch fail $\rightarrow$ Trả về `isSuccess=false` với mô tả lỗi định dạng $\rightarrow$ AI tự điều chỉnh định dạng hoặc hỏi lại. |
| **Khách chọn check-in 25/08, check-out 20/08** | Nổ `IllegalArgumentException` $\rightarrow$ API sập **HTTP 500** | Trả về `isSuccess=false` kèm lý do ngày nhận phòng sau ngày trả phòng $\rightarrow$ AI nhờ khách sửa lại ngày. |
| **An toàn hệ thống Spring AI** | Nguy cơ sập ứng dụng cao khi LLM hallucinate | **Zero Exception Leakage**, ứng dụng hoạt động 24/7 ổn định tuyệt đối. |
