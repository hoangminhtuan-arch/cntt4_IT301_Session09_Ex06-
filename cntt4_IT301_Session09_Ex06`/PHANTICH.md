# **Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút**

## **1\. Chuỗi nút sau ba lần enqueue (mã hiện tại)**

**Lần 1: head và tail cùng trỏ TK101.**

**Lần 2: TK102 được nối sau TK101 nhưng tail vẫn trỏ TK101.**

**Lần 3: TK103 ghi đè liên kết TK101.next, khiến TK102 bị mất.**

**head, tail**  
    **\|**  
  **TK101 \------\> TK103 \------\> None**

**TK102 bị mất khỏi chuỗi.**

## **2\. Sửa enqueue; vì sao peek lộ lỗi; sửa peek**

**Sửa enqueue: Sau khi thêm nút mới phải cập nhật self.tail \= node.**

**Sau khi sửa, peek() vẫn sai vì đang lấy tail.value (đơn cuối hàng).**

**Sửa thành return self.head.value để lấy đơn đầu hàng.**

## **3\. Hàng rỗng rồi thêm 2 đơn**

| Bước | head | tail | Chuỗi nút |
| ----- | ----- | ----- | ----- |
| **Sau dequeue TK103** | **None** | **None** | **Rỗng** |
| **enqueue TK104** | **TK104** | **TK104** | **TK104** |
| **enqueue TK105** | **TK104** | **TK105** | **TK104 → TK105** |

## **4\. Sửa dequeue; tail is None**

**Khi lấy hết đơn, head trở thành None nhưng tail vẫn trỏ nút cũ.**

**Sửa bằng cách kiểm tra if self.head is None: self.tail \= None.**

**enqueue() dựa vào tail is None để nhận biết hàng rỗng và thêm nút mới đúng vị trí.**

## **5\. Big-O; nếu không có tail**

| Thao tác | Big-O |
| ----- | ----- |
| **enqueue** | **O(1)** |
| **dequeue** | **O(1)** |
| **peek** | **O(1)** |
| **size** | **O(1)** |

**Nếu không có tail, enqueue() phải duyệt từ head đến nút cuối nên tốn O(n).**

## **6\. Bộ dữ liệu thử**

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| ----- | ----- | ----- |
| **Hàng có 1 đơn TK101** | **Peek TK101, dequeue TK101, hàng rỗng** | **Đúng** |
| **Lấy hết rồi thêm TK102** | **Thêm và lấy TK102 thành công** | **Đúng** |
| **Peek khi rỗng** | **Báo IndexError("hàng đợi rỗng")** | **Đúng** |
| **Thêm TK101, TK102; lấy TK101; thêm TK103** | **Thứ tự còn lại: TK102 → TK103** | **Đúng** |

**Vì sao test kiểm tra q.tail is None:**

**Vì dù dequeue() trả về đúng đơn cuối cùng, nếu tail không về None thì hàng đợi vẫn sai trạng thái. Lần thêm đơn tiếp theo có thể gây mất dữ liệu.**

