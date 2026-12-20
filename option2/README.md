# Hệ Thống Giám Sát & Thu Thập Log Tập Trung — Option 2 (Prometheus Stack)

Dự án triển khai hệ thống giám sát hạ tầng Server, Docker Containers và Firewall **OPNsense** bằng Docker Compose trên Ubuntu Server, sử dụng **Prometheus**, **Alertmanager**, **Node Exporter**, **cAdvisor**, **Loki**, **Grafana Alloy** và **Grafana**.

---

## 1. Thành phần hệ thống

| Service | Image | Chức năng |
| :--- | :--- | :--- |
| `prometheus` | `prom/prometheus:latest` | Thu thập (scrape), lưu trữ metrics (15 ngày) và đánh giá alert rules. |
| `alertmanager` | `prom/alertmanager:latest` | Nhận cảnh báo từ Prometheus và điều phối gửi thông báo (Telegram, Email...). |
| `node-exporter` | `prom/node-exporter:latest` | Thu thập metrics hệ điều hành Linux (CPU, RAM, Disk, Network, Load...). |
| `cadvisor` | `gcr.io/cadvisor/cadvisor:latest` | Thu thập metrics chi tiết của từng Docker container (CPU, RAM, Network, Disk I/O). |
| `loki` | `grafana/loki:latest` | Lưu trữ và truy vấn log tập trung (retention 336 giờ / 14 ngày). |
| `alloy` | `grafana/alloy:latest` | Thu thập log Linux (`/var/log`), log Nginx (`/var/log/nginx`), log Docker containers và Remote Syslog từ OPNsense. |
| `grafana` | `grafana/grafana:latest` | Giao diện trực quan hóa hợp nhất (tự động cấu hình sẵn datasource Prometheus & Loki). |
| `nginx-exporter` *(tùy chọn)* | `nginx/nginx-prometheus-exporter:latest` | Thu thập metrics chuyên sâu của Nginx qua `stub_status` (bật bằng profile `nginx`). |

---

## 2. Cấu trúc thư mục

```text
option2/
├── agent/                              # Bộ cấu hình triển khai trên các server Linux/Docker khác
│   ├── alloy/
│   │   └── config.alloy                # Thu thập /var/log & Docker logs đẩy về Loki trung tâm
│   └── docker-compose.yml              # node-exporter (9100), cadvisor (8080), alloy-agent
├── alertmanager/
│   └── alertmanager.yml                # Cấu hình Alertmanager (kèm mẫu Telegram / Email)
├── alloy/
│   └── config.alloy                    # Cấu hình thu thập log cho Grafana Alloy trên server chính
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasources.yml         # Auto-provision datasource Prometheus & Loki
├── loki/
│   └── loki-config.yaml                # Cấu hình lưu trữ & retention (336h) cho Loki
├── prometheus/
│   ├── prometheus.yml                  # Khai báo các scrape targets (Server, Docker, OPNsense)
│   └── rules/
│       └── alerts.yml                  # Bộ alert rules cơ bản (Down, CPU, RAM, Disk, Container)
├── docker-compose.yml                  # Stack chính trên Monitoring Server
├── run-docker.sh                       # Script tự động cài Docker và khởi chạy stack trên Ubuntu Server
└── README.md
```

---

## 3. Yêu cầu hệ thống

- **Hệ điều hành:** Ubuntu Server (hỗ trợ chạy script cài đặt tự động với quyền `root` hoặc user có `sudo`).
- **Kết nối mạng:** Có Internet để tải gói cài đặt Docker và pull Docker images.
- **Tài nguyên khuyến nghị:** Tối thiểu 2 vCPU, 4 GB RAM, 20 GB ổ cứng trống.

---

## 4. Hướng dẫn cài đặt nhanh (Monitoring Server)

### Bước 1: Cập nhật mật khẩu Grafana trong `docker-compose.yml`

Trước khi khởi chạy, hãy mở `docker-compose.yml` và thay thế giá trị placeholder sau bằng mật khẩu thực tế của bạn:
- `GF_SECURITY_ADMIN_PASSWORD=YOUR_GRAFANA_PASSWORD` (tài khoản `admin` của Grafana)

### Bước 2: Chạy script cài đặt và khởi chạy stack

Script `run-docker.sh` sẽ tự động kiểm tra môi trường Ubuntu Server, cài đặt Docker Engine + Docker Compose plugin, kiểm tra `docker-compose.yml` và khởi chạy toàn bộ stack:

```bash
chmod +x run-docker.sh
./run-docker.sh
```

> **Lưu ý:** Nếu chạy bằng user thường (không phải `root`), hãy đăng xuất và đăng nhập lại (hoặc chạy `newgrp docker`) sau khi cài xong để dùng lệnh `docker` không cần `sudo`.

---

## 5. Thông tin truy cập & Cổng kết nối (Ports)

### Giao diện Web

