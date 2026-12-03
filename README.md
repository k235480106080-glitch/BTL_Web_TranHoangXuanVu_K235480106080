# TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP
## KHOA ĐIỆN TỬ - BỘ MÔN CÔNG NGHỆ THÔNG TIN

---

# BÁO CÁO BÀI TẬP LỚN
### HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

## THÔNG TIN SINH VIÊN THỰC HIỆN

| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | Trần Hoàng Xuân Vũ |
| **Mã sinh viên** | K235480106080 |
| **Lớp** | K59KTP.K01 |
| **Tên học phần** | Phát triển ứng dụng trên nền web |
| **Tên thư mục gốc dự án** | `BTL_Web_TranHoangXuanVu_K235480106080` |
| **Kho lưu trữ GitHub (Public)** | https://github.com/k235480106080-glitch/BTL_Web_TranHoangXuanVu_K235480106080 |
| **Tên miền Website 1 (Thực tế)** | https://web1.hoangvu057.id.vn/ |
| **Tên miền Website 2 (Thực tế)** | https://web2.hoangvu057.id.vn/ |
| **Endpoint RESTful API (Thực tế)** | https://web2.hoangvu057.id.vn/api/sinhvien |

---

## MỤC LỤC BÁO CÁO

* **Tổng quan kiến trúc hệ thống Microservices**
* **Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-Domain Hosting)**
  * 1. Thiết lập môi trường hệ điều hành Linux OS
  * 2. Cài đặt công cụ điều phối container (Docker & Docker Compose)
  * 3. Triển khai hệ thống dịch vụ Microservices và Cloudflare Tunnel
  * 4. Cấu hình Web Server (Reverse Proxy / Virtual Host) và Tên miền thực tế
  * 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)
* **Bài tập 2: Xây dựng và tích hợp dịch vụ API**
  * 1. Phát triển Backend RESTful API bằng Node-RED
  * 2. Cấu hình Nginx định tuyến API (Reverse Proxy)
  * 3. Tích hợp Frontend gọi API bằng JavaScript (`fetch` API)
  * 4. Kịch bản và kết quả kiểm thử vận hành thực tế
  * 5. Tổng kết và bài học kinh nghiệm (Bài tập 2)
* **Kết luận chung và hướng phát triển**

---

## TỔNG QUAN KIẾN TRÚC HỆ THỐNG MICROSERVICES

Hệ thống được thiết kế theo mô hình **Microservices** đóng gói trên nền tảng **Docker**, vận hành đồng thời **05 container** độc lập trong cùng mạng nội bộ `btl_network` (bridge driver) và xuất bản ra Internet an toàn thông qua **Cloudflare Tunnel** với chứng chỉ bảo mật SSL/TLS (HTTPS):

```text
[ Người dùng / Trình duyệt ]
       │
       ├──► [https://web1.hoangvu057.id.vn](https://web1.hoangvu057.id.vn) ──┐
       └──► [https://web2.hoangvu057.id.vn](https://web2.hoangvu057.id.vn) ──┼──► [ Cloudflare Edge Network (HTTPS) ]
                                            │                 │
                                            │       (Encrypted Outbound Tunnel)
                                            │                 ▼
                                            └──► [ Container: btl_cloudflared ]
                                                              │
                                                              ▼ (http://nginx:80)
                                                 [ Container: btl_nginx ]
                                                   ├── Server Name: web1 ──► /usr/share/nginx/html/web1
                                                   └── Server Name: web2
                                                         ├── location /     ──► /usr/share/nginx/html/web2
                                                         └── location /api/ ──► [ Container: btl_nodered:1880 ]
                                                                                      │
                                                 [ Container: btl_phpmyadmin:8081 ] ──┴──► [ Container: btl_mariadb:3306 ]
```

### Bảng đặc tả kỹ thuật 05 dịch vụ trong hệ thống

| Tên dịch vụ | Tên Container | Image sử dụng | Cổng nội bộ | Cổng ánh xạ Host | Chức năng chính trong kiến trúc |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **nginx** | `btl_nginx` | `nginx:alpine` | `80` | Nội bộ Tunnel | Web Server phục vụ tệp tĩnh HTML/CSS/JS và Reverse Proxy phân luồng Virtual Host + API. |
| **nodered** | `btl_nodered` | `nodered/node-red:latest` | `1880` | `1880:1880` | Nền tảng lập trình hướng luồng (Flow-based), xây dựng và cung cấp RESTful API JSON. |
| **mariadb** | `btl_mariadb` | `mariadb:10.11` | `3306` | Nội bộ mạng | Hệ quản trị cơ sở dữ liệu quan hệ lưu trữ bền vững thông qua Docker Volume `mariadb_data`. |
| **phpmyadmin** | `btl_phpmyadmin` | `phpmyadmin:latest` | `80` | `8081:80` | Giao diện web quản trị, kiểm tra cấu trúc và truy vấn dữ liệu của MariaDB trên trình duyệt. |
| **cloudflared** | `btl_cloudflared` | `cloudflare/cloudflared:latest` | N/A | Outbound TLS | Thiết lập đường hầm mã hóa kết nối máy chủ nội bộ với mạng biên Cloudflare mà không cần mở port router. |

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

## 1. Thiết lập môi trường hệ điều hành Linux OS

