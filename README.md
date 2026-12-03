# TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP
## KHOA ĐIỆN TỬ - BỘ MÔN CÔNG NGHỆ THÔNG TIN

# BÁO CÁO BÀI TẬP LỚN
### HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

## SINH VIÊN THỰC HIỆN

| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | Trần Hoàng Xuân Vũ |
| **Mã sinh viên** | K235480106080 |
| **Lớp** | K59KTP.K01 |
| **Tên học phần** | Phát triển ứng dụng trên nền web |
| **Tên thư mục gốc** | `BTL_Web_TranHoangXuanVu_K235480106080` |
| **Kho lưu trữ GitHub (Public)** | https://github.com/k235480106080-glitch/BTL_Web_TranHoangXuanVu_K235480106080 |
| **Tên miền Website 1 (Thực tế)** | https://web1.hoangvu057.id.vn/ |
| **Tên miền Website 2 (Thực tế)** | https://web2.hoangvu057.id.vn/ |

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

## 1. Thiết lập môi trường hệ điều hành Linux OS
* **Nền tảng ảo hóa:** Windows Subsystem for Linux 2 (WSL2) trên Windows 11.
* **Hệ điều hành:** Ubuntu 26.04.1 LTS (Resolute).

![Kiểm tra môi trường Ubuntu và Docker](images/b1_01_moi_truong_docker.png)

## 2. Cài đặt Docker và Docker Compose
* **Phiên bản Docker Engine:** `29.1.3` | **Docker Compose:** `v2.40.3`
cat << 'EOF' >> README.md

## 3. Triển khai hệ thống dịch vụ Microservices và Cloudflare Tunnel
Hệ thống đóng gói đồng thời **05 container** trong mạng `btl_network`: `nginx` (Web Server & Reverse Proxy), `nodered` (Backend API cổng 1880), `mariadb` (CSDL), `phpmyadmin` (quản trị CSDL cổng 8081) và `cloudflared` (kết nối Cloudflare Tunnel bảo mật HTTPS).

![Cấu hình Cloudflare Tunnel và Routes](images/b1_02_cloudflare_tunnel.png)

![Trạng thái 5 container chạy đồng thời](images/b1_03_docker_compose_ps.png)

## 4. Cấu hình Virtual Host Nginx và Kiểm thử 02 tên miền thực tế
### a) Truy cập Website 1 (`https://web1.hoangvu057.id.vn`)
![Kết quả truy cập Website 1](images/b1_04_web1_trinh_duyet.png)

### b) Truy cập Website 2 (`https://web2.hoangvu057.id.vn`)
![Kết quả truy cập Website 2](images/b1_05_web2_trinh_duyet.png)

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)
* **Sự cố & Khắc phục:** (1) Phân tách đúng môi trường Ubuntu WSL2 với Windows CMD khi cài `docker.io` và `docker-compose-v2`; (2) Đổi cổng ánh xạ phpMyAdmin sang `"8081:80"` để tránh xung đột cổng 8080; (3) Khởi chạy `btl_cloudflared` trước để kích hoạt trạng thái **Healthy** rồi mới gắn 2 route `web1` và `web2` trỏ về `http://nginx:80`.
* **Kiến thức rút ra:** Nắm vững cách triển khai hệ thống đa dịch vụ bằng Docker Compose, phân luồng đa tên miền (Virtual Host) trên Nginx và xuất bản dịch vụ qua Cloudflare Tunnel có chứng chỉ SSL/TLS.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

## 1. Phát triển Backend RESTful API bằng Node-RED
### 1.1. Thiết kế luồng xử lý (Flow)
Luồng xử lý gồm 03 node tiêu chuẩn: `http in` (tiếp nhận yêu cầu `GET /api/sinhvien`), `function` (lọc theo tham số `?min=...`, sắp xếp giảm dần theo `money`, xếp loại và tính tổng quỹ) và `http response` (trả về JSON chuẩn cấu trúc `ok`, `msg`, `dssv`).

