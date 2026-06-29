# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng

### Input

- Tổng tiền đơn hàng.
- Ngày mua hàng.
- Loại khách hàng (VIP hoặc thường).

### Output

- Tổng điểm thưởng của khách hàng.

### Luồng xử lý

```text
Nhập thông tin đơn hàng
        │
        ▼
Tính điểm = Tổng tiền / 100000
        │
        ▼
Cuối tuần?
   ┌────┴────┐
  Có        Không
   │           │
Nhân đôi      Giữ nguyên
   │
   ▼
Khách VIP?
   ┌────┴────┐
  Có        Không
   │           │
+20%        Giữ nguyên
   │
   ▼
Trả về điểm thưởng
```

---

## 2. Workflow / Mega-Prompt

```text
Đóng vai Senior Java Developer.

Hãy xây dựng module Loyalty Points với các yêu cầu:

- Cứ 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi điểm.
- Khách VIP được cộng thêm 20% sau khi áp dụng các ưu đãi.
- Nếu tổng tiền âm thì ném IllegalArgumentException.

Yêu cầu AI:
1. Sinh class Java tính điểm thưởng.
2. Thêm Javadoc đầy đủ.
3. Viết Unit Test bằng JUnit 5, bao gồm các trường hợp:
   - Đơn hàng bình thường.
   - Cuối tuần.
   - Khách VIP.
   - Cuối tuần + VIP.
   - Tổng tiền âm.

Chỉ trả về:
- Mã nguồn Java.
- JUnit Test.
```

---

## 3. Minh chứng (Text Log)

### User

```text
Đóng vai Senior Java Developer và sinh class Java tính điểm Loyalty Points theo yêu cầu trên, có Javadoc và Unit Test.
```

### AI

```text
Đã tạo:
- Class LoyaltyPointCalculator.
- Javadoc cho các phương thức.
- Unit Test với các trường hợp:
  + Đơn hàng thường.
  + Đơn hàng cuối tuần.
  + Khách VIP.
  + Cuối tuần + VIP.
  + Giá trị đơn hàng âm (IllegalArgumentException).
```