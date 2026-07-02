# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn (Session 11)

## Phần 1: Lý do prompt cũ thất bại

Prompt cũ — "Tìm lỗi và sửa code giúp tôi" — thất bại vì:

- **Không có Context nghiệp vụ:** AI không biết luật "đơn từ 500.000 trở lên (>=) được freeship". Nếu không có chuẩn để đối chiếu, AI xem `> 500000` là một biểu thức hợp lệ về cú pháp và không coi đó là lỗi.
- **Lỗi logic ≠ lỗi cú pháp:** Đây là lỗi nghiệp vụ (sai toán tử `>` thay vì `>=`), code vẫn biên dịch và chạy bình thường. AI không có cách nào phát hiện nếu không biết hành vi đúng phải là gì.
- **AI mặc định tối ưu hình thức:** Thiếu định hướng, AI làm việc dễ thấy nhất — rút gọn if-else thành toán tử 3 ngôi — mà bỏ qua bản chất sai của điều kiện. Kết quả: code "đẹp hơn" nhưng vẫn sai nghiệp vụ.

## Phần 2: Prompt nâng cao (cung cấp Business Rule)

```text
# VAI TRÒ:
Bạn là Senior Java Developer kiêm QA nghiệp vụ, chuyên rà soát code đối chiếu với đặc tả nghiệp vụ và refactor theo Clean Code.

# MỤC TIÊU:
Kiểm tra hàm tính điều kiện Freeship, đối chiếu với Business Rule để tìm lỗi LOGIC (không chỉ lỗi cú pháp), sửa đúng, rồi refactor gọn theo Clean Code.

# NGỮ CẢNH:
Hệ thống TechShop. Business Rule bắt buộc:
"Đơn hàng có tổng giá trị TỪ 500.000 VNĐ TRỞ LÊN (>=) thì được freeship."
Code hiện tại: if (order.getTotalAmount() > 500000) { ... }
Khách hàng khiếu nại: đơn tròn 500.000 VNĐ vẫn bị thu phí ship.

# RÀNG BUỘC:
- Đối chiếu code với Business Rule ở trên, chỉ rõ lỗi toán tử so sánh (> đáng lẽ phải là >=) và giải thích hậu quả nghiệp vụ.
- Sửa đúng điều kiện thành >= theo luật nghiệp vụ.
- Refactor toàn bộ hàm: loại bỏ if-else thừa, code sạch, dễ đọc, giữ đúng hành vi nghiệp vụ mong muốn.
- Không được bỏ qua lỗi logic để chỉ làm đẹp hình thức.

# ĐỊNH DẠNG:
Trước tiên nêu ngắn gọn lỗi phát hiện. Sau đó trả về hàm đã sửa + refactor trong một code block Java.
```

## Phần 3: Kết quả Refactor của AI

```java
// Lỗi phát hiện: điều kiện dùng '>' thay vì '>=', 
// khiến đơn tròn 500.000 VNĐ không được freeship — sai Business Rule.
// Đã sửa thành '>=' và refactor bỏ if-else thừa.

private static final long FREESHIP_THRESHOLD = 500000L;

/**
 * Kiểm tra đơn hàng có đủ điều kiện freeship hay không.
 * Business Rule: đơn từ 500.000 VNĐ trở lên (>=) được freeship.
 *
 * @param order Đơn hàng cần kiểm tra.
 * @return true nếu đơn được freeship.
 */
public boolean isFreeship(Order order) {
    return order.getTotalAmount() >= FREESHIP_THRESHOLD;
}
```
