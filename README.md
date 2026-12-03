\# TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP

\## KHOA ĐIỆN TỬ - BỘ MÔN CÔNG NGHỆ THÔNG TIN



\---



\# BÁO CÁO BÀI TẬP LỚN

\### HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB



\## SINH VIÊN THỰC HIỆN



| Hạng mục | Nội dung chi tiết |

| :--- | :--- |

| \*\*Họ và tên sinh viên\*\* | Trần Hoàng Xuân Vũ |

| \*\*Mã sinh viên\*\* | K235480106080 |

| \*\*Lớp\*\* | K59KTP.K01 |

| \*\*Tên học phần\*\* | Phát triển ứng dụng trên nền web |

| \*\*Tên thư mục gốc\*\* | `BTL\_Web\_TranHoangXuanVu\_K235480106080` |

| \*\*Kho lưu trữ GitHub (Public)\*\* | https://github.com/k235480106080-glitch/BTL\_Web\_TranHoangXuanVu\_K235480106080 |

| \*\*Tên miền Website 1 (Thực tế)\*\* | https://web1.hoangvu057.id.vn/ |

| \*\*Tên miền Website 2 (Thực tế)\*\* | https://web2.hoangvu057.id.vn/ |



\---



\# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)



\## 1. Thiết lập môi trường hệ điều hành Linux OS

\* \*\*Nền tảng ảo hóa sử dụng:\*\* Windows Subsystem for Linux 2 (WSL2) trên hệ điều hành Windows 11.

\* \*\*Hệ điều hành:\*\* Ubuntu 26.04.1 LTS (Resolute).



\*\*Kiểm tra thông tin hệ điều hành và phiên bản môi trường:\*\*

```bash

lsb\_release -a

docker --version

docker compose version

```



!\[Kiểm tra môi trường Ubuntu và Docker](images/b1\_01\_moi\_truong\_docker.png)



\---



\## 2. Cài đặt công cụ điều phối container (Docker \& Docker Compose)

Cài đặt trực tiếp Docker Engine (`docker.io`) và công cụ điều phối đa container (`docker-compose-v2`) trên Ubuntu WSL2, cấp quyền nhóm `docker` cho tài khoản người dùng (`xuanvu`) và khởi chạy dịch vụ nền:



```bash

sudo apt update \&\& sudo apt install -y docker.io docker-compose-v2

sudo service docker start

sudo usermod -aG docker $USER

```



\* \*\*Phiên bản Docker Engine:\*\* `29.1.3`

\* \*\*Phiên bản Docker Compose:\*\* `v2.40.3`



\---



\## 3. Triển khai hệ thống dịch vụ Microservices

Hệ thống được đóng gói và khởi chạy đồng thời gồm \*\*05 dịch vụ (container)\*\* trong cùng mạng nội bộ `btl\_network`:

\* \*\*`nginx` (`btl\_nginx`):\*\* Đóng vai trò Web Server phục vụ tệp tĩnh (HTML/CSS/JS) cho 02 website và Reverse Proxy phân luồng truy cập theo tên miền (Virtual Host) cũng như chuyển tiếp yêu cầu API sang Node-RED.

\* \*\*`nodered` (`btl\_nodered`):\*\* Nền tảng lập trình hướng luồng (Flow-based) hoạt động ở cổng `1880`, đảm nhiệm xử lý logic nghiệp vụ và cung cấp RESTful API.

\* \*\*`mariadb` (`btl\_mariadb`):\*\* Hệ quản trị cơ sở dữ liệu quan hệ (RDBMS) lưu trữ dữ liệu bền vững thông qua cơ chế Docker Volume (`mariadb\_data`).

\* \*\*`phpmyadmin` (`btl\_phpmyadmin`):\*\* Ứng dụng web hỗ trợ quản trị, truy vấn và kiểm tra cấu trúc cơ sở dữ liệu MariaDB trực quan trên trình duyệt tại cổng `8081`.

