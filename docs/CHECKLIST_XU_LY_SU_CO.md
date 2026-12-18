# Cẩm nang Xử lý 7 Sự cố Mạng Thực tế (Troubleshooting Checklist)

Tài liệu tổng hợp các tình huống sự cố khách hàng thường gặp nhất và quy trình xử lý chuẩn của Kỹ thuật viên Internet.

---

## Case 1: Máy tính báo "No Internet" và nhận IP `169.254.x.x`
- **Hiện tượng:** Biểu tượng mạng có chấm than vàng / quả địa cầu, không truy cập được mạng nội bộ lẫn Internet.
- **Lệnh kiểm tra:**
  ```cmd
  ipconfig /all
  ```
  Thấy `IPv4 Address` có dạng `169.254.x.x` (địa chỉ tự cấp APIPA của Windows khi không xin được IP từ DHCP Server).
- **Nguyên nhân:**
  - Dịch vụ DHCP trên Modem/Router bị tắt hoặc cạn dải IP (pool đầy).
  - Dây mạng cắm lỏng, sai chuẩn bấm hoặc cổng Switch đang bị gán nhầm VLAN không có DHCP.
- **Cách khắc phục:**
  1. Kiểm tra dây mạng và đèn tín hiệu cổng LAN.
  2. Chạy lệnh xin cấp lại IP mới:
     ```cmd
     ipconfig /release
     ipconfig /renew
     ```
  3. Nếu vẫn không nhận IP, kiểm tra lại cấu hình DHCP Pool trên Router/Modem hoặc khởi động lại thiết bị.

---

## Case 2: Ping `8.8.8.8` thông nhưng không mở được trình duyệt web
- **Hiện tượng:** Khách hàng báo không vào được Facebook, Google, báo mạng... nhưng kiểm tra đường truyền vẫn có tín hiệu.
- **Lệnh kiểm tra:**
  ```cmd
  ping 8.8.8.8
  nslookup google.com
  ```
  Kết quả: `ping 8.8.8.8` trả về `Reply` bình thường, nhưng `nslookup google.com` báo `timed out` hoặc không phân giải được ra địa chỉ IP.
- **Nguyên nhân:** Lỗi **DNS Server** (DNS cấu hình tay bị sai, DNS nhà mạng tạm thời chập chờn, hoặc cache DNS trên máy bị lỗi).
- **Cách khắc phục:**
  1. Xóa bộ nhớ đệm DNS trên Windows:
     ```cmd
     ipconfig /flushdns
     ```
  2. Đổi DNS sang DNS công cộng ổn định (Google DNS `8.8.8.8` / `8.8.4.4` hoặc Cloudflare `1.1.1.1`) trên card mạng máy khách hoặc cấu hình trong phần DHCP của Router.

---

## Case 3: Không `ping` được Default Gateway
- **Hiện tượng:** Mất hoàn toàn kết nối mạng nội bộ và Internet.
- **Lệnh kiểm tra:**
  ```cmd
  ipconfig
  ping <Default_Gateway>
  ```
  (Ví dụ: `ping 192.168.1.1` báo `Request timed out` hoặc `Destination host unreachable`).
- **Nguyên nhân:**
  - Đứt cáp mạng, đầu bấm RJ45 tiếp xúc kém, hoặc card mạng đang bị Disable.
  - Máy tính đặt IP tĩnh sai lớp mạng (Subnet) hoặc điền sai địa chỉ Default Gateway.
- **Cách khắc phục:**
  1. Kiểm tra đèn LAN trên máy tính và Switch/Modem (nếu không sáng -> thay dây test thử).
  2. Kiểm tra lại thông số IP tĩnh/Subnet Mask/Gateway xem có cùng lớp mạng với Router không, hoặc chuyển về chế độ nhận IP động (DHCP).

---

## Case 4: Xung đột địa chỉ IP (IP Conflict) – Mạng chập chờn khi cắm thêm Router phụ
- **Hiện tượng:** Văn phòng có máy vào được mạng, máy không; thỉnh thoảng rớt mạng rồi tự có lại sau khi khách hàng tự mua thêm bộ phát Wifi cắm vào.
- **Lệnh kiểm tra:**
  ```cmd
  ipconfig /all
  arp -a
  ```
  Kiểm tra xem Default Gateway có bị trùng hoặc các máy có đang nhận 2 dải IP khác nhau không (ví dụ máy nhận `192.168.1.x`, máy nhận `192.168.0.x`).
