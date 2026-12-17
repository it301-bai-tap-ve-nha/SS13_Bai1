# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã ASCII của các ký tự: T là 84, X là 88, 0 là 48, 1 là 49.

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| Ban đầu | 0 | 0 |
| T (84) | 0 + 84 = 84 | 0 + 84 = 84 |
| X (88) | 84 + 88 = 172 | 84 + 88 = 172 |
| 1 (49) | 172 + 49 = 221 | 172 + 49 = 221 |
| 0 (48) | 221 + 48 = 269 | 221 + 48 = 269 |
| 0 (48) / 1 (49) | 269 + 48 = 317 | 269 + 49 = 318 |
| 1 (49) / 0 (48) | 317 + 49 = 366 | 318 + 48 = 366 |
| Kết quả h % 8 | 366 % 8 = 6 | 366 % 8 = 6 |

Hai mã cho cùng giá trị h là 366 vì hàm băm cũ chỉ cộng mã ASCII các ký tự lại với nhau. Do phép cộng có tính giao hoán nên vị trí ký tự không ảnh hưởng tới kết quả, mọi mã là hoán vị của cùng tập ký tự (như TX1001, TX1010, TX1100) đều cho ra cùng một h và đụng độ vào cùng ô số 6.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã gồm TX và 5 chữ số (từ TX00000 đến TX99999):
- Giá trị h nhỏ nhất (TX00000): 84 + 88 + 5 * 48 = 412.
- Giá trị h lớn nhất (TX99999): 84 + 88 + 5 * 57 = 457.
- Khoảng giá trị của h là từ 412 đến 457, tức là chỉ có tất cả 457 - 412 + 1 = 46 giá trị nguyên khác nhau.

Từ đó, trên bảng 32.768 ô:
- Nếu chỉ xét riêng công thức h cộng dồn (dù đã đổi sang chia lấy dư cho self._capacity), cũng chỉ có tối đa 46 ô có thể được dùng do h chỉ nhận 46 giá trị.
- Còn khi vẫn giữ nguyên dòng return h % 8 của mã hiện tại, bảng chỉ dùng được tối đa 8 ô (từ ô 0 đến ô 7).

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

- Dòng gây lỗi là return h % 8 ở cuối phương thức _index vì chia lấy dư cho hằng số 8 cứng nên kết quả luôn nằm trong khoảng từ 0 đến 7, bỏ trống toàn bộ các ô từ 8 trở đi.
- Cách sửa: đổi thành return h % self._capacity để chỉ số ô luôn nằm trong khoảng từ 0 đến self._capacity - 1 của chính bảng hiện tại (đồng thời sửa dòng cộng h thành h = h * 31 + ord(ch) theo đúng đặc tả).

## 4. Chạy tay hàm băm đúng (h % 16)

Với bảng 16 ô, lấy dư 16 sau mỗi bước (công thức h = (h * 31 + ord(ch)) % 16):

| Ký tự | h % 16 của TX1001 | h % 16 của TX1010 |
|---|---|---|
| Ban đầu | 0 | 0 |
| T (84) | (0 * 31 + 84) % 16 = 84 % 16 = 4 | (0 * 31 + 84) % 16 = 84 % 16 = 4 |
| X (88) | (4 * 31 + 88) % 16 = 212 % 16 = 4 | (4 * 31 + 88) % 16 = 212 % 16 = 4 |
| 1 (49) | (4 * 31 + 49) % 16 = 173 % 16 = 13 | (4 * 31 + 49) % 16 = 173 % 16 = 13 |
| 0 (48) | (13 * 31 + 48) % 16 = 451 % 16 = 3 | (13 * 31 + 48) % 16 = 451 % 16 = 3 |
| 0 (48) / 1 (49) | (3 * 31 + 48) % 16 = 141 % 16 = 13 | (3 * 31 + 49) % 16 = 142 % 16 = 14 |
| 1 (49) / 0 (48) | (13 * 31 + 49) % 16 = 452 % 16 = 4 | (14 * 31 + 48) % 16 = 482 % 16 = 2 |

