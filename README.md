# Dự án 4: Quy trình & Thực hành Xử lý Sự cố Mạng (Network Troubleshooting Lab)

## 1. Mục tiêu dự án
Xây dựng bộ quy trình chuẩn hóa và công cụ chẩn đoán nhanh phục vụ công tác **kiểm tra, khoanh vùng và khắc phục sự cố mạng** cho khách hàng cá nhân và doanh nghiệp (bám sát nghiệp vụ Kỹ thuật viên Internet):
- Áp dụng tư duy khoanh vùng lỗi có hệ thống theo **mô hình OSI** (từ lớp Vật lý → Liên kết dữ liệu → Mạng → Ứng dụng).
- Hệ thống hóa **7 sự cố mạng phổ biến nhất ngoài thực tế** kèm dấu hiệu nhận biết, lệnh kiểm tra CLI và phương án khắc phục.
- Xây dựng script chẩn đoán mạng nhanh (`tools/net_diag.bat`) trên Windows giúp tự động thu thập thông số `ipconfig`, kiểm tra kết nối Gateway, DNS, độ trễ và định tuyến chỉ trong 1 lần chạy.

---

## 2. Quy trình khoanh vùng sự cố 4 bước (Theo mô hình OSI)

```mermaid
flowchart LR
    B1["Bước 1: Lớp Vật lý (L1)<br/>Kiểm tra nguồn, đèn Modem,<br/>dây LAN, sóng Wifi"] --> B2["Bước 2: Lớp Mạng nội bộ (L2-L3)<br/>Chạy ipconfig, kiểm tra IP,<br/>ping Default Gateway"]
    B2 --> B3["Bước 3: Kết nối Internet (L3)<br/>Chạy ping 8.8.8.8<br/>và tracert để kiểm tra WAN"]
    B3 --> B4["Bước 4: Lớp Ứng dụng & DNS (L7)<br/>Chạy nslookup google.com,<br/>kiểm tra trình duyệt/Firewall"]
```

---

## 3. Tóm tắt 7 tình huống sự cố đã thực hành & tài liệu hóa

| # | Sự cố thường gặp | Lệnh kiểm tra chính | Nguyên nhân phổ biến |
| :-: | :--- | :--- | :--- |
| 1 | Báo *No Internet*, máy nhận IP `169.254.x.x` | `ipconfig /all` | Lỗi cấp phát DHCP (APIPA) hoặc đứt kết nối tới DHCP Server |
| 2 | `ping 8.8.8.8` thông nhưng không vào được web | `nslookup google.com` | Lỗi cấu hình DNS Server trên máy khách hoặc Modem |
| 3 | Không `ping` được Default Gateway | `ipconfig`, `ping <Gateway>` | Sai dải IP/Subnet, sai Gateway hoặc lỗi dây/cổng Switch |
| 4 | Mạng lúc có lúc không (Xung đột IP) | `arp -a`, `ipconfig` | Trùng IP tĩnh hoặc cắm Router Wifi phụ quên tắt DHCP |
| 5 | Mạng chậm, rớt gói (`Request timed out`) | `ping -t 8.8.8.8` | Nhiễu kênh Wifi 2.4GHz, suy hao quang cao hoặc nghẽn băng thông |
| 6 | Không vào được một hệ thống/dịch vụ cụ thể | `tracert`, `telnet` / Browser | Lỗi định tuyến ISP, chặn Firewall hoặc sai Port Forwarding |
| 7 | Wifi đầy vạch nhưng không có Internet | `ping <Gateway>`, `ping 8.8.8.8` | Mất kết nối WAN/PPPoE trên Modem hoặc đứt cáp quang |

*(Xem hướng dẫn chi tiết từng bước xử lý tại [CHECKLIST_XU_LY_SU_CO.md](docs/CHECKLIST_XU_LY_SU_CO.md)).*

---

## 4. Kết quả thực hành Chẩn đoán & Sửa lỗi trên Cisco Packet Tracer

### 4.1. Sơ đồ Lab Xử lý Sự cố (`R-GW`, `SW-LAN`, `PC-1`, `PC-2`, `DNS-Web-Server`)
![Sơ đồ Lab Troubleshooting](screenshots/01_topology.png)

### 4.2. Tình huống 1: Phát hiện & Khắc phục lỗi mất DHCP (gán nhầm VLAN) trên `PC-1`
* **Trước khi sửa (`DHCP request failed`):**
  ![Lỗi mất DHCP trên PC-1](screenshots/02_dhcp_failed_before.png)
* **Sau khi sửa (chuyển cổng `Fa0/2` về đúng VLAN 1 → nhận IP `192.168.1.11`, DNS `8.8.8.8`):**
  ![Khắc phục DHCP thành công trên PC-1](screenshots/03_dhcp_fixed_after.jpg)

### 4.3. Tình huống 2: Phát hiện & Khắc phục lỗi DNS trên `PC-2`
* **Trước khi sửa (sai DNS `1.2.3.4` → báo `Host Name Unresolved`):**
  ![Lỗi DNS trên PC-2](screenshots/04_dns_error_before.png)
* **Sau khi sửa (cập nhật DNS `8.8.8.8` → truy cập thành công `http://google.com`):**
  ![Khắc phục lỗi DNS thành công trên PC-2](screenshots/05_dns_fixed_after.png)

### 4.4. Tình huống 3: Kiểm tra định tuyến (`tracert 8.8.8.8`) & Bảng ARP (`arp -a`)
![Kết quả tracert và arp trên PC-1](screenshots/06_tracert_and_arp.png)

---

## 5. Cấu trúc thư mục dự án
- `configs/` — File cấu hình CLI cho `R-GW` và `SW-LAN`.
- `docs/CHECKLIST_XU_LY_SU_CO.md` — Cẩm nang chi tiết 7 tình huống xử lý sự cố mạng thực tế.
- `docs/HUONG_DAN_THUC_HANH.md` — Quy trình tái hiện và xử lý lỗi trên Cisco Packet Tracer.
- `tools/net_diag.bat` — Script chẩn đoán nhanh trạng thái mạng trên Windows CLI.
- `screenshots/` — 6 ảnh minh chứng kết quả chẩn đoán và khắc phục lỗi (Trước & Sau khi sửa).

---

## 6. Mô tả ngắn để đưa vào CV
> **Xây dựng Quy trình & Thực hành Xử lý Sự cố Mạng (Cisco Packet Tracer & Windows CLI)**
> - Xây dựng checklist khoanh vùng và xử lý 7 sự cố mạng thực tế phổ biến (lỗi DHCP/VLAN, lỗi DNS, xung đột IP, suy hao đường truyền, lỗi NAT/Port) theo mô hình OSI.
> - Thực hành mô phỏng phát hiện và khắc phục lỗi mất DHCP, lỗi phân giải tên miền DNS trên Cisco Packet Tracer; thành thạo các lệnh chẩn đoán `ipconfig`, `ping`, `tracert`, `nslookup`, `arp`.
