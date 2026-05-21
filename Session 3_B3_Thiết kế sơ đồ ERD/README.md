# **Thiết kế sơ đồ ERD**  
## **Mô tả** 
Một cửa hàng trực tuyến bán các sản phẩm điện tử. Hệ thống cần quản lý:  
- Khách hàng (họ tên, email, số điện thoại, địa chỉ)  
- Sản phẩm (mã sản phẩm, tên, giá, loại sản phẩm)  
- Đơn hàng (mã đơn, ngày tạo, tổng tiền)    
- Chi tiết đơn hàng (sản phẩm, số lượng, đơn giá)   

### **1. Xác định thực thể, thuộc tính và mối quan hệ giữa chúng**    
**- Thực thể:** Khách hàng   
 Thuộc tính: họ tên, email, số điện thoại, địa chỉ  
**- Thực thể:** Sản phẩm   
 Thuộc tính: mã sản phẩm, tên, giá, loại sản phẩm  
**- Thực thể:** Đơn hàng   
 Thuộc tính: mã đơn, ngày tạo, tổng tiền   
**- Thực thể:** Chi tiết đơn hàng   
 Thuộc tính: sản phẩm, số lượng, đơn giá  
**Các mối quan hệ:**  
- Khách hàng đặt nhiều Đơn hàng  
- Đơn hàng có nhiều Chi tiết đơn hàng  
- Sản phẩm có nhiều Chi tiết đơn hàng  

### **2. Thiết kế mô hình ERD trên giấy hoặc sơ đồ (vẽ tay hoặc phần mềm)**  
![Sơ đồ](./erd_3_3.png)

### **3. Chỉ rõ các khóa chính, khóa ngoại và kiểu liên kết giữa các thực thể**
**- Khóa chính:** mã sản phẩm, mã đơn, email  
- Thực thể Chi tiết đơn hàng có khóa chính kép (mã sản phẩm, mã đơn) 
 
**- Khóa ngoại:** mã sản phẩm, mã đơn, email  
**- Kiểu liên kết giữa các thực thể**: 
- Khách hàng 1:N Đơn hàng  
- Đơn hàng 1:N Chi tiết đơn hàng  
- Sản phẩm 1:N Chi tiết đơn hàng 