\* \*\*`cloudflared` (`btl\_cloudflared`):\*\* Thành phần kết nối Cloudflare Tunnel, thiết lập kênh truyền mã hóa chiều đi (outbound) từ máy chủ nội bộ lên mạng biên Cloudflare mà không cần IP tĩnh hay mở cổng (Port Forwarding) trên router.



\### 3.1. Tạo Cloudflare Tunnel và định tuyến tên miền phụ

\* Khởi tạo Tunnel có tên \*\*`BTL-Web-TranHoangXuanVu`\*\* trên bảng điều khiển Cloudflare Zero Trust.

\* Cấu hình 02 đường dẫn công khai (Published Application Routes) trỏ cùng về dịch vụ nội bộ \*\*`http://nginx:80`\*\*:

&#x20; 1. `web1.hoangvu057.id.vn` -> `http://nginx:80`

&#x20; 2. `web2.hoangvu057.id.vn` -> `http://nginx:80`



!\[Cấu hình Cloudflare Tunnel và Routes](images/b1\_02\_cloudflare\_tunnel.png)



\### 3.2. Mã nguồn tệp cấu hình `docker-compose.yml`

```yaml

services:

&#x20; nginx:

&#x20;   image: nginx:alpine

&#x20;   container\_name: btl\_nginx

&#x20;   restart: unless-stopped

&#x20;   volumes:

&#x20;     - ./nginx/conf.d:/etc/nginx/conf.d:ro

&#x20;     - ./web1:/usr/share/nginx/html/web1:ro

&#x20;     - ./web2:/usr/share/nginx/html/web2:ro

&#x20;   networks:

&#x20;     - btl\_network



&#x20; nodered:

&#x20;   image: nodered/node-red:latest

&#x20;   container\_name: btl\_nodered

&#x20;   restart: unless-stopped

&#x20;   ports:

&#x20;     - "1880:1880"

&#x20;   volumes:

&#x20;     - nodered\_data:/data

&#x20;   networks:

&#x20;     - btl\_network



&#x20; mariadb:

&#x20;   image: mariadb:10.11

&#x20;   container\_name: btl\_mariadb

&#x20;   restart: unless-stopped

&#x20;   environment:

&#x20;     MARIADB\_ROOT\_PASSWORD: ${MYSQL\_ROOT\_PASSWORD}

&#x20;     MARIADB\_DATABASE: ${MYSQL\_DATABASE}

&#x20;     MARIADB\_USER: ${MYSQL\_USER}

&#x20;     MARIADB\_PASSWORD: ${MYSQL\_PASSWORD}

&#x20;   volumes:

&#x20;     - mariadb\_data:/var/lib/mysql

&#x20;   networks:

&#x20;     - btl\_network



&#x20; phpmyadmin:

&#x20;   image: phpmyadmin:latest

&#x20;   container\_name: btl\_phpmyadmin

&#x20;   restart: unless-stopped

&#x20;   ports:

&#x20;     - "8081:80"

&#x20;   environment:

&#x20;     PMA\_HOST: mariadb

&#x20;     PMA\_PORT: 3306

&#x20;   depends\_on:

&#x20;     - mariadb

&#x20;   networks:

&#x20;     - btl\_network



&#x20; cloudflared:

&#x20;   image: cloudflare/cloudflared:latest

&#x20;   container\_name: btl\_cloudflared

&#x20;   restart: unless-stopped

&#x20;   command: tunnel --no-autoupdate run --token ${TUNNEL\_TOKEN}

&#x20;   depends\_on:

&#x20;     - nginx

&#x20;   networks:

&#x20;     - btl\_network



volumes:

&#x20; nodered\_data:

&#x20; mariadb\_data:



networks:

&#x20; btl\_network:

&#x20;   driver: bridge

```



\### 3.3. Khởi chạy và kiểm tra trạng thái các container

```bash

docker compose up -d

docker compose ps

```



!\[Trạng thái 5 container chạy đồng thời](images/b1\_03\_docker\_compose\_ps.png)



\---



