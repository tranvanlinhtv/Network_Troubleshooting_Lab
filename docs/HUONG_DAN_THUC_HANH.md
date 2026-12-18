# Hướng dẫn Thực hành Project 4 trên Cisco Packet Tracer (Troubleshooting Lab)

## Bước 1: Kéo 5 thiết bị & Đấu 4 sợi dây
- Thiết bị: `1941` (`R-GW`), `2960-24TT` (`SW-LAN`), `PC-PT` (`PC-1`), `PC-PT` (`PC-2`), `Server-PT` (`DNS-Web-Server`).
- Đấu dây:
  - Dây thẳng (Copper Straight-Through):
    - `R-GW (GigabitEthernet0/0)` ↔ `SW-LAN (FastEthernet0/1)`
    - `SW-LAN (FastEthernet0/2)` ↔ `PC-1 (FastEthernet0)`
    - `SW-LAN (FastEthernet0/3)` ↔ `PC-2 (FastEthernet0)`
  - Dây chéo (Copper Cross-Over):
    - `R-GW (GigabitEthernet0/1)` ↔ `DNS-Web-Server (FastEthernet0)`

## Bước 2: Cấu hình `DNS-Web-Server` (Giả lập Google DNS & Web `8.8.8.8`)
1. Vào `DNS-Web-Server` → **Desktop → IP Configuration**:
   - IPv4 Address: `8.8.8.8`
   - Subnet Mask: `255.255.255.0`
   - Default Gateway: `8.8.8.1`
2. Vào tab **Services → DNS**:
   - Chọn **On**.
   - Name: `google.com`, Address: `8.8.8.8` → bấm **Add**.
3. Vào tab **Services → HTTP**: đảm bảo **HTTP = On**.

## Bước 3: Nạp cấu hình `R-GW` và tạo lỗi trên `SW-LAN`
- Copy toàn bộ file `configs/R-GW.txt` dán vào CLI của `R-GW`.
- Copy toàn bộ file `configs/SW-LAN.txt` dán vào CLI của `SW-LAN` (cố tình tắt cổng `Fa0/2` để tạo lỗi mất DHCP cho `PC-1`).

## Bước 4: Thực hành Chẩn đoán & Sửa 3 tình huống lỗi

### Tình huống 1: Lỗi mất DHCP / APIPA (`169.254.x.x`) trên `PC-1`
1. **Phát hiện lỗi:** Vào `PC-1` → **Desktop → IP Configuration** → chọn **DHCP** → thấy báo **`DHCP failed. APIPA is being used`** (`169.254.x.x`).
2. **Sửa lỗi:** Vào `SW-LAN` → CLI → bật lại cổng `Fa0/2`:
   ```cisco
   enable
   configure terminal
   interface fa0/2
    no shutdown
   end
   write memory
   ```
3. **Xác nhận:** Bấm tua nhanh `>>`, vào lại `PC-1` bấm **Static** rồi bấm lại **DHCP** → nhận thành công **`192.168.1.11`**.

### Tình huống 2: Lỗi DNS (`ping 8.8.8.8` thông nhưng không vào được `google.com`) trên `PC-2`
1. **Tạo lỗi:** Vào `PC-2` → **Desktop → IP Configuration** → chọn **Static**:
   - IP: `192.168.1.20`, Subnet: `255.255.255.0`, Gateway: `192.168.1.1`, **DNS Server: `1.2.3.4`** *(cố tình nhập sai DNS)*.
2. **Chẩn đoán:**
   - Mở **Command Prompt** trên `PC-2`, gõ `ping 8.8.8.8` → **Reply 100%**.
   - Mở **Web Browser** trên `PC-2`, gõ `google.com` → báo **`Host Name Unresolved`** (lỗi DNS!).
3. **Sửa lỗi:** Vào lại **IP Configuration** của `PC-2`, đổi **DNS Server** thành **`8.8.8.8`** (hoặc chuyển sang **DHCP**).
4. **Xác nhận:** Mở lại **Web Browser** gõ `google.com` → vào được trang web ngay!

### Tình huống 3: Kiểm tra đường đi gói tin (`tracert`) & Bảng ARP (`arp -a`)
- Trên `PC-1` → **Desktop → Command Prompt**, gõ:
  - `tracert 8.8.8.8`
  - `arp -a`
- Chụp ảnh kết quả và lưu file Packet Tracer thành `Project4_Troubleshooting_Lab.pkt`.