### 1.1. Thông số nền tảng ảo hóa và hệ điều hành
* **Hệ điều hành máy chủ vật lý (Host OS):** Windows 11.
* **Công nghệ ảo hóa sử dụng:** Windows Subsystem for Linux 2 (WSL2) tích hợp nhân Linux đầy đủ, tối ưu hiệu năng I/O và tương thích trực tiếp với Docker Engine.
* **Bản phân phối Linux (Guest OS):** Ubuntu 26.04.1 LTS (Resolute).

### 1.2. Các bước khởi tạo và kiểm tra môi trường
Thực hiện khởi tạo bản phân phối Ubuntu trên WSL2, cập nhật chỉ mục gói phần mềm hệ thống và kiểm tra thông số phiên bản:

```bash
# Cập nhật danh sách gói và nâng cấp hệ thống Ubuntu
sudo apt update && sudo apt upgrade -y

# Kiểm tra thông tin phiên bản hệ điều hành Linux và kiến trúc nhân
lsb_release -a
uname -a
```

![Kiểm tra môi trường Ubuntu và Docker](images/b1_01_moi_truong_docker.png)

---

## 2. Cài đặt công cụ điều phối container (Docker & Docker Compose)

### 2.1. Quy trình cài đặt và phân quyền thực thi
Cài đặt trực tiếp bộ máy chạy container **Docker Engine** (`docker.io`) cùng công cụ điều phối đa container **Docker Compose V2** (`docker-compose-v2`) từ kho lưu trữ chính thức của Ubuntu, sau đó khởi động dịch vụ nền và cấp quyền cho tài khoản người dùng `xuanvu`:

```bash
# Cài đặt Docker Engine và Docker Compose plugin
sudo apt install -y docker.io docker-compose-v2

# Khởi chạy tiến trình nền Docker Daemon
sudo service docker start

# Thêm tài khoản hiện tại vào nhóm docker để chạy lệnh không cần sudo
sudo usermod -aG docker $USER
newgrp docker

# Xác nhận phiên bản đã cài đặt thành công
docker --version
docker compose version
```

### 2.2. Kết quả kiểm tra phiên bản công cụ
* **Docker Engine:** `Docker version 29.1.3`
* **Docker Compose:** `Docker Compose version v2.40.3`
* **Trạng thái dịch vụ:** `active (running)`

---

## 3. Triển khai hệ thống dịch vụ Microservices và Cloudflare Tunnel

### 3.1. Cấu trúc cây thư mục dự án
Toàn bộ mã nguồn, tệp cấu hình dịch vụ, biến môi trường và tư liệu minh chứng được tổ chức khoa học trong thư mục gốc `BTL_Web_TranHoangXuanVu_K235480106080`:

```text
BTL_Web_TranHoangXuanVu_K235480106080/
├── .env                          # Tệp lưu trữ biến môi trường bảo mật (mật khẩu DB, Tunnel Token)
├── .gitignore                    # Cấu hình loại trừ tệp nhạy cảm (.env) khi đẩy lên GitHub
├── docker-compose.yml            # Tệp điều phối 05 dịch vụ Microservices, Volume và Network
├── README.md                     # Tài liệu báo cáo tổng hợp Bài tập 1 và Bài tập 2
├── images/                       # Thư mục lưu trữ toàn bộ ảnh chụp màn hình minh chứng Full-screen
├── nginx/
│   └── conf.d/
│       └── default.conf          # Tệp cấu hình Virtual Host và Reverse Proxy của Nginx
├── web1/
│   └── index.html                # Mã nguồn giao diện Website 1 (web1.hoangvu057.id.vn)
└── web2/
    └── index.html                # Mã nguồn giao diện Website 2 tích hợp API (web2.hoangvu057.id.vn)
```

### 3.2. Cấu hình Cloudflare Tunnel và định tuyến tên miền phụ
* Khởi tạo Tunnel có tên **`BTL-Web-TranHoangXuanVu`** trên bảng điều khiển **Cloudflare Zero Trust** (`Networks -> Tunnels`) và kích hoạt kết nối đạt trạng thái **Healthy**.
* Cấu hình 02 đường dẫn ứng dụng công khai (**Published Application Routes**) trên tên miền chính `hoangvu057.id.vn` trỏ cùng về dịch vụ nội bộ **`http://nginx:80`**:
  1. **Subdomain `web1` + Domain `hoangvu057.id.vn`** -> Service: `HTTP://nginx:80`
  2. **Subdomain `web2` + Domain `hoangvu057.id.vn`** -> Service: `HTTP://nginx:80`
* Cloudflare tự động cấp phát bản ghi DNS dạng `CNAME` trỏ tới địa chỉ định danh Tunnel (`<tunnel-id>.cfargotunnel.com`) và kích hoạt chứng chỉ bảo mật **SSL/TLS (HTTPS)** cho cả hai tên miền phụ.

#### a) Trạng thái khởi tạo Tunnel (`BTL-Web-TranHoangXuanVu`) hoạt động ổn định (Healthy)
![Trạng thái Tunnel Healthy trên Cloudflare Zero Trust](images/tunnel.png)

#### b) Cấu hình định tuyến tên miền phụ thứ nhất (`web1.hoangvu057.id.vn` -> `http://nginx:80`)
![Cấu hình chi tiết Route cho Website 1](images/web1.png)