Sau khi sửa, TX1001 nằm ở ô 4 còn TX1010 nằm ở ô 2 nên hai mã không còn nằm chung ô nữa.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Thử nghiệm trên bảng 32.768 ô với 20.000 mã từ TX00000 đến TX19999:
- Trước khi sửa (cộng mã ASCII và chia dư 8): 20.000 tài xế dồn hết vào đúng 8 ô (ô 0 đến ô 7). Ô dài nhất chứa tới 2.506 cặp (tại ô 6 và ô 7, các ô còn lại chứa từ 2.496 đến 2.501 cặp). Trung bình mỗi lần get tìm một tài xế có trong bảng phải duyệt qua khoảng 1.250 đến 1.251 cặp (nếu tìm mã không có thì phải duyệt hết cả ô khoảng 2.500 cặp).
- Sau khi sửa (nhân 31 cộng mã ASCII và chia dư 32.768): các mã được rải rộng ra trên bảng 32.768 ô (lưu ý vì 31 + 1 = 32 và 32^3 = 32.768 nên vẫn có một số cụm nhỏ đụng độ, ví dụ TX00000, TX01331, TX02662, TX03993, TX13310, TX14641, TX15972 cùng ô). Ô dài nhất theo thực tế chạy là [điền kết quả longest_bucket() sau khi chạy lệnh kiểm tra bên dưới] cặp và số ô đang dùng là [điền kết quả used_buckets()]. Với hệ số tải khoảng 20.000 / 32.768 gần bằng 0,61, trung bình mỗi lần get chỉ phải so sánh khoảng 1 đến 2 cặp.

## 6. Tính đúng hay tốc độ

- Hàm put và get vẫn trả đúng tên tài xế vì mỗi ô của bảng băm là một danh sách chaining lưu đầy đủ cả cặp [mã tài xế, tên tài xế]. Khi tra cứu hoặc cập nhật, chương trình luôn so sánh chính xác pair[0] == code nên dù nhiều mã rơi chung một ô vẫn tìm đúng phần tử cần thiết.
- Do đó, lỗi hàm băm kém ảnh hưởng tới tốc độ xử lý (thoái hóa từ O(1) trung bình thành duyệt gần tuyến tính O(n) trong các ô quá dài), không làm sai tính đúng của kết quả trả về.

## 7. Tăng số ô mà quên sửa dòng return

- Nếu nhóm tăng dung lượng bảng từ 16 lên 32 nhưng vẫn giữ nguyên dòng return h % 8, toàn bộ 24 ô từ 8 đến 31 (bao gồm cả 16 ô mới thêm từ 16 đến 31) sẽ luôn rỗng và hoàn toàn bị lãng phí bộ nhớ.
- Mọi tài xế mới và cũ vẫn bị dồn hết vào 8 ô đầu tiên từ 0 đến 7, nên độ dài mỗi ô không hề giảm và tốc độ tra cứu cũng không cải thiện.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị chữ số trên bảng 16 ô: TX1001 và TX1010 | Hai chỉ số ô phải khác nhau (TX1001 ở ô 4, TX1010 ở ô 2) | TX1001 ở ô 4, TX1010 ở ô 2 |
| Một mã có chỉ số lớn hơn 8 trên bảng 16 ô: TX1009 | Chỉ số ô nằm trong khoảng 8 đến 15 (TX1009 ở ô 12) | TX1009 ở ô 12 |
| Mã không có trong bảng: table.get("TX9999", "không có") | Trả về chuỗi không có | Trả về chuỗi không có |
| Cập nhật tên của mã đã có: put TX1001 là An, sau đó put TX1001 là An (ca tối) | get TX1001 trả về An (ca tối) và table._size giữ nguyên là 1 | get TX1001 trả về An (ca tối) và table._size giữ nguyên là 1 |