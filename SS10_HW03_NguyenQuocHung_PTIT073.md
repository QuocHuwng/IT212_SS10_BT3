BÀI 3 – ĐỌC HIỂU CODE & CẬP NHẬT ĐẶC TẢ HỆ THỐNG
1. Prompt thiết kế
# Prompt Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Vai trò (Role)

Bạn là Senior System Analyst và Software Architect có hơn 10 năm kinh nghiệm trong việc phân tích mã nguồn Java Spring Boot, xây dựng tài liệu SRS theo chuẩn IEEE 830 và phát hiện các lỗi nghiệp vụ (Business Logic).

## Mục tiêu (Objective)

Dựa trên đoạn mã nguồn CartService.java đã được hệ thống index, hãy:

1. Phân tích luồng xử lý của phương thức `addToCart()`.
2. Chỉ ra các lỗ hổng logic, rủi ro bảo mật và các trường hợp dữ liệu ngoại lệ (Edge Cases).
3. Xác định những quy tắc nghiệp vụ còn thiếu.
4. Sinh ra danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ vá lỗi và cập nhật tài liệu đặc tả hệ thống.

## Ngữ cảnh (Context)

Hệ thống là một nền tảng thương mại điện tử (Shop AI).

Module: Cart

Chức năng: Thêm sản phẩm vào giỏ hàng.

Đoạn mã nguồn CartService.java đã được hệ thống đọc và phân tích.

Hiện tại phương thức `addToCart()` chỉ:

* Kiểm tra sản phẩm có tồn tại.
* Kiểm tra sản phẩm đã có trong giỏ hàng hay chưa.
* Cộng dồn số lượng nếu sản phẩm đã tồn tại.
* Lưu dữ liệu vào cơ sở dữ liệu.

## Ràng buộc (Constraints)

Bắt buộc phân tích và chỉ ra các lỗ hổng sau:

1. Người dùng nhập `quantity <= 0`.
2. Người dùng nhập số lượng vượt quá tồn kho (Inventory).
3. Tổng số lượng sau khi cộng với số lượng hiện có trong giỏ hàng vượt quá tồn kho.
4. Không kiểm tra trạng thái sản phẩm (Inactive, Out of Stock).
5. Không kiểm tra giới hạn số lượng tối đa cho mỗi lần thêm.
6. Thiếu thông báo lỗi rõ ràng khi vi phạm quy tắc nghiệp vụ.
7. Đề xuất cách xử lý phù hợp cho từng trường hợp.

## Định dạng (Output Format)

Trả kết quả theo cấu trúc:

1. Tổng quan luồng xử lý.
2. Danh sách lỗ hổng logic.
3. Phân tích nguyên nhân và rủi ro.
4. Danh sách Business Rules theo chuẩn SRS.

Mỗi Business Rule gồm các trường:

* Rule ID
* Tên quy tắc
* Mô tả
* Điều kiện áp dụng
* Kết quả mong đợi
* Thông báo lỗi (nếu có)

Trình bày bằng bảng đối với phần Business Rules và sử dụng ngôn ngữ rõ ràng, phù hợp để đưa trực tiếp vào tài liệu SRS.
2. Business Rules do AI sinh ra
# Business Rules (SRS) – Module Cart

## BR-01: Kiểm tra sản phẩm tồn tại

**Mô tả:**
Hệ thống chỉ cho phép thêm sản phẩm còn tồn tại trong cơ sở dữ liệu.

**Điều kiện áp dụng:**
Người dùng thực hiện chức năng thêm vào giỏ hàng.

**Kết quả mong đợi:**
Nếu sản phẩm không tồn tại, hệ thống từ chối yêu cầu và trả về lỗi "Product not found".

---

## BR-02: Kiểm tra số lượng hợp lệ

**Mô tả:**
Số lượng (quantity) phải là số nguyên dương lớn hơn 0.

**Điều kiện áp dụng:**
Trước khi xử lý thêm sản phẩm.

**Kết quả mong đợi:**
Nếu `quantity <= 0`, hệ thống từ chối yêu cầu.

**Thông báo lỗi:**
"Quantity must be greater than zero."

---

## BR-03: Kiểm tra tồn kho

**Mô tả:**
Số lượng yêu cầu thêm không được vượt quá số lượng tồn kho hiện tại của sản phẩm.

