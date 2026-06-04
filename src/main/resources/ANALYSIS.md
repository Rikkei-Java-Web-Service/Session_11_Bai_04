# Bài 4: Phân tích tác động của các loại độ phủ mã nguồn

## Phần 1 - Phân tích Logic

### 1. Tại sao Line Coverage cao (90%) nhưng vẫn có nhiều bug logic?

**Line Coverage** chỉ đo lường **số dòng mã được thực thi** trong quá trình chạy test, **không đảm bảo** rằng tất cả các **con đường logic** (logic paths) đã được kiểm tra.

Cụ thể, một dự án có 90% Line Coverage có thể vẫn chứa nhiều bug vì:

1. **Chỉ kiểm tra nhánh "happy path"**: Test chỉ kiểm tra trường hợp thành công (ví dụ: `if (condition)` luôn đúng), bỏ qua nhánh `else` hoặc trường hợp thất bại. Dù dòng `if` được thực thi (tính vào line coverage), nhưng nhánh `false` chưa bao giờ được test.

2. **Thiếu kiểm tra giá trị biên**: Các test có thể chạy qua tất cả các dòng code nhưng không kiểm tra các giá trị biên (boundary values) như `0`, `null`, `Integer.MAX_VALUE`, chuỗi rỗng, v.v.

3. **Thiếu assertion đầy đủ**: Test chạy qua code (tăng line coverage) nhưng không có assertion đủ mạnh để phát hiện kết quả sai. Ví dụ: chỉ kiểm tra "không ném exception" mà không kiểm tra giá trị trả về.

4. **Bỏ qua các tổ hợp điều kiện**: Khi có nhiều điều kiện kết hợp (`&&`, `||`), line coverage chỉ cần chạy qua dòng đó một lần, nhưng không kiểm tra tất cả các tổ hợp true/false.

---

### 2. Phân biệt Line Coverage và Branch Coverage

| Tiêu chí | Line Coverage | Branch Coverage |
|---|---|---|
| **Đo lường** | Số dòng mã được thực thi | Số nhánh điều kiện được thực thi |
| **Đơn vị** | Dòng code (line/statement) | Nhánh (branch) của cấu trúc điều khiển |
| **Mức độ chi tiết** | Thấp - chỉ biết dòng có chạy hay không | Cao - biết mỗi nhánh true/false có được test |
| **Ví dụ** | `if (a && b)` -> chỉ cần chạy 1 lần | Cần test: `a=true,b=true`, `a=true,b=false`, `a=false` |
| **Điểm yếu** | Không phát hiện nhánh chưa test | Không phát hiện thiếu giá trị biên cụ thể |

---

### 3. Tại sao Branch Coverage quan trọng hơn?

Branch Coverage quan trọng hơn Line Coverage vì:

1. **Phát hiện lỗi logic ẩn**: Mỗi nhánh `if/else` đại diện cho một con đường logic khác nhau. Nếu chỉ test nhánh `true` mà bỏ qua nhánh `false`, bug trong nhánh `false` sẽ không bao giờ được phát hiện.

2. **Bao phủ các trường hợp edge case**: Branch Coverage buộc phải test cả hai nhánh của mỗi điều kiện, giúp phát hiện lỗi tại các điểm quyết định (decision points).

3. **Phản ánh chính xác hơn chất lượng test**: Một bộ test với 70% Branch Coverage thường tốt hơn bộ test với 90% Line Coverage nhưng 40% Branch Coverage.

4. **Phù hợp với quy tắc nghiệp vụ**: Các quy tắc nghiệp vụ thường được thể hiện qua các câu lệnh điều kiện. Branch Coverage đảm bảo tất cả quy tắc đã được kiểm thử.

---

### 4. Ví dụ minh họa

#### Ví dụ 1: Hàm tính giảm giá

```java
public double applyDiscount(double price, String memberType) {
    double discount = 0;

    if (memberType.equals("VIP")) {            // Nhánh 1: true/false
        discount = 0.2;                         // Line A
    } else if (memberType.equals("GOLD")) {     // Nhánh 2: true/false
        discount = 0.1;                         // Line B
    }

    return price * (1 - discount);              // Line C
}
```

**Test chỉ đạt Line Coverage cao nhưng Branch Coverage thấp:**

```java
@Test
void testVipDiscount() {
    double result = applyDiscount(100, "VIP");
    assertEquals(80, result);  // Chạy Line A, Line C -> 2/3 lines = 66%
}

@Test
void testGoldDiscount() {
    double result = applyDiscount(100, "GOLD");
    assertEquals(90, result);  // Chạy Line B, Line C -> cộng dồn = 100% Line Coverage
}
```

**Vấn đề**: Đạt 100% Line Coverage nhưng **thiếu trường hợp memberType không phải "VIP" hay "GOLD"** (ví dụ: "SILVER", null, ""). Nhánh "không khớp bất kỳ điều kiện nào" chưa được test.

**Branch Coverage phát hiện**: Nhánh `false` của `else if` chưa được test. Nếu có khách hàng "SILVER", discount = 0, họ trả full giá. Đây có thể là bug nếu nghiệp vụ yêu cầu "SILVER" giảm 5%.

---

#### Ví dụ 2: Hàm xử lý thanh toán

```java
public String processPayment(double amount, boolean hasBalance) {
    String status = "PENDING";

    if (amount > 0 && hasBalance) {         // Điều kiện kết hợp: 4 tổ hợp
        status = "SUCCESS";                  // Line X
        sendNotification();                  // Line Y
    }

    return status;                           // Line Z
}
```

**Test chỉ đạt Line Coverage cao nhưng Branch Coverage thấp:**

```java
@Test
void testSuccessfulPayment() {
    String result = processPayment(100, true);
    assertEquals("SUCCESS", result);
    // Chạy Line X, Y, Z -> 100% Line Coverage!
}
```

**Vấn đề**: Đạt 100% Line Coverage (tất cả các dòng đều chạy) nhưng chỉ test 1/4 tổ hợp điều kiện. Các trường hợp sau chưa được test:
- `amount > 0 && hasBalance = false` → status nên là "PENDING"
- `amount <= 0 && hasBalance = true` → status nên là "PENDING"
- `amount <= 0 && hasBalance = false` → status nên là "PENDING"

**Branch Coverage phát hiện**: Nhánh `false` của `if (amount > 0 && hasBalance)` chưa được test. Nếu hàm `processPayment` có bug trong nhánh false (ví dụ: vô tình vẫn gọi `sendNotification()` khi amount <= 0), Line Coverage sẽ không phát hiện được.

---

## Kết luận

| Metric | Line Coverage 90% | Branch Coverage 70% |
|---|---|---|
| **Ý nghĩa** | 90% dòng code được chạy | 70% nhánh điều kiện được test |
| **Phát hiện bug** | Thấp - bỏ qua nhánh chưa test | Cao - phát hiện logic thiếu |
| **Khuyến nghị** | Cần thiết nhưng chưa đủ | Nên ưu tiên đạt mức cao |

**Khuyến nghị cho dự án:**
1. Kết hợp cả Line Coverage (≥ 80%) VÀ Branch Coverage (≥ 70%).
2. Sử dụng JaCoCo để đo và enforce coverage trong CI/CD pipeline.
3. Code review phải kiểm tra test có cover cả nhánh true và false.
4. Tập trung test các module nghiệp vụ quan trọng với Branch Coverage ≥ 85%.
