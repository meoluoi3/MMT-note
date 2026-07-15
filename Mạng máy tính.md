Application
Transportation
N 
L
P

Chương 1: Mạng Máy Tính và Internet (Computer Networks and the Internet)

- **Chuyển mạch gói (Packet Switching) vs. Chuyển mạch kênh (Circuit Switching):**
    - Chuyển mạch gói phân bổ tài nguyên theo nhu cầu (on-demand allocation), cho phép chia sẻ đường truyền tốt hơn và hỗ trợ số lượng người dùng đồng thời lớn hơn rất nhiều so với chuyển mạch kênh (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 27, 31). Tuy nhiên, nó có thể gây ra hiện tượng tắc nghẽn, dẫn đến trễ và mất gói tin khi bộ đệm bị tràn (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 31).
- **Bốn loại độ trễ mạng (Nodal Delay):**
    - **Trễ xử lý (Processing delay):** Thời gian router kiểm tra lỗi bit và xác định cổng đầu ra (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 36).
    - **Trễ hàng đợi (Queuing delay):** Phụ thuộc vào cường độ lưu lượng (La/R). Khi cường độ lưu lượng tiến tới 1, trễ hàng đợi sẽ tăng lên vô cùng (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 39-40).
    - **Trễ truyền tải (Transmission delay):** Tính bằng công thức L/R, là thời gian cần thiết để đẩy toàn bộ các bit của gói tin lên đường truyền vật lý (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 36-37).
    - **Trễ lan truyền (Propagation delay):** Tính bằng công thức d/s, là thời gian tín hiệu di chuyển từ nút này sang nút khác (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 37).
- **Mô hình phân tầng và Đóng gói (Protocol Layers & Encapsulation):** Giao thức Internet gồm 5 tầng: Application (thông điệp), Transport (segment), Network (datagram), Link (frame) và Physical (bit) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 50-52). Các thiết bị router ở lõi mạng chỉ xử lý đến tầng 3 (Network), switch xử lý đến tầng 2 (Link), còn host xử lý cả 5 tầng (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 52-53).

Chương 2: Tầng Ứng Dụng (Application Layer)

- **Kiến trúc mạng (Client-Server vs P2P):**
    - Kiến trúc P2P (Mạng ngang hàng) có ưu điểm lớn nhất là **khả năng tự mở rộng (self-scalability)** vì mỗi máy tính (peer) vừa tải file về vừa đóng góp băng thông tải file lên cho các peer khác (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 85).
    - Thời gian phân phối file trong P2P có giới hạn dưới là max{F/us​,F/dmin​,NF/(us​+∑ui​)}, luôn tối ưu hơn so với Client-Server khi số lượng người dùng tăng (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 140).
- **Web và HTTP:**
    - HTTP là giao thức không lưu trạng thái (stateless) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 122).
    - **Kết nối Non-persistent (HTTP/1.0):** Yêu cầu 2 RTT cho mỗi đối tượng (1 RTT thiết lập TCP, 1 RTT gửi request và nhận file) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 100-101).
    - **HTTP/2:** Giải quyết vấn đề tắc nghẽn đầu dòng (Head-of-Line blocking) của HTTP/1.1 bằng cách chia nhỏ các thông điệp và truyền xen kẽ (parallel) qua một kết nối TCP duy nhất (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 114).
- **Hệ thống phân giải tên miền (DNS):**
    - DNS sử dụng cơ sở dữ liệu phân tán và phân cấp (Root → TLD → Authoritative) để tránh tình trạng "điểm lỗi duy nhất" (single point of failure) và có khả năng mở rộng (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 127-128).
    - Phân biệt truy vấn đệ quy (recursive) và truy vấn lặp (iterative) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 130).
    - Bốn loại bản ghi (Resource Records): Type A (Hostname sang IP), Type NS, Type CNAME (tên bí danh), Type MX (máy chủ mail) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 132).

Chương 3: Tầng Giao Vận (Transport Layer)

