# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- Với điều kiện lặp của i hiện tại, biến i sẽ nhận giá trị 0, 1, 2. Đơn cuối cùng ở vị trí index thứ 3 sẽ không bao giờ được duyệt.
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

Vì sao vòng lặp không dừng:
- (1, 1), từ vòng lặp với giá trị i = 1 thì i sẽ không còn thay đổi nữa. Vòng lặp đó không bao giờ dừng vì trạng thái đơn hàng tại vị trí index = 1 là "Đã hủy", khi đã hủy sẽ ăn vào cái if đầu tiên, bỏ qua hết phần bên dưới chuyển sang vòng lặp tiếp mà không tăng i, khiến mãi xoay vòng trong vòng lặp đó.  

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
- dòng lệnh continue khi rơi vào if đơn bị hủy
def find_order(orders, code):
    i = 0
    checked = 0
    while i <= len(orders) - 1:
        checked += 1
        if orders[i]["status"] == "Đã hủy":
            i += 1
            continue
        if orders[i]["code"] == code:
            return i, checked
        i += 1
    return None, checked
## 4. Đơn đã hủy có được cộng vào checked không
- Vì đề bài yêu cầu trả về None.
## 5. Tra mã DH0902 phải trả về gì
- Tra mã này cần trả về None
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
- Đơn tốt nhất: khi tra cứu đơn đầu tiên và đơn đó không ở trạng thái "Đã hủy". Xấu nhất: đơn ở Đơn ở trạng thái đã hủy và nằm ở cuối cùng của list với các đơn trên không ở trạng thái đã hủy.
## 7. Ba bộ dữ liệu thử

| Bộ             | Dữ liệu          | Kết quả mong đợi    | Kết quả sau khi sửa 
|----------------|------------------|---------------------|----------------------
| Mã có          | (today, DH1004)  | (3, 4)              | (3, 4)
| Mã không có    | (today, DH9999)  | (None, 4)           | (None, 0)
| Danh sách rỗng | ([], DH1004)     | (None, 0)           | (None, 0)