#### c) Cấu hình định tuyến tên miền phụ thứ hai (`web2.hoangvu057.id.vn` -> `http://nginx:80`)
![Cấu hình chi tiết Route cho Website 2](images/web2.png)

#### d) Danh sách tổng hợp Routes đã kích hoạt trên Cloudflare Tunnel
![Cấu hình Cloudflare Tunnel và Routes](images/b1_02_cloudflare_tunnel.png)

### 3.3. Mã nguồn tệp cấu hình `docker-compose.yml`
Tệp `docker-compose.yml` định nghĩa đầy đủ 05 dịch vụ, cơ chế tự động khởi động lại (`restart: unless-stopped`), gắn kết thư mục chỉ đọc (`:ro`) cho cấu hình Nginx và mã nguồn giao diện, đồng thời tách biệt mạng giao tiếp nội bộ `btl_network`:

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    restart: unless-stopped
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./web1:/usr/share/nginx/html/web1:ro
      - ./web2:/usr/share/nginx/html/web2:ro
    networks:
      - btl_network

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    restart: unless-stopped
    ports:
      - "1880:1880"
    volumes:
      - nodered_data:/data
    networks:
      - btl_network

  mariadb:
    image: mariadb:10.11
    container_name: btl_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MARIADB_DATABASE: ${MYSQL_DATABASE}
      MARIADB_USER: ${MYSQL_USER}
      MARIADB_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - btl_network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    networks:
      - btl_network

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    depends_on:
      - nginx
    networks:
      - btl_network

volumes:
  nodered_data:
  mariadb_data:

networks:
  btl_network:
    driver: bridge
```

### 3.4. Khởi chạy đồng bộ và kiểm tra trạng thái 05 container
```bash
# Khởi tạo và chạy ngầm toàn bộ 05 dịch vụ
docker compose up -d

