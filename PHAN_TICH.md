# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Quét vé |Mã vé (str) |Mời vào, ghế F07 |Vé lạ: Vé không thuộc suất chiếu này, quét trùng: Vé đã quét |
|Hoàn vé |Mã vé (str) |Đã hoàn vé, ghế H10 được mở bán lại |Vé lạ: Vé không thuộc suất chiếu này, vé đã quét: Vé đã quét, không hoàn được |
|Thống kê khách đã vào |Lựa chọn 1 |Đã vào ... khách |Lựa chọn không hợp lệ |
|Xem vé chưa vào |Lựa chọn 2 |Danh sách mã vé và ghế chưa quét |Không có vé: không có |
|Thoát |Lựa chọn 4 |In số khách đã vào rồi đóng cửa phòng chiếu |Lựa chọn không hợp lệ nếu nhập sai |

## 2. Luồng chương trình
Tạo danh sách vé và set rỗng để lưu vé đã quét rồi đến Hiển thị menu rồi đến Nhận lựa chọn rồi đến thực hiện quét vé, hoàn vé hoặc thống kê , Nếu có lỗi thì in thông báo và quay lại menu rồi Chọn 4 thì in số khách đã vào và kết thúc
## 3. Sau từng thao tác

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---|---|
|Ban đầu |{} |8 |Tạo suất chiếu |
|Quét LT1001 |{"LT1001"} |8 |Mời vào ghế F07 |
|Quét LT1001 lần 2 |{"LT1001"} |8 |Báo vé đã quét |
|Quét LT2001 |{"LT1001"} |8 |Báo vé không thuộc suất chiếu |
|Quét LT1003 |{"LT1001", "LT1003"} |8 |Mời vào ghế G01 |
|Hoàn LT1005 |{"LT1001", "LT1003"} |7 |Hoàn vé, mở lại ghế H10 |
|Hoàn LT1003 |{"LT1001", "LT1003"} |7 |Không cho hoàn vì vé đã quét |
|Quét LT1005 |{"LT1001", "LT1003"} |7 |Báo vé không thuộc suất chiếu |

## 4. Dict, set và Big-O
- Dict tickets: Lưu mã vé và ghế, giữ thứ tự bán, hỗ trợ tra cứu và xóa vé nhanh
- Set scanned: Lưu mã vé đã quét, kiểm tra vé trùng nhanh và không lưu mã bị lặp
- Big-O: scan() O(1), refund() O(1), arrived_line() O(1), not_arrived() O(n) vì phải duyệt các vé còn lại