| Dịch vụ | URL truy cập | Tài khoản |
| :--- | :--- | :--- |
| **Grafana** | `http://<IP-SERVER>:3000` | User: `admin` / Pass: theo biến `GF_SECURITY_ADMIN_PASSWORD` trong `docker-compose.yml` |
| **Prometheus** | `http://<IP-SERVER>:9090` | Không cần đăng nhập |
| **Alertmanager** | `http://<IP-SERVER>:9093` | Không cần đăng nhập |
| **cAdvisor** | `http://<IP-SERVER>:8080` | Không cần đăng nhập |

> **Khuyến nghị bảo mật:** Hãy đặt mật khẩu mạnh cho `GF_SECURITY_ADMIN_PASSWORD` trước khi khởi chạy stack và giới hạn truy cập các port `9090`, `9093`, `9100`, `8080`, `3100` bằng firewall nội bộ (UFW / OPNsense).

### Bảng Ports dịch vụ

| Cổng | Giao thức | Dịch vụ | Mục đích |
| :--- | :--- | :--- | :--- |
| `3000` | TCP | Grafana | Giao diện Dashboard & Explore Logs |
| `9090` | TCP | Prometheus | Truy vấn metrics, kiểm tra Targets & Alert Rules |
| `9093` | TCP | Alertmanager | Quản lý & kiểm tra trạng thái cảnh báo |
| `9100` | TCP | Node Exporter | Cung cấp metrics Linux Host cho Prometheus |
| `8080` | TCP | cAdvisor | Cung cấp metrics Docker Containers cho Prometheus |
| `3100` | TCP | Loki | API nhận và truy vấn log (dùng cho `agent/` từ server con đẩy về) |
| `514` | TCP / UDP | Grafana Alloy | Nhận Remote Syslog chuẩn RFC5424 từ OPNsense Firewall |
| `9113` | TCP | Nginx Exporter *(tùy chọn)* | Cung cấp metrics Nginx (`stub_status`) cho Prometheus |

---

## 6. Tích hợp giám sát OPNsense Firewall

OPNsense vừa là cổng mạng vừa là tuyến phòng thủ đầu tiên, nên việc lấy **Metrics** (theo dõi băng thông WAN/LAN, CPU, RAM) và **Syslog** (tra cứu rule block/pass, VPN, đăng nhập) rất hữu ích.

### Bước 1: Lấy Metrics OPNsense (`os-node_exporter`)
1. Trên giao diện Web OPNsense, vào **System -> Firmware -> Plugins**.
2. Tìm và cài đặt plugin **`os-node_exporter`**.
3. Sau khi cài xong, vào **Services -> Node Exporter -> Settings** (hoặc mục tương ứng):
   - Tích chọn **Enable**.
   - **Listen Address:** chọn IP LAN của OPNsense (khuyến nghị không để `0.0.0.0` ra WAN).
   - **Listen Port:** giữ mặc định `9100` -> nhấn **Save** / **Apply**.
4. Mở file `prometheus/prometheus.yml` trên Monitoring Server, bỏ comment phần `job_name: "opnsense"` và thay `<OPNSENSE-IP>` bằng IP LAN của firewall:
   ```yaml
   - job_name: "opnsense"
     static_configs:
       - targets: ["192.168.1.1:9100"]
         labels:
           instance: "opnsense-fw"
           device_type: "firewall"
   ```
5. Reload cấu hình Prometheus mà không cần restart container:
   ```bash
   curl -X POST http://localhost:9090/-/reload
   ```
   *(Hoặc chạy `docker compose restart prometheus`)*

### Bước 2: Đẩy Syslog OPNsense về Grafana Alloy -> Loki
1. Trên giao diện Web OPNsense, vào **System -> Settings -> Logging / targets**.
2. Nhấn **+** để thêm Remote Target mới:
   - **Enabled:** Tích chọn.
   - **Transport:** `UDP(4)` hoặc `TCP(4)` (Alloy đã mở cả UDP & TCP trên cổng `514`).
   - **Applications:** Chọn các mục cần thiết (như `filterlog`, `openvpn`, `sshd`, `system`, `kernel`) hoặc chọn toàn bộ.
   - **Levels:** `Informational` trở lên (tránh chọn Debug nếu lưu lượng lớn).
   - **Hostname:** Nhập `<IP-MONITORING-SERVER>`.
   - **Port:** `514`.
3. Lưu và nhấn **Apply**.
4. Vào Grafana -> **Explore** -> chọn datasource **Loki** -> thử truy vấn `{source="opnsense"}` (lọc thêm theo `app_name="filterlog"` nếu muốn xem log firewall).

---

## 7. Thêm các Server Linux / Docker khác

Thư mục `agent/` đã chuẩn bị sẵn bộ 3 container nhẹ (`node-exporter`, `cadvisor`, `alloy-agent`) để triển khai lên các server con:

1. Copy thư mục `agent/` sang server cần giám sát.
2. Mở file `agent/alloy/config.alloy`, sửa `<MONITORING-SERVER-IP>` thành IP của Monitoring Server trung tâm và đổi `host = "remote-server-01"` thành tên riêng của server đó.
3. Trên server con, khởi chạy:
   ```bash
   cd agent
   docker compose up -d
   ```
