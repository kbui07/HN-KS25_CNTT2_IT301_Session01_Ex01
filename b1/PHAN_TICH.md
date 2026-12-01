# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với danh sách có 4 đơn, `len(orders) = 4`

Điều kiện vòng lặp cũ là `i < len(orders) - 1`, tức là `i < 3`

Vì vậy, biến `i` nhận các giá trị: 0, 1, 2

Đơn ở vị trí 3 có mã DH1004 không bao giờ được xét vì điều kiện vòng lặp đã bỏ qua phần tử cuối cùng

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---   |---|---      |---           |---|
| 1    | 0 | 1       | DH0901       | Đơn hợp lệ, không tìm thấy mã |
| 2    | 1 | 1       | DH0902       | Đơn đã hủy, gặp continue |
| 3    | 1 | 1       | DH0902       | Tiếp tục lặp lại đơn đã hủy |

Vì sao vòng lặp không dừng:
Từ lượt lặp thứ 2, giá trị của `i` không còn thay đổi và luôn bằng 1

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh gây lỗi là:
`continue`

Cách viết lại thân vòng lặp:
checked += 1

if orders[i]["status"] != "Đã hủy":
    if orders[i]["code"] == code:
        return i, checked
i += 1

## 4. Đơn đã hủy có được cộng vào checked không
Đơn đã hủy không được cộng vào checked vì lệnh continue được thực hiện trước lệnh checked += 1

## 5. Tra mã DH0902 phải trả về gì
(None, 3)
Vì DH0902 có trạng thái "Đã hủy" nên được coi như không có đơn hàng

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: 1 đơn được xét, khi mã cần tìm nằm ở vị trí đầu tiên và đơn đó không bị hủy
Trường hợp xấu nhất: n đơn được xét, khi mã cần tìm nằm ở cuối danh sách hoặc không tồn tại trong danh sách

## 7. Ba bộ dữ liệu thử

| Bộ             | Dữ liệu                   | Kết quả mong đợi | Kết quả sau khi sửa |
|---             |---                        |---               |---|
| Mã có          | DH1001, DH1002; tìm DH1002| (1, 2)           | (1, 2)|
| Mã không có    | DH1001, DH1002; tìm DH9999| (None, 2)        | (None, 2)|
| Danh sách rỗng | []; tìm DH1001            | (None, 0)        | (None, 0)|