- **Đặc tính của UDP và TCP:**
    - **UDP:** Không hướng kết nối (connectionless), không duy trì trạng thái, phần tiêu đề (header) chỉ có 8 byte. Các ứng dụng như DNS ưu tiên dùng UDP để tránh độ trễ thiết lập kết nối (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 196).
    - **TCP:** Truyền dữ liệu tin cậy, hướng kết nối, có cơ chế điều khiển luồng (flow control) và kiểm soát tắc nghẽn (congestion control) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 51).
- **Kiểm soát tắc nghẽn (Congestion Control):** TCP sử dụng thuật toán Khởi động chậm (Slow Start) và AIMD để chia sẻ băng thông công bằng. Nếu xảy ra mất gói do Timeout, TCP sẽ lập tức giảm cửa sổ tắc nghẽn (`cwnd`) xuống đi một nửa hoặc về mức tối thiểu (Tài liệu MMT2020-giaidap-cac-cauhoi-cuaSV.pdf, trang 11). TCP phân kênh dựa trên bộ 4 tham số (Source IP, Source Port, Dest IP, Dest Port) (Tài liệu MMT2020-giaidap-cac-cauhoi-cuaSV.pdf, trang 25).

Chương 4: Tầng Mạng - Mặt Phẳng Dữ Liệu (Network Layer: Data Plane)

- **Forwarding vs Routing:**
    - **Chuyển tiếp (Forwarding - Data Plane):** Là hành động cục bộ tại một bộ định tuyến (router) nhằm di chuyển một gói tin (datagram) từ cổng đầu vào (input) sang cổng đầu ra (output) phù hợp (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 319).
    - **Định tuyến (Routing - Control Plane):** Là logic toàn mạng xác định đường đi từ máy gửi đến máy nhận (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 319).
- **Kiến trúc bên trong Router (Switching Fabrics):**
    - Có 3 cách chuyển mạch nội bộ: Qua bộ nhớ (Memory), qua Bus chia sẻ, và qua Mạng kết nối chéo (Interconnection network/Crossbar). Chuyển mạch qua Crossbar là loại non-blocking (không bị chặn) cho phép xử lý song song nhiều gói tin (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 319-320).
- **Giao thức IP:** Nắm vững định dạng của IPv4 datagram, bao gồm các trường quan trọng như 32-bit IP nguồn/đích, Type of Service, TTL (Time to Live) và Header Checksum (Slide Chapter_4_v8.2.pdf, trang 70).

Chương 5: Tầng Mạng - Mặt Phẳng Điều Khiển (Network Layer: Control Plane)

- Mặt phẳng điều khiển chịu trách nhiệm chạy các thuật toán chọn đường (Path-selection algorithms). Các thuật toán này có thể được triển khai phân tán thông qua các giao thức định tuyến truyền thống như **OSPF, BGP** hoặc được quản lý tập trung thông qua bộ điều khiển **SDN (Software-Defined Networking)** (Slide Chapter_4_v8.2.pdf, trang 70).

Chương 6: Tầng Liên Kết và Mạng LAN (The Link Layer and LANs)

- **Chức năng Tầng liên kết:** Trong khi tầng vật lý truyền các bit riêng lẻ, tầng liên kết đóng gói dữ liệu thành các **Khung (Frames)** và truyền chúng qua lại giữa các phần tử mạng liền kề (neighbors) (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 52).
- **ARP và DHCP:** Khi một thiết bị mới kết nối vào mạng, nó dùng giao thức DHCP để xin cấp phát IP tự động. Quá trình này bắt đầu bằng việc gửi một thông điệp DHCP request được đóng gói trong một UDP segment và đặt trong một khung Ethernet **Broadcast** với địa chỉ MAC đích là địa chỉ broadcast (Sách Computer Networking A Top-Down Approach, 8th Edition, trang 514).

Bạn hãy bám sát danh sách trên kết hợp với các bài tập tính toán (như tính độ trễ truyền tải/lan truyền) để bao quát toàn bộ kiến thức kỳ thi nhé!