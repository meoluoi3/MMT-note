LEARN [[Chapter 4 Network Layer Data Plane]]
- **4.1 Tổng quan về Tầng mạng (Overview of Network Layer)**
    - 4.1.1 Chuyển tiếp và Định tuyến: Mặt phẳng dữ liệu và Mặt phẳng điều khiển (Forwarding and Routing: The Data and Control Planes)
    - 4.1.2 Mô hình dịch vụ mạng (Network Service Model)
- **4.2 Bên trong một bộ định tuyến có gì? (What’s Inside a Router?)**
    - 4.2.1 Xử lý tại cổng vào và Chuyển tiếp dựa trên đích đến (Input Port Processing and Destination-Based Forwarding)
    - 4.2.2 Chuyển mạch (Switching)
    - 4.2.3 Xử lý tại cổng ra (Output Port Processing)
    - 4.2.4 Hàng đợi xảy ra ở đâu? (Where Does Queuing Occur?)
    - 4.2.5 Lập lịch gói tin (Packet Scheduling)
- **4.3 Giao thức Internet (The Internet Protocol - IP): IPv4, Phân bổ địa chỉ, IPv6 và hơn thế nữa**
    - 4.3.1 Định dạng gói tin IPv4 (IPv4 Datagram Format)
    - 4.3.2 Phân bổ địa chỉ IPv4 (IPv4 Addressing)
    - 4.3.3 Biên dịch địa chỉ mạng (Network Address Translation - NAT)
    - 4.3.4 IPv6
- **4.4 Chuyển tiếp tổng quát và Mạng điều khiển bằng phần mềm (Generalized Forwarding and SDN)**
    - 4.4.1 Khớp điều kiện (Match)
    - 4.4.2 Hành động (Action)
    - 4.4.3 Các ví dụ của OpenFlow về Khớp-và-hành-động trong thực tế (OpenFlow Examples of Match-plus-action in Action)
- **4.5 Các thiết bị trung gian (Middleboxes)**
- **4.6 Tổng kết chương (Summary)**

--------------------------------------------------------------------------------

Chương 5: Tầng Mạng - Mặt Phẳng Điều Khiển (The Network Layer: Control Plane)

# đọc [[Chapter 5 Network Layer Control Plane]]
Chương này tập trung vào logic toàn mạng để tính toán đường đi của gói tin từ nguồn đến đích và cách quản lý mạng.

- **5.1 Giới thiệu (Introduction)**
- **5.2 Các thuật toán định tuyến (Routing Algorithms)**
    - 5.2.1 Thuật toán định tuyến trạng thái liên kết (The Link-State - LS Routing Algorithm)
    - 5.2.2 Thuật toán định tuyến vector khoảng cách (The Distance-Vector - DV Routing Algorithm)
- **5.3 Định tuyến nội vùng trong Internet: OSPF (Intra-AS Routing in the Internet: OSPF)**
- **5.4 Định tuyến giữa các nhà cung cấp dịch vụ: BGP (Routing Among the ISPs: BGP)**
    - 5.4.1 Vai trò của BGP (The Role of BGP)
    - 5.4.2 Quảng bá thông tin tuyến đường BGP (Advertising BGP Route Information)
    - 5.4.3 Xác định các tuyến đường tốt nhất (Determining the Best Routes)
    - 5.4.4 IP-Anycast
    - 5.4.5 Chính sách định tuyến (Routing Policy)
    - 5.4.6 Ghép nối các phần lại với nhau: Có mặt trên Internet (Putting the Pieces Together: Obtaining Internet Presence)
- **5.5 Mặt phẳng điều khiển SDN (The SDN Control Plane)**
    - 5.5.1 Bộ điều khiển SDN và Các ứng dụng điều khiển mạng SDN (The SDN Control Plane: SDN Controller and SDN Network-control Applications)
    - 5.5.2 Giao thức OpenFlow (OpenFlow Protocol)
    - 5.5.3 Tương tác giữa Mặt phẳng dữ liệu và Điều khiển: Một ví dụ (Data and Control Plane Interaction: An Example)
    - 5.5.4 SDN: Quá khứ và Tương lai (SDN: Past and Future)
