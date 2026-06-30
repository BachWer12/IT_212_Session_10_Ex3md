# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống (Mức độ: Giỏi)

## 1. Prompt đã thiết kế

```
Bạn là một **System Analyst** có kinh nghiệm trong việc phân tích mã nguồn và rút ra các quy tắc nghiệp vụ (Business Rules). 
Hệ thống đã index đoạn code sau từ lớp `CartService.java`:

```java
@Service
public class CartService {
    @Autowired
    private CartRepository cartRepository;
    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }
        cartRepository.save(item);
    }
}
```

**Yêu cầu:**
1. **Chỉ ra lỗ hổng logic** trong mã nguồn trên (không phải lỗi cú pháp). Gợi ý: biến `quantity` có thể là âm hoặc vượt quá tồn kho (`Product.Stock`).
2. **Xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)"** theo chuẩn SRS mà bộ phận Dev có thể sử dụng để viết bản vá. Mỗi quy tắc nên được prezented dưới dạng:
   - **Rule ID:** (ví dụ: BR-CART-01)
   - **Mô tả:** câu mô tả ngắn gọn, rõ ràng.
   - **Nguyên nhân:** tại sao quy tắc này cần thiết (ảnh hưởng đến dữ liệu, bảo mật, trải nghiệm người dùng).
   - **Ứng dụng:** nơi cần áp dụng (ví dụ: trong phương thức `addToCart` trước khi lưu).

**Định dạng đầu ra:** Sử dụng Markdown với một bảng hoặc danh sách có numbering cho các Business Rules.
```

## 2. Minh chứng thực tế (log trò chuyện với AI)

> **AI Response** (sau khi nhận prompt trên)

### Lỗ hổng logic được phát hiện

1. **Số lượng (`quantity`) âm:** Không có kiểm tra xem `quantity` có lớn hơn 0 không. Nếu truyền giá trị âm, phương thức sẽ giảm số lượng sản phẩm trong giỏ hàng (hoặc làm tổng số lượng âm), dẫn tới dữ liệu không hợp lệ.
2. **Vượt quá tồn kho:** Mã không kiểm tra xem `quantity` (hoặc `item.getQuantity() + quantity`) có vượt quá `product.getStock()` không. Điều này có thể gây ra tình trạng đặt hàng vượt quá số lượng tồn thực tế, dẫn tới thiếu hàng khi giao hàng.
3. **Không xử lý trường hợp tồn kho bằng 0:** Nếu sản phẩm có `stock = 0`, vẫn cho phép thêm vào giỏ hàng.

### Danh sách Business Rules (Bảo vệ khỏi các lỗ hổng trên)

| Rule ID | Mô tả | Nguyên nhân | Ứng dụng |
|---------|-------|-------------|----------|
| **BR-CART-01** | `quantity` phải là số nguyên dương (> 0). | Ngăn chặn việc giảm hoặc đưa vào giỏ hàng số lượng âm, gây lỗi logic và ảnh hưởng tới tổng tiền. | Trong phương thức `addToCart`, trước khi truy cập `productRepository`, kiểm tra `if (quantity <= 0) throw new IllegalArgumentException("Quantity must be greater than zero");` |
| **BR-CART-02** | Tổng số lượng của một sản phẩm trong giỏ hàng (`item.getQuantity() + quantity_added`) không được vượt quá số lượng tồn kho hiện tại (`product.getStock()`). | Đảm bảo đơn hàng chỉ được chấp nhận khi có đủ hàng trong kho, tránh tình trạng oversell. | Sau khi lấy `product`, tính `requestedQuantity = (item != null) ? item.getQuantity() + quantity : quantity; if (requestedQuantity > product.getStock()) throw new InsufficientStockException("Not enough stock for product " + product.getId());` |
| **BR-CART-03** | Nếu `product.getStock() == 0`, không cho phép thêm sản phẩm vào giỏ hàng. | Khi hết hàng, không cho người dùng thêm vào giỏ hàng để tránh pérdida và혼란. | Kết hợp với BR-CART-02 (vì `requestedQuantity > 0` sẽ luôn > 0 khi stock = 0). Hoặc thêm kiểm tra rõ ràng: `if (product.getStock() == 0) throw new OutOfStockException("Product is out of stock");` |
| **BR-CART-04** | Khi cập nhật số lượng của một mục đã tồn tại trong giỏ hàng, nuova số lượng phải được kiểm tra lại đối với tồn kho (tương tự BR-CART-02). | Đảm bảo thao tác tăng lượng cũng không vượt quá tồn kho. | Áp dụng same check như BR-CART-02 sau khi tính toán `newQuantity = item.getQuantity() + quantity`. |

> **Ghi đè phương thức (gợi ý sửa)**  
> Sau khi có các règle trên, phương thức `addToCart` có thể được viết lại như sau (được AI cũng gợi ý trong phần trả lời):

```java
public void addToCart(Long userId, Long productId, int quantity) {
    if (quantity <= 0) {
        throw new IllegalArgumentException("Quantity must be greater than zero");
    }
    Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
    if (product.getStock() == 0) {
        throw new OutOfStockException("Product is out of stock");
    }
    CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
    int newQuantity = (item != null) ? item.getQuantity() + quantity : quantity;
    if (newQuantity > product.getStock()) {
        throw new InsufficientStockException(
                String.format("Requested quantity %d exceeds available stock %d for product %d",
                        newQuantity, product.getStock(), product.getId()));
    }
    if (item == null) {
        item = new CartItem(userId, productId, newQuantity);
    } else {
        item.setQuantity(newQuantity);
    }
    cartRepository.save(item);
}
```

--- 

*Đây là bản sao chép trực tiếp từ nhật ký trò chuyện với AI (đã được làm sạch để hiển thị dưới dạng Markdown).*