4. Trên Monitoring Server, mở `prometheus/prometheus.yml`, thêm IP của server con vào 2 job `node-exporter` (port `9100`) và `cadvisor` (port `8080`), sau đó reload Prometheus:
   ```bash
   curl -X POST http://localhost:9090/-/reload
   ```

---

## 8. Tích hợp giám sát Nginx (Host & Docker)

### a. Thu thập Log Nginx (tự động sẵn có)
- **Nginx cài trực tiếp trên Ubuntu Host:** `alloy` đã được cấu hình sẵn đọc `/var/log/nginx/*.log` (gắn nhãn `job="nginx"`, `source="nginx"`).
- **Nginx chạy bằng Docker container:** `alloy` tự động gom log từ `stdout`/`stderr` của container qua Docker socket (gắn nhãn `job="docker"`, lọc theo `container_name`).

### b. Thu thập Metrics chuyên sâu của Nginx (`nginx-prometheus-exporter`)
1. Bật endpoint `stub_status` trên Nginx (thêm một `server` nội bộ, chỉ cho phép `127.0.0.1` và dải mạng Docker truy cập):
   ```nginx
   server {
       listen 8088;
       server_name _;

       location /stub_status {
           stub_status;
           allow 127.0.0.1;
           allow 172.16.0.0/12; # Dải mạng Docker mặc định
           deny all;
       }
   }
   ```
   Sau đó kiểm tra và reload Nginx: `nginx -t && nginx -s reload`.
2. Khởi chạy thêm `nginx-exporter` (có sẵn trong cả `docker-compose.yml` chính và `agent/docker-compose.yml`):
   - Nếu Nginx chạy trên **Host** (mặc định trỏ `http://host.docker.internal:8088/stub_status`):
     ```bash
     docker compose --profile nginx up -d
     ```
   - Nếu Nginx chạy trong **Docker container** cùng network `monitoring-net`, sửa `--nginx.scrape-uri` thành `http://<ten-container-nginx>:80/stub_status` (hoặc `:8088/stub_status`) rồi chạy lệnh trên.
3. Mở `prometheus/prometheus.yml`, bỏ comment phần `job_name: "nginx"` và reload Prometheus:
   ```bash
   curl -X POST http://localhost:9090/-/reload
   ```

---

## 9. Cấu hình Cảnh báo (Alertmanager)

Các rule mặc định nằm trong `prometheus/rules/alerts.yml` gồm:
- `InstanceDown`: Server, cAdvisor hoặc OPNsense mất kết nối quá 1 phút.
- `HighCpuUsage`: CPU vượt 85% trong 5 phút.
- `HighMemoryUsage`: RAM sử dụng vượt 85% trong 5 phút.
- `DiskSpaceLow`: Phân vùng ổ đĩa còn dưới 15% dung lượng trống.
- `ContainerHighCpu`: Container dùng quá 80% CPU trong 5 phút.

Để bật thông báo qua **Telegram** hoặc **Email**, hãy mở `alertmanager/alertmanager.yml`, bỏ comment phần cấu hình tương ứng, điền thông tin Bot Token / Chat ID hoặc SMTP rồi restart Alertmanager:
```bash
docker compose restart alertmanager
```

---

## 10. Gợi ý Grafana Dashboard ID (Import nhanh)

Datasource **Prometheus** và **Loki** đã được tự động cấu hình sẵn. Bạn chỉ cần vào **Grafana -> Dashboards -> New -> Import** và nhập các ID sau:

| Mục đích | Dashboard ID | Ghi chú |
| :--- | :--- | :--- |
| **Linux Server & OPNsense Metrics** | `1860` | *Node Exporter Full* — cực kỳ chi tiết cho cả Ubuntu và OPNsense (`os-node_exporter`). |
| **Docker & Container Metrics** | `14282` | *cAdvisor Exporter* — xem CPU, RAM, Network từng container. |
| **Docker Overview (thay thế)** | `193` | *Docker monitoring* — giao diện gọn, dễ nhìn. |
| **Nginx Metrics** | `12708` | *NGINX Exporter* — theo dõi requests/s, active/reading/writing/waiting connections. |
| **Xem Log Server, Nginx, Docker & Firewall** | *(Explore)* | Vào mục **Explore** -> chọn **Loki** -> lọc theo `job="nginx"`, `job="docker"`, `job="varlogs"`, hoặc `source="opnsense"`. |

---

## 11. Các lệnh quản trị thường dùng

Chạy trong thư mục `option2/`:

```bash
# Xem trạng thái các container
docker compose ps

# Xem log toàn bộ stack hoặc từng service
docker compose logs -f
docker compose logs -f alloy prometheus

# Reload cấu hình Prometheus không downtime
curl -X POST http://localhost:9090/-/reload

# Khởi động lại service sau khi sửa file cấu hình
docker compose restart alloy
docker compose restart alertmanager

# Cập nhật image mới nhất và khởi chạy lại
docker compose pull
docker compose up -d

# Dừng stack (giữ nguyên dữ liệu volumes)
docker compose down
```