- **5.6 Giao thức Thông điệp Điều khiển Internet (ICMP: The Internet Control Message Protocol)**
- **5.7 Quản lý mạng, SNMP và NETCONF/YANG (Network Management and SNMP, NETCONF/YANG)**
    - 5.7.1 Khung quản lý mạng (The Network Management Framework)
    - 5.7.2 Giao thức Quản lý Mạng Đơn giản (SNMP) và Cơ sở Thông tin Quản lý (MIB)
    - 5.7.3 Giao thức Cấu hình Mạng (NETCONF) và YANG
- **5.8 Tổng kết chương (Summary)**

--------------------------------------------------------------------------------

Chương 6: Tầng Liên kết và Mạng LAN (The Link Layer and LANs)

Chương này nghiên cứu cách dữ liệu được truyền qua từng liên kết vật lý hoặc logic riêng lẻ giữa các nút mạng liền kề.

- **6.1 Giới thiệu về Tầng liên kết (Introduction to the Link Layer)**
    - 6.1.1 Các dịch vụ do tầng liên kết cung cấp (The Services Provided by the Link Layer)
    - 6.1.2 Tầng liên kết được triển khai ở đâu? (Where Is the Link Layer Implemented?)
- **6.2 Các kỹ thuật Phát hiện và Sửa lỗi (Error-Detection and -Correction Techniques)**
    - 6.2.1 Kiểm tra chẵn lẻ (Parity Checks)
    - 6.2.2 Các phương pháp tính tổng kiểm (Checksumming Methods)
    - 6.2.3 Kiểm tra phần dư tuần hoàn (Cyclic Redundancy Check - CRC)
- **6.3 Các liên kết và Giao thức đa truy cập (Multiple Access Links and Protocols)**
    - 6.3.1 Các giao thức phân chia kênh truyền (Channel Partitioning Protocols)
    - 6.3.2 Các giao thức truy cập ngẫu nhiên (Random Access Protocols)
    - 6.3.3 Các giao thức truy cập lần lượt (Taking-Turns Protocols)
    - 6.3.4 DOCSIS: Giao thức tầng liên kết cho Truy cập Internet qua cáp (The Link-Layer Protocol for Cable Internet Access)
- **6.4 Mạng LAN chuyển mạch (Switched Local Area Networks)**
    - 6.4.1 Địa chỉ tầng liên kết và ARP (Link-Layer Addressing and ARP)
    - 6.4.2 Ethernet
    - 6.4.3 Các bộ chuyển mạch tầng liên kết (Link-Layer Switches)
    - 6.4.4 Mạng LAN ảo (Virtual Local Area Networks - VLANs)
- **6.5 Ảo hóa liên kết: Mạng đóng vai trò như Tầng liên kết (Link Virtualization: A Network as a Link Layer)**
    - 6.5.1 Chuyển mạch nhãn đa giao thức (Multiprotocol Label Switching - MPLS)
- **6.6 Mạng Trung tâm dữ liệu (Data Center Networking)**
    - 6.6.1 Kiến trúc trung tâm dữ liệu (Data Center Architectures)
    - 6.6.2 Các xu hướng trong Mạng trung tâm dữ liệu (Trends in Data Center Networking)
- **6.7 Nhìn lại: Một ngày trong vòng đời của một yêu cầu tải Trang Web (Retrospective: A Day in the Life of a Web Page Request)**
    - 6.7.1 Bắt đầu: DHCP, UDP, IP và Ethernet (Getting Started: DHCP, UDP, IP, and Ethernet)
    - 6.7.2 Tiếp tục khởi động: DNS và ARP (Still Getting Started: DNS and ARP)
    - 6.7.3 Tiếp tục khởi động: Định tuyến nội vùng tới máy chủ DNS (Still Getting Started: Intra-Domain Routing to the DNS Server)
    - 6.7.4 Tương tác giữa Client và Server Web: TCP và HTTP (Web Client-Server Interaction: TCP and HTTP)
- **6.8 Tổng kết chương (Summary)**