\## 4. Cấu hình Web Server (Reverse Proxy / Virtual Host) và Tên miền thực tế



\### 4.1. Phân luồng 02 tên miền trong tệp cấu hình Nginx (`nginx/conf.d/default.conf`)

Sử dụng chỉ thị `server\_name` trên Nginx để phân tách độc lập lưu lượng của 02 tên miền phụ về 02 thư mục mã nguồn giao diện riêng biệt (`/usr/share/nginx/html/web1` và `/usr/share/nginx/html/web2`):



```nginx

\# Virtual Host cho Website 1

server {

&#x20;   listen 80;

&#x20;   server\_name web1.hoangvu057.id.vn;



&#x20;   root /usr/share/nginx/html/web1;

&#x20;   index index.html;



&#x20;   location / {

&#x20;       try\_files $uri $uri/ =404;

&#x20;   }

}



\# Virtual Host cho Website 2

server {

&#x20;   listen 80;

&#x20;   server\_name web2.hoangvu057.id.vn;



&#x20;   root /usr/share/nginx/html/web2;

&#x20;   index index.html;



&#x20;   location / {

&#x20;       try\_files $uri $uri/ =404;

&#x20;   }

}

```



\### 4.2. Mã nguồn giao diện tiêu biểu (`web1/index.html`) và kiểm thử thực tế

```html

<!DOCTYPE html>

<html lang="vi">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">

&#x20;   <title>Website 1 - Trần Hoàng Xuân Vũ</title>

</head>

<body>

&#x20;   <div class="card">

&#x20;       <span class="badge">WEBSITE 01 - MULTI-DOMAIN HOSTING (NGINX)</span>

&#x20;       <h1>Hồ Sơ Sinh Viên Thực Hiện</h1>

&#x20;       <table>

&#x20;           <tr><td>Họ và tên:</td><td>Trần Hoàng Xuân Vũ</td></tr>

&#x20;           <tr><td>Mã sinh viên:</td><td>K235480106080</td></tr>

&#x20;           <tr><td>Lớp:</td><td>K59KTP.K01</td></tr>

&#x20;           <tr><td>Tên học phần:</td><td>Phát triển ứng dụng trên nền web</td></tr>

&#x20;           <tr><td>Tên miền dịch vụ:</td><td>web1.hoangvu057.id.vn</td></tr>

&#x20;       </table>

&#x20;   </div>

</body>

</html>

```



\#### a) Trang web thứ nhất (`https://web1.hoangvu057.id.vn`)

!\[Kết quả truy cập Website 1 qua tên miền thật](images/b1\_04\_web1\_trinh\_duyet.png)



\#### b) Trang web thứ hai (`https://web2.hoangvu057.id.vn`)

!\[Kết quả truy cập Website 2 qua tên miền thật](images/b1\_05\_web2\_trinh\_duyet.png)



\---



\## 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)



\### 5.1. Các sự cố kỹ thuật đã gặp và phương pháp khắc phục

1\. \*\*Nhầm lẫn môi trường dòng lệnh Windows CMD và Linux Shell khi cài đặt Docker:\*\*

&#x20;  \* \*\*Nguyên nhân:\*\* Thực thi các câu lệnh quản trị Linux (`sudo`, `apt`, `usermod`) trực tiếp trên Command Prompt của Windows (`C:\\Windows\\System32>`) và bị ngắt ngang quá trình cài đặt tự động do cảnh báo WSL.

&#x20;  \* \*\*Khắc phục:\*\* Khởi tạo đúng bản phân phối \*\*Ubuntu 26.04.1 LTS\*\* trên WSL2 (`wsl --install -d Ubuntu`), chuyển về thư mục gốc người dùng (`cd \~`) và cài đặt trực tiếp gói `docker.io` cùng `docker-compose-v2` từ kho phần mềm chính thức của Ubuntu.

2\. \*\*Xung đột cổng ánh xạ dịch vụ phpMyAdmin trên máy chủ Host:\*\*