![Sơ đồ luồng xử lý RESTful API trên Node-RED](images/b2_01_nodered_flow.png)

### 1.2. Chi tiết cấu hình các Node và Triển khai (Deploy)
#### a) Cấu hình node `http in` (`/api/sinhvien`)
![Cấu hình node http in](images/thongtinhttpin.png)

#### b) Mã nguồn thuật toán trong node `function`
![Cấu hình mã nguồn node function](images/b2_02_nodered_function.png)

#### c) Cấu hình node `http response` và Deploy thành công
![Cấu hình node http response](images/thongtinhttpresponse.png)

![Triển khai Deploy thành công trên Node-RED](images/deploythanhcong.png)

## 2. Cấu hình Nginx định tuyến API (Reverse Proxy)
Để tránh lỗi bảo mật **CORS** và **Mixed Content** khi trang web HTTPS gọi API nội bộ trên cổng HTTP 1880, khối `location /api/` được thêm vào Virtual Host `web2.hoangvu057.id.vn` trong `nginx/conf.d/default.conf` để chuyển tiếp sang `http://nodered:1880/api/` (Same-Origin):

    server {
        listen 80;
        server_name web2.hoangvu057.id.vn;
        root /usr/share/nginx/html/web2;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        location /api/ {
            proxy_pass http://nodered:1880/api/;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }

![Phản hồi JSON từ Endpoint API công khai](images/b2_03_api_json_trinh_duyet.png)

## 3. Tích hợp Frontend gọi API bằng JavaScript (`fetch` API)
Giao diện `web2/index.html` sử dụng `fetch()` kết hợp `async/await` gọi tới `/api/sinhvien`, tự động tải danh sách khi mở trang (`window.onload`) và hỗ trợ lọc động theo tham số `?min=...` mà không cần tải lại trang.

## 4. Kiểm thử kết quả vận hành thực tế trên trình duyệt
### a) Trạng thái tải dữ liệu mặc định (`https://web2.hoangvu057.id.vn`)
![Giao diện Website 2 gọi API mặc định](images/b2_04_web2_api_macdinh.png)

### b) Trạng thái lọc dữ liệu động theo mức tối thiểu (`?min=300`)
![Giao diện Website 2 sau khi lọc dữ liệu](images/b2_05_web2_api_loc_dulieu.png)

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 2)

| STT | Hiện tượng / Lỗi gặp phải | Nguyên nhân kỹ thuật | Giải pháp khắc phục |
| :--- | :--- | :--- | :--- |
| 1 | Lỗi `502 Bad Gateway` sau khi restart riêng `nginx` | Docker cấp IP nội bộ mới cho `btl_nginx` trong khi `btl_cloudflared` vẫn giữ kết nối tới IP cũ. | Khởi động lại đồng bộ cả 2 dịch vụ biên: `docker compose restart nginx cloudflared`. |
| 2 | Lỗi `Unexpected token '<'` khi gọi `fetch()` | Đường dẫn `/api/` chưa được cấu hình `proxy_pass` trong Nginx hoặc luồng Node-RED chưa bấm **Deploy**. | Khai báo `location /api/` trỏ về `http://nodered:1880/api/`, bấm **Deploy** trên Node-RED và kiểm tra URL API trực tiếp. |
| 3 | Nguy cơ chặn truy cập do `CORS` / `Mixed Content` | Trang `HTTPS` gọi trực tiếp sang cổng `HTTP 1880` khác nguồn gốc. | Dùng Nginx Reverse Proxy hợp nhất giao diện và API về cùng tên miền HTTPS (Same-Origin). |

* **Kiến thức đúc kết:** Làm chủ kiến trúc Microservices với Docker, cơ chế Reverse Proxy trên Nginx, phát triển RESTful API bằng Node-RED và lập trình bất đồng bộ `fetch()` với `async/await` trên Frontend.
