# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Cuộc trò chuyện với AI

### Prompt

Hãy giải thích ngắn gọn logic của hàm Java `checkLevel(int points)` dưới đây. Mô tả rõ điều kiện rẽ nhánh `if`, giá trị trả về trong từng trường hợp và ý nghĩa nghiệp vụ của các mức thành viên "VIP" và "Standard".

```java
public class MemberCheck {

    public static String checkLevel(int points) {

        if (points >= 1000) {

            return "VIP";

        }

        return "Standard";

    }

}
```

---

### Phản hồi của AI

Hàm `checkLevel(int points)` được sử dụng để xác định hạng thành viên của khách hàng dựa trên số điểm tích lũy.

- Nếu `points >= 1000`, điều kiện `if` đúng và hàm trả về `"VIP"`. Điều này có nghĩa là khách hàng đạt từ 1000 điểm trở lên sẽ được xếp vào hạng thành viên VIP.
- Nếu `points < 1000`, điều kiện `if` không thỏa mãn nên hàm trả về `"Standard"`. Điều này có nghĩa là khách hàng chưa đủ điều kiện để trở thành thành viên VIP và được xếp vào hạng tiêu chuẩn.

Tóm lại, hàm chỉ có một điều kiện rẽ nhánh: **từ 1000 điểm trở lên là "VIP", còn dưới 1000 điểm là "Standard"**.