&#x20;  \* \*\*Nguyên nhân:\*\* Cổng `8080` trên máy chủ thường được các dịch vụ ứng dụng web cục bộ khác chiếm dụng trước.

&#x20;  \* \*\*Khắc phục:\*\* Cấu hình ánh xạ cổng ngoài trong `docker-compose.yml` thành `"8081:80"` cho container `btl\_phpmyadmin`, giữ nguyên giao tiếp nội bộ cổng `3306` với `btl\_mariadb` qua mạng bridge `btl\_network`.

3\. \*\*Nút Continue bị khóa khi khởi tạo Cloudflare Tunnel:\*\*

&#x20;  \* \*\*Nguyên nhân:\*\* Giao diện quản trị Cloudflare Zero Trust yêu cầu tiến trình kết nối (`cloudflared`) phải thiết lập phiên thành công trước khi mở bước khai báo đường dẫn tên miền phụ.

&#x20;  \* \*\*Khắc phục:\*\* Sao chép chuỗi `TUNNEL\_TOKEN`, khởi chạy container `btl\_cloudflared` bằng `docker compose up -d` để trạng thái Tunnel chuyển sang \*\*Healthy\*\*, sau đó cấu hình 02 route `web1.hoangvu057.id.vn` và `web2.hoangvu057.id.vn` trỏ về `http://nginx:80`.



\### 5.2. Kiến thức rút ra

\* Nắm vững quy trình khởi tạo môi trường máy chủ Linux (WSL2 Ubuntu) và điều phối hệ thống đa dịch vụ (Microservices) bằng Docker Compose.

\* Hiểu rõ cơ chế phân tách mạng nội bộ Docker (giao tiếp trực tiếp bằng tên dịch vụ `nginx`, `mariadb`, `nodered`) và ánh xạ cổng ra máy vật lý.

\* Thành thạo cách cấu hình \*\*Virtual Host\*\* trên Nginx để vận hành nhiều website độc lập trên cùng một địa chỉ IP/cổng dịch vụ, kết hợp \*\*Cloudflare Tunnel\*\* để xuất bản dịch vụ ra Internet an toàn với chứng chỉ SSL/TLS (HTTPS).

\---



\# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API



\## 1. Phát triển Backend RESTful API bằng Node-RED



\### 1.1. Thiết kế luồng xử lý (Flow) và thuật toán

Dịch vụ Backend RESTful API được xây dựng trên nền tảng \*\*Node-RED\*\* (cổng `1880`) sử dụng tổ hợp \*\*03 node\*\* tiêu chuẩn:

\* \*\*`http in`:\*\* Tiếp nhận yêu cầu HTTP `GET` từ Client tại đường dẫn `/api/sinhvien` (hỗ trợ tham số truy vấn tùy chọn `?min=...`).

\* \*\*`function`:\*\* Thực thi thuật toán lọc danh sách sinh viên theo mức quỹ tối thiểu, sắp xếp giảm dần theo giá trị `money`, tự động đánh số thứ hạng, phân loại mức đóng góp (`Xuất sắc`, `Khá`, `Đạt`) và tính tổng quỹ tích lũy.

\* \*\*`http response`:\*\* Thiết lập header `application/json; charset=utf-8`, mã trạng thái `200 OK` và phản hồi chuỗi JSON chuẩn cấu trúc (`ok`, `msg`, `dssv`) về Client.



!\[Sơ đồ luồng xử lý RESTful API trên Node-RED](images/b2\_01\_nodered\_flow.png)



\### 1.2. Mã nguồn thuật toán trong node `function`

