# Monitoring Stack — Hệ Thống Giám Sát & Thu Thập Log Tập Trung

Kho lưu trữ này cung cấp 2 phương án (**Option 1** và **Option 2**) để triển khai nhanh hệ thống giám sát hạ tầng và thu thập log tập trung bằng **Docker Compose** trên **Ubuntu Server**.

Cả hai phương án đều sử dụng chung bộ đôi **Grafana Alloy + Loki** để thu thập và lưu trữ log (lưu giữ 14 ngày / 336 giờ) cùng **Grafana** làm giao diện hiển thị tập trung, chỉ khác nhau ở nền tảng giám sát Metrics & Cảnh báo.

---

## Cấu trúc thư mục

```text
monitoring/
├── option1/        # Phương án 1: Zabbix + Loki + Grafana Alloy + Grafana
├── option2/        # Phương án 2: Prometheus + Alertmanager + Loki + Grafana Alloy + Grafana
└── README.md
```

---

## Giới thiệu nhanh từng phương án

### 1. [Option 1 — Zabbix Stack](./option1/README.md)
Phù hợp nếu bạn quen thuộc với **Zabbix** để quản trị server và thiết bị mạng truyền thống (SNMP, Zabbix Agent, Syslog Cisco/FortiGate).

- **Thành phần chính:** `zabbix-db` (PostgreSQL 16), `zabbix-server` (7.0), `zabbix-web`, `loki`, `alloy`, `grafana`.
- **Điểm nổi bật:**
  - Zabbix lo phần giám sát host, thiết bị mạng và cảnh báo trên giao diện Web (`8080`).
  - Grafana Alloy thu thập log hệ thống Linux (`/var/log`), log Docker containers và Syslog từ **Cisco** (cổng `514`) & **FortiGate** (cổng `1514`).
- 👉 Xem chi tiết cài đặt và cấu hình tại: [option1/README.md](./option1/README.md)

### 2. [Option 2 — Prometheus Stack](./option2/README.md)
Phù hợp nếu bạn muốn hệ thống gọn nhẹ, hiện đại, tối ưu cho **Docker**, giám sát **nhiều Server Linux** và tích hợp sẵn **Firewall OPNsense**.

- **Thành phần chính:** `prometheus`, `alertmanager`, `node-exporter`, `cadvisor`, `loki`, `alloy`, `grafana`.
- **Điểm nổi bật:**
  - Thu thập metrics tự động cho Linux Host (`node-exporter`) và từng Docker container (`cadvisor`).
  - Tích hợp sẵn hướng dẫn giám sát **OPNsense Firewall** qua `os-node_exporter` (Metrics) và Remote Syslog RFC5424 trên cổng `514` (Logs).
  - Kèm sẵn bộ thư mục `agent/` để triển khai nhanh lên nhiều server con khác.
  - Tự động cấu hình sẵn Datasource (Prometheus & Loki) trên Grafana và có sẵn bộ Alert Rules + Alertmanager (Telegram/Email).
- 👉 Xem chi tiết cài đặt và cấu hình tại: [option2/README.md](./option2/README.md)

---

## So sánh nhanh

| Tiêu chí | Option 1 (Zabbix Stack) | Option 2 (Prometheus Stack) |
| :--- | :--- | :--- |
| **Giám sát Metrics** | Zabbix Server + PostgreSQL + Zabbix Web | Prometheus + Node Exporter + cAdvisor |
| **Giám sát Docker** | Cần cấu hình thêm template trên Zabbix | Tự động qua **cAdvisor** |
| **Thiết bị mạng / Firewall** | Cisco (`514`) & FortiGate (`1514`) Syslog | **OPNsense** (`os-node_exporter` + Syslog `514`) |
| **Cảnh báo** | Cấu hình trên Zabbix Web | File rule `alerts.yml` + **Alertmanager** |
| **Triển khai Server con** | Cài Zabbix Agent | Dùng bộ Docker Compose sẵn trong `option2/agent/` |
| **Tài nguyên tiêu thụ** | Cao hơn (chạy thêm PostgreSQL & Zabbix Web) | Nhẹ hơn |

---

## Bắt đầu nhanh

Chọn phương án phù hợp, vào thư mục tương ứng, cập nhật các mật khẩu placeholder trong `docker-compose.yml` và chạy script cài đặt tự động trên Ubuntu Server:

```bash
# Ví dụ với Option 2
cd option2
chmod +x run-docker.sh
./run-docker.sh
```