- **Nguyên nhân:**
  - Cắm dây từ Modem chính vào cổng LAN của Router Wifi phụ nhưng **quên tắt DHCP Server** trên Router phụ (gây ra 2 DHCP Server cấp IP chồng chéo nhau).
  - Hoặc 2 thiết bị (ví dụ máy in và PC) bị đặt trùng cùng 1 địa chỉ IP tĩnh.
- **Cách khắc phục:**
  1. Đăng nhập vào trang quản trị Router Wifi phụ → **tắt chế độ DHCP** (chuyển sang chế độ Access Point / Bridge) và đổi IP quản trị của Router phụ khác với Modem chính (ví dụ Modem chính `.1.1` thì Router phụ `.1.2`).
  2. Quy hoạch lại vùng `excluded-address` cho các thiết bị dùng IP tĩnh (Camera, Máy in, Server).

---

## Case 5: Mạng chậm, chơi game/gọi video bị giật lag, mất gói tin
- **Hiện tượng:** Vẫn vào được web nhưng tải chậm, cuộc gọi hay bị đứng hình.
- **Lệnh kiểm tra:**
  ```cmd
  ping 8.8.8.8 -n 20
  ping <Default_Gateway> -n 20
  ```
  So sánh 2 kết quả:
  - Nếu `ping` tới **Gateway** đã bị trễ cao (`>10ms` với Wifi hoặc `>1ms` với dây) hoặc rớt gói → Lỗi nằm ở **mạng nội bộ** (nhiễu sóng Wifi, xa bộ phát, dây LAN kém).
  - Nếu `ping` tới Gateway rất tốt (`<1ms`), nhưng `ping 8.8.8.8` rớt gói / trễ cao → Lỗi nằm ở **đường truyền WAN/Internet** (suy hao quang cao, nghẽn băng thông do có máy tải nặng).
- **Cách khắc phục:**
  - Nếu lỗi Wifi: chuyển sang băng tần **5GHz**, đổi kênh phát (Channel 1, 6, 11 cho 2.4GHz), dời vị trí đặt Access Point thoáng hơn.
  - Nếu lỗi đường truyền quang: kiểm tra chỉ số suy hao quang (Rx Power trên Modem, lý tưởng từ `-15 dBm` đến `-25 dBm`), vệ sinh đầu nối quang hoặc kiểm tra gập gãy dây nhảy quang.

---

## Case 6: Không truy cập được Camera / Dịch vụ từ ngoài Internet
- **Hiện tượng:** Trong văn phòng vẫn xem được Camera nội bộ (`192.168.10.10`), nhưng đi ra ngoài dùng 4G hoặc mạng khác thì không xem được.
- **Lệnh kiểm tra:**
  - Kiểm tra IP WAN trên Router có phải IP Public thật không (hay đang bị CGNAT `100.64.x.x`).
  - Kiểm tra luật **Port Forwarding (Static NAT)** và thử `tracert <IP_Public>`.
- **Nguyên nhân:**
  - Thiết bị Camera bị đổi IP nội bộ do để DHCP (không đặt IP tĩnh).
  - Cấu hình sai Port ngoài / Port trong hoặc Firewall trên Router/Server đang chặn port đó.
- **Cách khắc phục:**
  1. Đặt **IP tĩnh** cho đầu ghi Camera/Server.
  2. Mở đúng cổng TCP/UDP tương ứng trong mục Port Forwarding / NAT trên Router.
  3. Kiểm tra lại bằng máy tính ngoài mạng (hoặc 4G).

---

## Case 7: Wifi đầy vạch nhưng không có Internet
- **Hiện tượng:** Điện thoại và laptop kết nối Wifi đầy vạch, `ping` vào Default Gateway thông, nhưng `ping 8.8.8.8` báo `Request timed out`.
- **Lệnh kiểm tra:**
  ```cmd
  ping <Default_Gateway>
  ping 8.8.8.8
  ```
- **Nguyên nhân:** Mất kết nối từ Modem ra nhà mạng (đèn **LOS** đỏ trên Modem quang do đứt cáp quang, hoặc đèn **Internet/PON** tắt do lỗi tài khoản PPPoE / treo Modem).
- **Cách khắc phục:**
  1. Quan sát đèn trạng thái trên Modem/ONT quang:
     - Đèn **LOS nháy đỏ**: Mất tín hiệu quang → kiểm tra dây nhảy quang (Patch Cord) xem có tuột/gập không, nếu vẫn đỏ thì báo kỹ thuật tuyến kiểm tra hộp cáp tập điểm (OFP).
     - Đèn **PON xanh** nhưng không có mạng: Đăng nhập Modem kiểm tra phiên quay số **PPPoE** hoặc khởi động lại Modem.