# Kiểm tra trạng thái hoạt động của các container
docker compose ps
```

#### a) Trạng thái 05 container hoạt động đồng thời trên Ubuntu WSL2
![Trạng thái 5 container chạy đồng thời](images/b1_03_docker_compose_ps.png)

#### b) Đối chiếu quá trình khởi chạy container và bảng Routes trên Cloudflare
![Quá trình khởi chạy container và đối chiếu Routes](images/b3.png)

---

## 4. Cấu hình Web Server (Reverse Proxy / Virtual Host) và Tên miền thực tế

### 4.1. Cấu hình phân luồng Virtual Host trong `nginx/conf.d/default.conf`
Sử dụng chỉ thị `server_name` trên Nginx để nhận diện tiêu đề `Host` trong từng gói tin HTTP gửi tới từ Cloudflare Tunnel, từ đó phân tách độc lập lưu lượng của 02 tên miền phụ về 02 thư mục mã nguồn riêng biệt:

```nginx
# Cấu hình Virtual Host cho Website 1
server {
    listen 80;
    server_name web1.hoangvu057.id.vn;

    root /usr/share/nginx/html/web1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Cấu hình Virtual Host cho Website 2
server {
    listen 80;
    server_name web2.hoangvu057.id.vn;

    root /usr/share/nginx/html/web2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 4.2. Mã nguồn giao diện tiêu biểu (`web1/index.html`)
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 1 - Trần Hoàng Xuân Vũ</title>
    <style>
        body { font-family: Arial, sans-serif; background: #eef4fb; margin: 0; padding: 30px; color: #222; }
        .card { max-width: 720px; margin: auto; background: #fff; padding: 28px; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.1); border-top: 6px solid #0d6efd; }
        .badge { display: inline-block; background: #cfe2ff; color: #084298; padding: 5px 12px; border-radius: 20px; font-weight: bold; font-size: 13px; }
        h1 { color: #0d6efd; margin: 12px 0 18px; font-size: 24px; }
        table { width: 100%; border-collapse: collapse; font-size: 15px; }
        td { padding: 11px 12px; border-bottom: 1px solid #dee2e6; }
        td:first-child { font-weight: bold; width: 35%; color: #495057; }
    </style>
</head>
<body>
    <div class="card">
        <span class="badge">WEBSITE 01 — MULTI-DOMAIN HOSTING (NGINX VIRTUAL HOST)</span>
        <h1>Thông Tin Sinh Viên Thực Hiện Bài Tập Lớn</h1>
        <table>
            <tr><td>Họ và tên sinh viên:</td><td>Trần Hoàng Xuân Vũ</td></tr>
            <tr><td>Mã sinh viên:</td><td>K235480106080</td></tr>
            <tr><td>Lớp hành chính:</td><td>K59KTP.K01</td></tr>
            <tr><td>Tên học phần:</td><td>Phát triển ứng dụng trên nền web</td></tr>
            <tr><td>Tên miền dịch vụ:</td><td>[https://web1.hoangvu057.id.vn](https://web1.hoangvu057.id.vn)</td></tr>
            <tr><td>Kiến trúc hạ tầng:</td><td>Ubuntu WSL2 + Docker Compose + Nginx + Cloudflare Tunnel</td></tr>
        </table>
    </div>
</body>
</html>
```

### 4.3. Kiểm thử truy cập thực tế qua 02 tên miền công khai

#### a) Truy cập Website 1 (`https://web1.hoangvu057.id.vn`)
![Kết quả truy cập Website 1](images/b1_04_web1_trinh_duyet.png)

#### b) Truy cập Website 2 (`https://web2.hoangvu057.id.vn`)
![Kết quả truy cập Website 2](images/b1_05_web2_trinh_duyet.png)

---

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)

### 5.1. Phân tích các sự cố kỹ thuật đã gặp và giải pháp khắc phục

| STT | Hiện tượng / Sự cố gặp phải | Nguyên nhân kỹ thuật | Phương pháp khắc phục đã thực hiện |
| :--- | :--- | :--- | :--- |
| 1 | Lệnh `sudo`, `apt`, `usermod` báo không nhận diện được trên cửa sổ dòng lệnh | Thực thi nhầm câu lệnh quản trị Linux trên Command Prompt của Windows (`C:\Windows\System32>`) thay vì Linux Shell. | Khởi chạy đúng bản phân phối **Ubuntu 26.04.1 LTS** trên WSL2, di chuyển về thư mục gốc người dùng (`cd ~`) và cài đặt trực tiếp gói `docker.io` cùng `docker-compose-v2`. |
| 2 | Lỗi quyền truy cập `permission denied while trying to connect to the Docker daemon socket` | Tài khoản người dùng thường (`xuanvu`) chưa được cấp quyền thao tác với socket `/var/run/docker.sock` của Docker Engine. | Thêm người dùng vào nhóm `docker` bằng lệnh `sudo usermod -aG docker $USER` và áp dụng ngay nhóm quyền mới bằng `newgrp docker`. |
| 3 | Xung đột cổng ánh xạ dịch vụ phpMyAdmin trên máy chủ Host | Cổng `8080` trên máy chủ thường được các ứng dụng web cục bộ khác chiếm dụng trước, gây lỗi `Bind for 0.0.0.0:8080 failed`. | Thay đổi cấu hình ánh xạ cổng ngoài trong `docker-compose.yml` thành `"8081:80"` cho container `btl_phpmyadmin`, giữ nguyên giao tiếp nội bộ cổng `3306` với `btl_mariadb`. |
| 4 | Nút **Continue** bị vô hiệu hóa khi tạo Cloudflare Tunnel | Hệ thống quản trị Cloudflare Zero Trust yêu cầu tiến trình kết nối (`cloudflared`) thiết lập phiên thành công trước khi khai báo danh sách tên miền phụ. | Sao chép chuỗi `TUNNEL_TOKEN`, khởi chạy container `btl_cloudflared` trước bằng `docker compose up -d` để trạng thái chuyển sang **Healthy**, sau đó gắn 02 route `web1` và `web2` trỏ về `http://nginx:80`. |

### 5.2. Kiến thức chuyên môn rút ra
* **Quản trị hạ tầng Linux & Container hóa:** Nắm vững quy trình thiết lập môi trường máy chủ Ubuntu trên WSL2, đóng gói và điều phối đồng bộ nhiều dịch vụ độc lập bằng Docker Compose.
* **Cơ chế mạng nội bộ Docker (Bridge Network):** Hiểu rõ cách các container tự động phân giải DNS nội bộ thông qua tên dịch vụ (`nginx`, `mariadb`, `nodered`) mà không cần phơi bày toàn bộ cổng dịch vụ ra bên ngoài máy vật lý.
* **Kỹ thuật Virtual Host & Xuất bản dịch vụ an toàn:** Thành thạo cấu hình phân luồng đa tên miền trên Nginx kết hợp Cloudflare Tunnel để đưa ứng dụng nội bộ lên Internet qua giao thức mã hóa HTTPS mà không cần địa chỉ IP tĩnh hay mở cổng trên thiết bị mạng.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

## 1. Phát triển Backend RESTful API bằng Node-RED

### 1.1. Đặc tả kỹ thuật Endpoint API
* **Giao thức & Phương thức:** `HTTP GET`
* **Đường dẫn nội bộ (Node-RED):** `http://nodered:1880/api/sinhvien`
* **Đường dẫn công khai (Qua Nginx Reverse Proxy):** `https://web2.hoangvu057.id.vn/api/sinhvien`
* **Tham số truy vấn (Query Parameter):** `min` (tùy chọn, kiểu số nguyên — lọc các sinh viên có giá trị `money >= min`).
* **Định dạng dữ liệu phản hồi:** `application/json; charset=utf-8` với cấu trúc chuẩn gồm các trường `ok`, `msg`, `bo_loc_min`, `tong_so_sv`, `tong_quy` và mảng đối tượng `dssv`.

### 1.2. Thiết kế luồng xử lý (Flow)
Luồng xử lý RESTful API trên **Node-RED** (cổng `1880`) được thiết kế gồm **03 node** tiêu chuẩn nối tuần tự:
1. **`http in`:** Lắng nghe yêu cầu HTTP `GET` tại đường dẫn `/api/sinhvien`, tự động phân tích tham số truy vấn đưa vào đối tượng `msg.req.query`.
2. **`function`:** Thực thi thuật toán lọc dữ liệu theo điều kiện `min`, sắp xếp giảm dần theo trường `money`, đánh số thứ hạng tự động, phân loại mức đóng góp (`Xuất sắc`, `Khá`, `Đạt`) và tính tổng quỹ tích lũy.
3. **`http response`:** Thiết lập tiêu đề HTTP `Content-Type: application/json; charset=utf-8`, mã trạng thái `200 OK` và gửi chuỗi JSON phản hồi về Client.

![Sơ đồ luồng xử lý RESTful API trên Node-RED](images/b2_01_nodered_flow.png)

### 1.3. Chi tiết cấu hình từng Node và Triển khai (Deploy)

#### a) Cấu hình node `http in` (`/api/sinhvien`)
![Cấu hình node http in](images/thongtinhttpin.png)

#### b) Mã nguồn thuật toán xử lý trong node `function`
```javascript
// 1. Khởi tạo dữ liệu danh sách sinh viên và điểm thưởng / quỹ tích lũy
const danhSachGoc = [
    { name: "Trần Hoàng Xuân Vũ", msv: "K235480106080", money: 850 },
    { name: "Cốp", msv: "K235480106001", money: 123 },
    { name: "David", msv: "K235480106002", money: 456 },
    { name: "Nguyễn Minh Anh", msv: "K235480106003", money: 620 },
    { name: "Lê Hoàng Nam", msv: "K235480106004", money: 310 }
];

// 2. Thuật toán lọc dữ liệu động theo tham số truy vấn ?min=...
const minMoney = (msg.req && msg.req.query && msg.req.query.min)
    ? Number(msg.req.query.min) : 0;

let ketQuaLoc = danhSachGoc.filter(sv => sv.money >= minMoney);

// 3. Thuật toán sắp xếp giảm dần theo giá trị money và tự động xếp loại
ketQuaLoc.sort((a, b) => b.money - a.money);

const dssv = ketQuaLoc.map((sv, idx) => ({
    hang: idx + 1,
    name: sv.name,
    msv: sv.msv,
    money: sv.money,
    xep_loai: sv.money >= 500 ? "Xuất sắc" : (sv.money >= 300 ? "Khá" : "Đạt")
}));

// 4. Tính tổng quỹ tích lũy và đóng gói JSON phản hồi theo đúng chuẩn
const tongTien = dssv.reduce((tong, item) => tong + item.money, 0);

msg.headers = { "Content-Type": "application/json; charset=utf-8" };
msg.payload = {
    ok: 1,
    msg: "thành công",
    bo_loc_min: minMoney,
    tong_so_sv: dssv.length,
    tong_quy: tongTien,
    dssv: dssv
};

return msg;
```

![Cấu hình mã nguồn node function](images/b2_02_nodered_function.png)

#### c) Cấu hình node `http response` và Deploy thành công
![Cấu hình node http response](images/thongtinhttpresponse.png)

![Triển khai Deploy thành công trên Node-RED](images/deploythanhcong.png)

---

## 2. Cấu hình Nginx định tuyến API (Reverse Proxy)

### 2.1. Giải quyết bài toán CORS và Mixed Content
Khi giao diện người dùng được phục vụ qua giao thức bảo mật **HTTPS** (`https://web2.hoangvu057.id.vn`), nếu mã JavaScript phía trình duyệt gọi trực tiếp tới cổng nội bộ `http://localhost:1880/api/sinhvien` sẽ phát sinh đồng thời hai lỗi bảo mật nghiêm trọng:
* **Mixed Content:** Trình duyệt chặn trang web HTTPS tải tài nguyên không mã hóa từ địa chỉ HTTP.
* **CORS (Cross-Origin Resource Sharing):** Sự khác biệt về giao thức và cổng dịch vụ (`443` so với `1880`) khiến trình duyệt từ chối chia sẻ tài nguyên chéo nguồn.

Để khắc phục triệt để, Nginx được cấu hình làm **Reverse Proxy** trung gian thông qua khối chỉ thị `location /api/`, tiếp nhận mọi yêu cầu có tiền tố `/api/` trên chính tên miền HTTPS và chuyển tiếp nội bộ qua mạng Docker tới `http://nodered:1880/api/`, đảm bảo tính đồng nhất nguồn gốc (**Same-Origin**).

### 2.2. Mã cấu hình hoàn chỉnh tệp `nginx/conf.d/default.conf`
```nginx
# Virtual Host cho Website 1
server {
    listen 80;
    server_name web1.hoangvu057.id.vn;

    root /usr/share/nginx/html/web1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Virtual Host cho Website 2 tích hợp Reverse Proxy tới Node-RED API
server {
    listen 80;
    server_name web2.hoangvu057.id.vn;

    root /usr/share/nginx/html/web2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Định tuyến Reverse Proxy tới Backend Node-RED API
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2.3. Kiểm thử phản hồi JSON trực tiếp từ Endpoint API công khai
Truy cập trực tiếp địa chỉ `https://web2.hoangvu057.id.vn/api/sinhvien` trên trình duyệt để xác nhận luồng định tuyến hoạt động chính xác:

![Phản hồi JSON từ Endpoint API công khai](images/b2_03_api_json_trinh_duyet.png)

---

## 3. Tích hợp Frontend gọi API bằng JavaScript (`fetch` API)

### 3.1. Cơ chế giao tiếp bất đồng bộ Client – Server
Giao diện `web2/index.html` sử dụng **Fetch API** kết hợp cú pháp bất đồng bộ `async/await` của JavaScript hiện đại để giao tiếp thời gian thực với Backend Node-RED mà không cần tải lại toàn bộ trang web:
1. **Khởi tạo yêu cầu:** Hàm `goiAPI()` tự động chạy ngay khi tải xong trang (`window.onload`) và mỗi khi người dùng nhấn nút **Gọi API & Lọc dữ liệu** (`onclick`).
2. **Xây dựng URL tương đối:** Ghép tham số truy vấn `?min=...` (được mã hóa an toàn bằng `encodeURIComponent`) vào đường dẫn `/api/sinhvien`.
3. **Xử lý luồng phản hồi và ngoại lệ:** Kiểm tra mã trạng thái HTTP (`res.ok`), phân tích cú pháp JSON bằng `await res.json()`, cập nhật động nội dung bảng dữ liệu (`tableBody`), hiển thị chuỗi JSON định dạng đẹp (`JSON.stringify(data, null, 2)`) và bắt lỗi kết nối qua khối `try...catch`.

### 3.2. Mã nguồn hoàn chỉnh tệp `web2/index.html`
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Tích hợp RESTful API | Trần Hoàng Xuân Vũ</title>
    <style>
        body { font-family: Arial, sans-serif; background: #eef7f2; margin: 0; padding: 25px; color: #222; }
        .card { max-width: 820px; margin: auto; background: #fff; padding: 28px; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.1); border-top: 6px solid #198754; }
        .badge { display: inline-block; background: #d1e7dd; color: #0f5132; padding: 5px 12px; border-radius: 20px; font-weight: bold; font-size: 13px; }
        h1 { color: #198754; margin: 10px 0 15px; font-size: 23px; }
        .info { background: #f8f9fa; border-left: 4px solid #198754; padding: 12px 16px; border-radius: 6px; margin-bottom: 20px; display: grid; grid-template-columns: 1fr 1fr; gap: 6px; font-size: 14px; }
        .toolbar { display: flex; gap: 10px; margin-bottom: 14px; flex-wrap: wrap; }
        input { padding: 9px 12px; border: 1px solid #ccc; border-radius: 6px; width: 240px; font-size: 14px; }
        button { background: #198754; color: #fff; border: none; padding: 9px 16px; border-radius: 6px; cursor: pointer; font-weight: bold; }
        button:hover { background: #146c43; }
        .status { background: #fff3cd; color: #664d03; padding: 10px 14px; border-radius: 6px; font-weight: bold; font-size: 14px; margin-bottom: 14px; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 16px; font-size: 14px; }
        th, td { padding: 10px 12px; border: 1px solid #dee2e6; text-align: left; }
        th { background: #198754; color: #fff; }
        tr:nth-child(even) { background: #f8f9fa; }
        pre { background: #1e1e1e; color: #d4d4d4; padding: 14px; border-radius: 6px; font-size: 12px; overflow-x: auto; max-height: 190px; }
    </style>
</head>
<body>
    <div class="card">
        <span class="badge">WEBSITE 02 — TÍCH HỢP NODE-RED RESTFUL API (FETCH API)</span>
        <h1>Hệ Thống Tra Cứu &amp; Xếp Hạng Danh Sách Sinh Viên</h1>
        <div class="info">
            <div><strong>Họ và tên:</strong> Trần Hoàng Xuân Vũ</div>
            <div><strong>Mã sinh viên:</strong> K235480106080</div>
            <div><strong>Lớp:</strong> K59KTP.K01</div>
            <div><strong>Học phần:</strong> Phát triển ứng dụng trên nền web</div>
        </div>
        <div class="toolbar">
            <input type="number" id="minMoney" placeholder="Nhập mức tiền tối thiểu (VD: 300)">
            <button onclick="goiAPI()">Gọi API &amp; Lọc dữ liệu</button>
        </div>
        <div class="status" id="statusBox">Đang tải dữ liệu từ /api/sinhvien...</div>
        <table>
            <thead>
                <tr><th>Hạng</th><th>Mã SV</th><th>Họ và tên</th><th>Money</th><th>Xếp loại</th></tr>
            </thead>
            <tbody id="tableBody"></tbody>
        </table>
        <strong>Dữ liệu JSON thô phản hồi từ Server:</strong>
        <pre id="jsonBox">{}</pre>
    </div>

    <script>
        async function goiAPI() {
            const min = document.getElementById("minMoney").value;
            const url = min ? `/api/sinhvien?min=${encodeURIComponent(min)}` : `/api/sinhvien`; const statusBox = document.getElementById("statusBox"); try { const res = await fetch(url); if (!res.ok) throw new Error("HTTP " + res.status); const data = await res.json(); statusBox.textContent = `Phản hồi từ Server: "${data.msg}" (ok = ${data.ok}) \vert{} Tổng số: ${data.tong_so_sv} SV | Tổng quỹ: ${data.tong_quy}`; document.getElementById("tableBody").innerHTML = data.dssv.map(sv => `<tr><td>#${sv.hang}</td><td>${sv.msv}</td><td><strong>${sv.name}</strong></td><td>${sv.money}</td><td>${sv.xep_loai}</td></tr>`
                ).join("");
                document.getElementById("jsonBox").textContent = JSON.stringify(data, null, 2);
            } catch (err) {
                statusBox.textContent = "Lỗi kết nối API: " + err.message;
            }
        }
        window.onload = goiAPI;
    </script>
</body>
</html>
```

---

## 4. Kịch bản và kết quả kiểm thử vận hành thực tế

### 4.1. Bảng tổng hợp các trường hợp kiểm thử (Test Cases)

| Mã TC | Kịch bản kiểm thử | Đầu vào / Thao tác thực hiện | Kết quả kỳ vọng | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| **TC01** | Gọi trực tiếp Endpoint API mặc định | Truy cập `https://web2.hoangvu057.id.vn/api/sinhvien` | Trả về JSON mã `200 OK`, `ok: 1`, đủ 5 sinh viên sắp xếp giảm dần theo `money`. | **Đạt (Pass)** |
| **TC02** | Giao diện Website 2 tải dữ liệu tự động | Mở `https://web2.hoangvu057.id.vn` trên trình duyệt | Bảng hiển thị đủ 5 sinh viên (`#1 Trần Hoàng Xuân Vũ: 850` đến `#5 Cốp: 123`), tổng quỹ `2359`. | **Đạt (Pass)** |
| **TC03** | Lọc dữ liệu động theo điều kiện `min` | Nhập `300` vào ô điều kiện và bấm nút **Gọi API & Lọc dữ liệu** | Cập nhật bảng ngay lập tức còn 4 sinh viên (`money >= 300`), loại bỏ bản ghi `123`, tổng quỹ `2236`. | **Đạt (Pass)** |
| **TC04** | Kiểm tra bảo mật giao thức & Same-Origin | Quan sát biểu tượng khóa HTTPS và Console trình duyệt (`F12`) | Không phát sinh cảnh báo `CORS` hay `Mixed Content`, toàn bộ luồng truyền tải được mã hóa TLS. | **Đạt (Pass)** |

### 4.2. Ảnh chụp minh chứng kết quả vận hành trên trình duyệt

#### a) Trạng thái tải dữ liệu mặc định (`https://web2.hoangvu057.id.vn`)
![Giao diện Website 2 gọi API mặc định](images/b2_04_web2_api_macdinh.png)

#### b) Trạng thái lọc dữ liệu động theo mức tối thiểu (`?min=400`)
![Giao diện Website 2 sau khi lọc dữ liệu](images/b2_05_web2_api_loc_dulieu.png)

---

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 2)

### 5.1. Phân tích các sự cố kỹ thuật đã gặp và giải pháp khắc phục

| STT | Hiện tượng / Lỗi gặp phải | Nguyên nhân kỹ thuật | Phương pháp khắc phục đã thực hiện |
| :--- | :--- | :--- | :--- |
| 1 | Trình duyệt báo lỗi `502 Bad Gateway` sau khi khởi động lại riêng container `nginx` | Khi khởi động lại đơn lẻ `btl_nginx`, Docker cấp phát địa chỉ IP nội bộ mới trên mạng `btl_network`, trong khi container `btl_cloudflared` vẫn lưu kết nối tới địa chỉ IP cũ đã ngắt. | Khởi động lại đồng bộ cả hai dịch vụ biên bằng lệnh `docker compose restart nginx cloudflared` để làm mới bảng định tuyến nội bộ. |
| 2 | Lỗi `SyntaxError: Unexpected token '<'` khi gọi hàm `fetch('/api/sinhvien')` | Đường dẫn `/api/` chưa được khai báo chỉ thị `proxy_pass` trong khối `server` của `web2` hoặc luồng Node-RED chưa nhấn nút **Deploy**, khiến máy chủ trả về trang lỗi HTML `404` thay vì chuỗi JSON. | Bổ sung đầy đủ khối `location /api/` trỏ về `http://nodered:1880/api/`, nhấn **Deploy** trên Node-RED và kiểm tra trực tiếp URL API trên trình duyệt trước khi tích hợp lên giao diện. |
| 3 | Nguy cơ bị trình duyệt chặn yêu cầu do chính sách `CORS` và `Mixed Content` | Trình duyệt ngăn chặn trang web chạy giao thức `HTTPS` gửi yêu cầu trực tiếp tới cổng dịch vụ `HTTP 1880` của Node-RED do khác nguồn gốc (Origin) và khác mức bảo mật giao thức. | Sử dụng Nginx làm Reverse Proxy trung gian và gọi đường dẫn tương đối `/api/sinhvien` trên cùng một tên miền HTTPS để đồng nhất nguồn gốc (Same-Origin). |
| 4 | Ký tự tiếng Việt trong chuỗi JSON phản hồi hiển thị sai bảng mã trên một số trình duyệt | Thiếu khai báo bộ mã ký tự `charset=utf-8` trong tiêu đề phản hồi HTTP của node `http response`. | Thiết lập tường minh `msg.headers = { "Content-Type": "application/json; charset=utf-8" };` trong node `function` trước khi chuyển sang `http response`. |

### 5.2. Kiến thức chuyên môn và kỹ năng thực tiễn đúc kết được
* **Kiến trúc Reverse Proxy (Nginx):** Hiểu sâu cơ chế kết hợp chỉ thị `location` và `proxy_pass` để hợp nhất cả ứng dụng Frontend tĩnh và dịch vụ Backend API về chung một tên miền duy nhất, giải quyết triệt để bài toán bảo mật CORS và Mixed Content.
* **Phát triển RESTful API hướng luồng (Node-RED):** Thành thạo quy trình thiết kế Endpoint API, tiếp nhận tham số truy vấn (`msg.req.query`), xử lý thuật toán lọc/sắp xếp/tổng hợp mảng dữ liệu bằng JavaScript và đóng gói phản hồi chuẩn JSON.
* **Lập trình giao diện động bất đồng bộ (JavaScript Fetch API):** Làm chủ kỹ thuật gọi API bất đồng bộ với `fetch()`, `async/await`, xử lý lỗi ngoại lệ bằng `try...catch` và cập nhật dữ liệu thời gian thực lên cây DOM mà không cần tải lại trang.

---

## KẾT LUẬN CHUNG VÀ HƯỚNG PHÁT TRIỂN

### 1. Kết luận chung
Qua quá trình thực hiện Bài tập lớn học phần **Phát triển ứng dụng trên nền web**, toàn bộ hệ thống gồm **02 Website độc lập** (`https://web1.hoangvu057.id.vn` và `https://web2.hoangvu057.id.vn`) tích hợp dịch vụ **RESTful API** (`/api/sinhvien`) trên nền tảng hạ tầng **Ubuntu WSL2 – Docker Compose – Nginx – Node-RED – MariaDB – phpMyAdmin – Cloudflare Tunnel** đã được xây dựng hoàn chỉnh, vận hành ổn định qua giao thức bảo mật HTTPS và đáp ứng đầy đủ các tiêu chuẩn kỹ thuật của đề bài.

### 2. Hướng phát triển mở rộng
* **Kết nối trực tiếp cơ sở dữ liệu MariaDB:** Bổ sung gói `node-red-node-mysql` vào container `btl_nodered` để chuyển đổi dữ liệu sinh viên từ mảng tĩnh sang lưu trữ bền vững trong cơ sở dữ liệu `btl_mariadb` đã triển khai sẵn, hỗ trợ đầy đủ các thao tác `CREATE`, `READ`, `UPDATE`, `DELETE` (CRUD).
* **Tăng cường bảo mật API:** Bổ sung cơ chế xác thực bằng mã thông báo **JWT (JSON Web Token)** hoặc **API Key** trong header yêu cầu để kiểm soát quyền truy cập vào các Endpoint chỉnh sửa dữ liệu.

---

# PHẦN 3: ĐÓNG GÓI MÃ NGUỒN VÀ ĐẨY BÁO CÁO LÊN GITHUB

## 1. Quy chuẩn tổ chức kho lưu trữ trực tuyến
Toàn bộ mã nguồn ứng dụng, tệp cấu hình điều phối container, tài liệu báo cáo Markdown (`README.md`), bản xuất báo cáo (`README.pdf`) và thư mục tư liệu hình ảnh (`images/`) được đóng gói và lưu trữ trực tuyến trên nền tảng **GitHub** ở chế độ **Công khai (Public)**:

* **Đường dẫn kho lưu trữ (Repository):** https://github.com/k235480106080-glitch/BTL_Web_TranHoangXuanVu_K235480106080
* **Nhánh lưu trữ chính (Branch):** `main`
* **Cơ chế bảo mật thông tin nhạy cảm:** Khai báo tệp `.env` trong `.gitignore` để loại trừ toàn bộ mật khẩu cơ sở dữ liệu MariaDB và mã định danh `TUNNEL_TOKEN` của Cloudflare trước khi đẩy lên kho công khai.

## 2. Quy trình khởi tạo Git và đẩy dự án lên GitHub
Thực hiện khởi tạo kho chứa cục bộ trên môi trường **Ubuntu WSL2**, liên kết với kho lưu trữ từ xa (Remote Repository) trên GitHub và đẩy toàn bộ dự án bằng bộ lệnh Git tiêu chuẩn:

```bash
# 1. Di chuyển vào thư mục gốc dự án và khởi tạo Git
cd ~/BTL_Web_TranHoangXuanVu_K235480106080
git init -b main

# 2. Kiểm tra danh sách tệp đưa vào vùng chuẩn bị (đảm bảo .env đã được loại trừ)
git status
git add .

# 3. Đóng gói phiên bản (Commit) và đẩy toàn bộ lên nhánh main của GitHub
git commit -m "Hoan thien ma nguon BTL Web, bao cao README.md va thu muc anh minh chung"
git remote add origin [https://github.com/k235480106080-glitch/BTL_Web_TranHoangXuanVu_K235480106080.git](https://github.com/k235480106080-glitch/BTL_Web_TranHoangXuanVu_K235480106080.git)
git push -u origin main
```

## 3. Ảnh chụp minh chứng kết quả lưu trữ trên GitHub

### a) Quá trình kiểm tra trạng thái và đẩy mã nguồn từ Ubuntu WSL2
![Quá trình thực thi lệnh Git push lên GitHub](images/github_git_push.png)

### b) Giao diện kho lưu trữ Public và tài liệu báo cáo hiển thị trên GitHub
![Kho lưu trữ Public đầy đủ mã nguồn và báo cáo trên GitHub](images/github_repo_public.png)