**Điều kiện áp dụng:**
Trước khi lưu dữ liệu.

**Kết quả mong đợi:**
Nếu `quantity > inventory`, hệ thống từ chối thêm sản phẩm.

**Thông báo lỗi:**
"Requested quantity exceeds available inventory."

---

## BR-04: Kiểm tra tổng số lượng trong giỏ hàng

**Mô tả:**
Khi sản phẩm đã tồn tại trong giỏ hàng, tổng số lượng sau khi cộng thêm không được vượt quá tồn kho.

**Điều kiện áp dụng:**
Khi cập nhật số lượng sản phẩm trong giỏ hàng.

**Kết quả mong đợi:**
Nếu `(currentQuantity + quantity) > inventory`, hệ thống không cập nhật dữ liệu.

**Thông báo lỗi:**
"Total quantity exceeds available inventory."

---

## BR-05: Kiểm tra trạng thái sản phẩm

**Mô tả:**
Chỉ cho phép thêm sản phẩm đang ở trạng thái Active và còn hàng.

**Điều kiện áp dụng:**
Sau khi tìm thấy sản phẩm.

**Kết quả mong đợi:**
Nếu sản phẩm ở trạng thái Inactive hoặc Out of Stock, hệ thống từ chối thêm vào giỏ hàng.

**Thông báo lỗi:**
"Product is unavailable."

---

## BR-06: Giới hạn số lượng tối đa

**Mô tả:**
Hệ thống có thể quy định số lượng tối đa cho mỗi sản phẩm trong một giỏ hàng (ví dụ: 100 sản phẩm).

**Điều kiện áp dụng:**
Khi thêm hoặc cập nhật số lượng.

**Kết quả mong đợi:**
Nếu vượt quá giới hạn, hệ thống từ chối yêu cầu.

**Thông báo lỗi:**
"Maximum quantity limit exceeded."

---

## BR-07: Đảm bảo tính toàn vẹn dữ liệu

**Mô tả:**
Việc cập nhật số lượng trong giỏ hàng phải được thực hiện trong một giao dịch (Transaction) để tránh mất đồng bộ dữ liệu khi có nhiều yêu cầu đồng thời.

**Điều kiện áp dụng:**
Khi thêm hoặc cập nhật CartItem.

**Kết quả mong đợi:**
Dữ liệu giỏ hàng luôn nhất quán và chính xác.

---

## BR-08: Ghi nhận nhật ký hệ thống

**Mô tả:**
Mọi trường hợp vi phạm quy tắc nghiệp vụ hoặc lỗi khi thêm sản phẩm phải được ghi vào hệ thống Logging/Audit Log.

**Điều kiện áp dụng:**
Khi phát sinh lỗi.

**Kết quả mong đợi:**
Đảm bảo khả năng theo dõi, kiểm tra và hỗ trợ xử lý sự cố.

---

## BR-09: Phản hồi lỗi chuẩn hóa

**Mô tả:**
Tất cả lỗi nghiệp vụ phải trả về mã HTTP và thông báo lỗi thống nhất.

| Trường hợp                 | HTTP Status | Thông báo                                      |
| -------------------------- | ----------- | ---------------------------------------------- |
| Product không tồn tại      | 404         | Product not found                              |
| Quantity <= 0              | 400         | Quantity must be greater than zero             |
| Vượt tồn kho               | 400         | Requested quantity exceeds available inventory |
| Tổng số lượng vượt tồn kho | 400         | Total quantity exceeds available inventory     |
| Product Inactive           | 403         | Product is unavailable                         |
| Hết hàng                   | 409         | Product is out of stock                        |

---

## Kết luận

Các Business Rules trên đã bổ sung đầy đủ những quy tắc nghiệp vụ còn thiếu trong phương thức `addToCart()`, đặc biệt xử lý các trường hợp:

* Quantity âm hoặc bằng 0.
* Quantity vượt quá số lượng tồn kho.
* Tổng số lượng trong giỏ hàng vượt tồn kho.
* Sản phẩm không khả dụng (Inactive/Out of Stock).
* Giới hạn số lượng tối đa.
* Chuẩn hóa thông báo lỗi và ghi log phục vụ bảo trì, giúp tài liệu SRS phản ánh đúng yêu cầu nghiệp vụ và làm cơ sở để đội phát triển triển khai bản vá.