```javascript

// 1. Dữ liệu danh sách sinh viên và điểm thưởng / quỹ tích lũy

const danhSachGoc = \[

&#x20;   { name: "Trần Hoàng Xuân Vũ", msv: "K235480106080", money: 850 },

&#x20;   { name: "Cốp", msv: "K235480106001", money: 123 },

&#x20;   { name: "David", msv: "K235480106002", money: 456 },

&#x20;   { name: "Nguyễn Minh Anh", msv: "K235480106003", money: 620 },

&#x20;   { name: "Lê Hoàng Nam", msv: "K235480106004", money: 310 }

];



// 2. Thuật toán lọc dữ liệu theo tham số truy vấn ?min=...

const minMoney = (msg.req \&\& msg.req.query \&\& msg.req.query.min)

&#x20;   ? Number(msg.req.query.min) : 0;



let ketQuaLoc = danhSachGoc.filter(sv => sv.money >= minMoney);



// 3. Thuật toán sắp xếp giảm dần theo số tiền (money) và tự động xếp loại

ketQuaLoc.sort((a, b) => b.money - a.money);



const dssv = ketQuaLoc.map((sv, idx) => ({

&#x20;   hang: idx + 1,

&#x20;   name: sv.name,

&#x20;   msv: sv.msv,

&#x20;   money: sv.money,

&#x20;   xep\_loai: sv.money >= 500 ? "Xuất sắc" : (sv.money >= 300 ? "Khá" : "Đạt")

}));



// 4. Tính tổng quỹ và đóng gói JSON phản hồi theo đúng chuẩn đề bài

const tongTien = dssv.reduce((tong, item) => tong + item.money, 0);



msg.headers = { "Content-Type": "application/json; charset=utf-8" };

msg.payload = {

&#x20;   ok: 1,

&#x20;   msg: "thành công",

&#x20;   bo\_loc\_min: minMoney,

&#x20;   tong\_so\_sv: dssv.length,

&#x20;   tong\_quy: tongTien,

&#x20;   dssv: dssv

};



return msg;

```



!\[Cấu hình mã nguồn xử lý trong node Function](images/b2\_02\_nodered\_function.png)



\---



\## 2. Cấu hình Nginx định tuyến API (Reverse Proxy)



\### 2.1. Nguyên lý hoạt động

Giao diện người dùng được xuất bản công khai qua giao thức \*\*HTTPS\*\* thông qua Cloudflare Tunnel, trong khi Node-RED vận hành nội bộ qua giao thức \*\*HTTP\*\* tại cổng `1880`. Nếu trình duyệt gọi trực tiếp tới địa chỉ `http://localhost:1880` hoặc cổng nội bộ khác sẽ bị chặn bởi chính sách bảo mật \*\*CORS (Cross-Origin Resource Sharing)\*\* và \*\*Mixed Content\*\*.



Để giải quyết triệt để, chỉ thị `location /api/` được cấu hình trong khối `server` của `web2.hoangvu057.id.vn` trên tệp `nginx/conf.d/default.conf`. Nginx đóng vai trò \*\*Reverse Proxy\*\* tiếp nhận mọi yêu cầu có tiền tố `/api/` qua HTTPS và chuyển tiếp nội bộ sang `http://nodered:1880/api/`, giúp đồng nhất nguồn gốc (\*\*Same-Origin\*\*).



\### 2.2. Mã cấu hình trong `nginx/conf.d/default.conf`

```nginx

server {

&#x20;   listen 80;

&#x20;   server\_name web2.hoangvu057.id.vn;



&#x20;   root /usr/share/nginx/html/web2;

&#x20;   index index.html;



&#x20;   location / {

&#x20;       try\_files $uri $uri/ =404;

&#x20;   }



&#x20;   # Định tuyến Reverse Proxy tới Node-RED Backend API

&#x20;   location /api/ {

&#x20;       proxy\_pass http://nodered:1880/api/;

&#x20;       proxy\_http\_version 1.1;

&#x20;       proxy\_set\_header Host $host;

&#x20;       proxy\_set\_header X-Real-IP $remote\_addr;

&#x20;       proxy\_set\_header X-Forwarded-For $proxy\_add\_x\_forwarded\_for;

&#x20;       proxy\_set\_header X-Forwarded-Proto $scheme;

&#x20;   }

}

```



\### 2.3. Kiểm thử phản hồi JSON trực tiếp qua tên miền thực tế

