# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Cuộc trò chuyện với AI

### Prompt

Hãy kiểm tra đoạn code Java dưới đây theo góc độ **logic nghiệp vụ**, không chỉ kiểm tra lỗi cú pháp. Đặc biệt, hãy xem xét trường hợp `amount <= 0` (giá trị bằng 0 hoặc số âm), giải thích vì sao đây là rủi ro và chỉnh sửa lại hàm để chỉ tính thuế VAT 10% khi `amount > 0`. Nếu giá trị đầu vào không hợp lệ (`amount <= 0`), hãy xử lý bằng cách ném ra `IllegalArgumentException`.

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}
```

---

### Phản hồi của AI

Đoạn code trên không có lỗi cú pháp và có thể biên dịch bình thường. Tuy nhiên, xét theo logic nghiệp vụ thì vẫn tồn tại một vấn đề.

Hiện tại hàm `calculateVAT()` luôn tính `amount * 0.1`, kể cả khi `amount` bằng 0 hoặc là số âm. Trong thực tế, giá trị hóa đơn phải lớn hơn 0 thì mới hợp lệ để tính thuế VAT. Nếu không kiểm tra điều kiện này, chương trình có thể trả về giá trị thuế âm hoặc bằng 0, dẫn đến sai nghiệp vụ.

Có thể sửa lại như sau:

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0.");
        }

        return amount * 0.1;
    }

}
```

Đoạn mã trên sẽ đảm bảo chỉ tính thuế khi giá trị hóa đơn hợp lệ (`amount > 0`). Nếu dữ liệu đầu vào không hợp lệ, chương trình sẽ báo lỗi bằng `IllegalArgumentException`.