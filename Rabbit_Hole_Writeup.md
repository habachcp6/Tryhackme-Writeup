# CTF Writeup: Rabbit Hole

## 1. Thông tin chung
- **Target IP**: `10.49.155.233`
- **Lỗ hổng chính**: Second-Order SQL Injection, Information Disclosure (Qua XPATH Error-based).
- **Mức độ**: Khó (Do có các "Rabbit hole" cố tình đánh lạc hướng).

## 2. Các bước khai thác (Exploit Chain)
Sau khi thất bại trong việc giải mã (crack) Hash MD5 của user admin (`0e3ab8e45ac1163c2343990e427c66ff`) và nhận ra đó chỉ là một **bẫy Rabbit Hole**, quy trình khai thác thực sự đã được triển khai:

1. Phân tích chức năng Anti-bruteforce: Quá trình đăng nhập của Admin được theo dõi bằng một trình "Login monitor" trên server chạy liên tục mỗi 1-2 phút với độ trễ (delay / sleep function) lớn. 
2. Chèn Payload độc qua Form Đăng ký: Đăng ký hàng loạt người dùng `xss_*` có chứa các câu lệnh truy vấn Error-based XPATH chèn vào trực tiếp tên đăng nhập (`username`). 
   - Payload nhắm thẳng vào bảng thống kê quá trình xử lý của MariaDB: `information_schema.processlist`.
   - Payload: `f'{rnd}" AND EXTRACTVALUE(1, CONCAT(0x7e, (SUBSTRING(({subquery}), {offset}, 30))))-- -'`
   - Subquery Filtered: `SELECT info FROM information_schema.processlist WHERE id != CONNECTION_ID() AND info LIKE '%username= \'admin\'%' AND command != 'Sleep' LIMIT 1`.
3. Tấn công chờ thời (Đón lõng Query): Login vào Dashboard, liên tục F5 (Gửi GET request) đến `index.php` trong vòng 2 phút bằng Python Script.
4. Thu thập Mật khẩu: ExtractValue vô tình làm sập Cú pháp (Syntax) và in ra giao diện Web đoạn lỗi chứa Clear-text Query do Admin Bot đang login:
   ```sql
   SELECT * from users where (username= 'admin' and password=md5('fEeFBqOXBOLmjpTt0B3LNpuwlr7mJxI9dR8kgTpbOQcLlvgmoCt35qogicf8ao0Q') ) UNION ALL SELECT null,null,null,SLEEP(5) LIMIT 2
   ```
5. Đăng nhập SSH: Lấy mật khẩu clear-text `fEeFBqOXBOLmjpTt0B3LNpuwlr7mJxI9dR8kgTpbOQcLlvgmoCt35qogicf8ao0Q` và đăng nhập vào SSH port.
6. Lấy Flag: User admin có quyền đọc `flag.txt` ngay tại `/home/admin`.

## 3. Flag Thu Được
- **FLAG**: `THM{this_is_the_way_step_inside_jNu8uJ9tvKfH1n48}`

## 4. Bài học kinh nghiệm
- Nếu một Hash không crack được sau thời gian dài và các wordlists thông dụng, nên đặt nghi vấn đó là bẫy.
- Gợi ý của tác giả luôn mang ý nghĩa quan trọng. Chức năng `Anti-bruteforce` chính là nguyên nhân khiến các Process nằm trong MariaDB Pool (`processlist`) lâu hơn để ta kịp "Sờ" thấy.