!\[Phản hồi JSON từ Endpoint API công khai trên trình duyệt](images/b2\_03\_api\_json\_trinh\_duyet.png)



\---



\## 3. Tích hợp Frontend gọi API bằng JavaScript (Fetch API)



\### 3.1. Cơ chế giao tiếp bất đồng bộ Client – Server

Thay vì tải lại toàn bộ trang web khi người dùng thao tác lọc dữ liệu, giao diện `web2/index.html` sử dụng \*\*Fetch API\*\* kết hợp cú pháp bất đồng bộ `async/await` của JavaScript để trao đổi dữ liệu ngầm với Backend Node-RED thông qua đường dẫn tương đối `/api/sinhvien`:

1\. \*\*Kích hoạt sự kiện:\*\* Tự động gọi hàm `goiAPI()` ngay khi tải xong trang (`window.onload`) và khi người dùng nhấn nút \*\*Gọi API \& Lọc dữ liệu\*\* (`onclick`).

2\. \*\*Gửi yêu cầu HTTP GET:\*\* Gửi truy vấn kèm tham số lọc `?min=...` tới Nginx Reverse Proxy trên cùng tên miền HTTPS.

3\. \*\*Phân tích dữ liệu JSON:\*\* Chuyển đổi luồng phản hồi sang đối tượng JavaScript bằng `await res.json()`.

4\. \*\*Cập nhật DOM và xử lý ngoại lệ:\*\* Hiển thị thông báo trạng thái, kết xuất động các dòng dữ liệu vào bảng HTML (`tableBody`), định dạng chuỗi JSON thô lên khung kiểm thử (`JSON.stringify(data, null, 2)`) và bắt lỗi mạng qua khối `try...catch`.



\### 3.2. Mã nguồn tích hợp JavaScript trong `web2/index.html`

```html

<script>

&#x20;   async function goiAPI() {

&#x20;       const min = document.getElementById("minMoney").value;

&#x20;       const url = min ? `/api/sinhvien?min=${encodeURIComponent(min)}` : `/api/sinhvien`; const statusBox = document.getElementById("statusBox"); try { const res = await fetch(url); if (!res.ok) throw new Error("HTTP " + res.status); const data = await res.json(); statusBox.textContent = `Phản hồi từ Server: "${data.msg}" (ok = ${data.ok}) \\vert{} Tổng số: ${data.tong\_so\_sv} SV | Tổng quỹ: ${data.tong\_quy}`; document.getElementById("tableBody").innerHTML = data.dssv.map(sv => `<tr><td>#${sv.hang}</td><td>${sv.msv}</td><td><strong>${sv.name}</strong></td><td>${sv.money}</td><td>${sv.xep\_loai}</td></tr>`

&#x20;           ).join("");

&#x20;           document.getElementById("jsonBox").textContent = JSON.stringify(data, null, 2);

&#x20;       } catch (err) {

&#x20;           statusBox.textContent = "Lỗi kết nối API: " + err.message;

&#x20;       }

&#x20;   }

&#x20;   window.onload = goiAPI;

</script>

```



\---



\## 4. Kiểm thử kết quả vận hành thực tế



\### a) Trạng thái tải dữ liệu mặc định khi mở trang (`https://web2.hoangvu057.id.vn`)

!\[Giao diện Website 2 tự động gọi API khi tải trang](images/b2\_04\_web2\_api\_macdinh.png)



\### b) Trạng thái lọc dữ liệu động với tham số truy vấn (`?min=300`)

!\[Giao diện Website 2 sau khi lọc dữ liệu qua API](images/b2\_05\_web2\_api\_loc\_dulieu.png)



\---



\## 5. Tổng kết và bài học kinh nghiệm (Bài tập 2)



\### 5.1. Các sự cố kỹ thuật thực tế đã gặp và phương pháp khắc phục



| STT | Hiện tượng / Thông báo lỗi | Nguyên nhân kỹ thuật | Giải pháp khắc phục |

| :--- | :--- | :--- | :--- |

| 1 | Trình duyệt báo lỗi `502 Bad Gateway` sau khi chỉnh sửa và khởi động lại riêng container `nginx` | Khi khởi động lại đơn lẻ `btl\_nginx`, Docker cấp phát địa chỉ IP nội bộ mới trên mạng bridge `btl\_network`, trong khi container `btl\_cloudflared` vẫn giữ kết nối tới IP cũ đã ngắt. | Khởi động lại đồng bộ cả hai dịch vụ biên bằng lệnh `docker compose restart nginx cloudflared` để làm mới bảng định tuyến nội bộ. |

| 2 | Lỗi `SyntaxError: Unexpected token '<'` khi gọi `fetch('/api/sinhvien')` | Đường dẫn `/api/` chưa được khai báo chỉ thị `proxy\_pass` trong khối `server` của `web2.hoangvu057.id.vn` hoặc luồng Node-RED chưa nhấn \*\*Deploy\*\*, khiến máy chủ trả về trang lỗi HTML `404` thay vì JSON. | Bổ sung đầy đủ khối `location /api/` trỏ về `http://nodered:1880/api/`, nhấn \*\*Deploy\*\* trên Node-RED và kiểm thử trực tiếp URL API trên trình duyệt trước khi tích hợp lên giao diện. |

| 3 | Nguy cơ chặn yêu cầu do chính sách `CORS` và `Mixed Content` | Trình duyệt chặn trang web giao thức `HTTPS` gửi yêu cầu trực tiếp tới cổng HTTP `1880` của Node-RED do khác nguồn gốc (Origin) và khác mức bảo mật giao thức. | Sử dụng Nginx làm Reverse Proxy trung gian và gọi đường dẫn tương đối `/api/sinhvien` trên cùng tên miền HTTPS để đồng nhất nguồn gốc (Same-Origin). |



\### 5.2. Kiến thức chuyên môn và kỹ năng thực tiễn đúc kết được

\* \*\*Kiến trúc Microservices và Container hóa (Docker):\*\* Nắm vững cơ chế phân tách cổng ánh xạ ra máy vật lý (`1880`, `8081`) và cổng giao tiếp nội bộ giữa các container (`nginx`, `nodered`, `mariadb`) thông qua tên dịch vụ trong mạng bridge.

\* \*\*Cơ chế định tuyến Reverse Proxy (Nginx):\*\* Hiểu rõ cách kết hợp chỉ thị `location` và `proxy\_pass` để hợp nhất cả ứng dụng Frontend tĩnh và Backend RESTful API về chung một tên miền HTTPS duy nhất.

\* \*\*Phát triển RESTful API hướng luồng (Node-RED):\*\* Thành thạo việc thiết kế Endpoint API, tiếp nhận tham số truy vấn (`msg.req.query`), xử lý thuật toán lọc/sắp xếp mảng dữ liệu và đóng gói phản hồi chuẩn JSON.

\* \*\*Lập trình giao diện động bất đồng bộ (JavaScript Fetch API):\*\* Biết cách sử dụng `fetch()` với `async/await` và khối bắt lỗi `try...catch` để cập nhật dữ liệu thời gian thực lên cây DOM mà không cần tải lại trang.



\---



\## KẾT LUẬN CHUNG

Toàn bộ hệ thống gồm \*\*02 Website độc lập\*\* (`https://web1.hoangvu057.id.vn` và `https://web2.hoangvu057.id.vn`) tích hợp dịch vụ \*\*RESTful API\*\* (`/api/sinhvien`) trên nền tảng hạ tầng \*\*Ubuntu WSL2 – Docker Compose – Nginx – Node-RED – MariaDB – Cloudflare Tunnel\*\* đã được triển khai hoàn chỉnh, vận hành ổn định qua giao thức bảo mật HTTPS và đáp ứng đầy đủ các yêu cầu kỹ thuật của học phần \*\*Phát triển ứng dụng trên nền web\*\*.

