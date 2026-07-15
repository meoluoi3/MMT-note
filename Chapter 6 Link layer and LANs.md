# Link layer
- provide error dectection, correction, link layer addressing

terminology:
- hosts and routers = nodes
- communication channel that connects 2 hosts (the line) = link
- layer-2 packet: frame (encapsulate datagram)

*-> Link layer responsible of transfering datagram between 2 physically adjacent nodes*


## Link layer's services
* framing, link access: *encapsulate datagram to frame* , *channel access,* *MAC address in frame's header* 
* reliable delivery between adjacent nodes : using low bit error links
* Flow control : pacing between 2 nodes
* error detection: error from signal attenuation, noise -> detect error, drop or signal retransmission frame
* error correction: receiver identifies and correct bit errors (no transmission)
* half fuplex, full duplex:
	* half duplex means nodes at both end can transmist but not simultaneously 

### (NIC) network interface card 
- Link layer uses a NIC (network interface card to get signal and let cpu control)
![[Pasted image 20260615200922.png]]
cpu -> NIC -> NIC -> CPU

# Error detection, correction
- EDC: error detection and correction bits
- D: data protected by error checking (might also have header)
![[Pasted image 20260615201120.png]]
## Parity Checking

-
	set parity flag to 1 if its even, we have single and  2 dimension parity check (can find specificcally the placae)
	![[Pasted image 20260615201305.png]]
	![[Pasted image 20260615201239.png]]
	
## Internet checksum
- treat UDP segment as 16 bit integers, checksum ( addition of segment content)
- recevier compute checksum of received segmeant and comapre with checksum value in header 
## CRC Cyclic Redudancy check
- D: data bits (given)
- G: bit pattern (generator), of r+1 bits (given)
![[Pasted image 20260615201558.png]]

![[Pasted image 20260615201638.png]]

# multiple access protocols
2 types of link:
- point to point 
- broadcast 

	Problems with broadcast link
	-> collision when node receives >= 2 signals at the same time
![[Pasted image 20260615201923.png]]
ideal MAP :
	given multiple access channel (MAC) of rate R bps

 Three broad classes of MAC protocols:
 - channel partitioning: divide channel into smaller “pieces” (time slots, frequency, code), allocate a channel to a node
 - random access: channel not divided, allow collisions
 - taking turns: nodes take turns, but nodes with
more to send can take longer turns

## Channel Partitioning MAC protocols: 

### TDMA Time division multiple access

divide to time, each node use time in different time. fixed length slot (length = packet transmission time) 
![[Pasted image 20260615202036.png]]
### FDMA: frequency division multiple access
divided into frequency bands each  node use different frequency spectrum this one for frequency specturem
![[Pasted image 20260615202121.png]]

## Random access protocols
* transmit at full channel data R
*  allow collision

use protocols to detect and recover from collision

### Slotted ALOHA
![[Pasted image 20260615202143.png]]
assumptions:
* frame size same for all
* time divided into time slots
* operation:
	* when node obtain frame, transmit in next slot
	* if no collision, node can send new frame in next slot
	* if collision, node retransmit frame, the slots will have  have probability p to reduce collision again
![[Pasted image 20260615202209.png]]

### CSMA (carrier sense multiple access)

* simple CSMA: listen before transmit:
	* if channel idle: transmit entire frame
	* if channel busy: defer transmission

#### CSMA collisions
* a node doesnt hear other node's started transmission

* CSMA/CD: CSMA + collision detection: when saw abnormal energy signal come by -> reset
* CSMA/CA
![[Pasted image 20260615202322.png]]


## “Taking turns” MAC protocols

### channel partitioning MAC protocols:
- share channel at high load
- ineffiencit at low load: delay ni channel access 1/N 
### random access Mac protocols 
- efficient at low load: single node can fully utilize channel
▪ high load: collision overhead

### polling:
- centralized controller invites other nodes to transmit,
### token passing:
- only be able to send data if u have token, and then u pass to the next node


Summary of MAC protocols
Link Layer: 6-39
▪ channel partitioning, by time, frequency or code
	• Time Division, Frequency Division
▪ random access (dynamic),
	• ALOHA, S-ALOHA, CSMA, CSMA/CD
	• carrier sensing: easy in some technologies (wire), hard in others (wireless)
	• CSMA/CD used in Ethernet
	• CSMA/CA used in 802.11
▪ taking turns
	• polling from central site, token passing
	• Bluetooth, FDDI, token ring


# LANs
## Mac address
- 32 bit IP addr: network-layer
- 48 bit MAC (LAN/physical/ethernet) address: used locally to get frame from one interface to another interface (same subnet, IP-addressing sense)
each interface on LAN has unique 48-bit MAC address

## ARP: address resolution protocol 
each node saves ARP table:
	IP/MAC addresing mappings  < IP address; MAC address; TTL>
	TTL (Time to live) which after address mapping will be forgotten

Routing to another subnet: addressing
if send datagram from A to B via router R
then MAC des has to be router's MAC while IP stays the same as A and B


## Ethernet
- bus; all nodes connect in the sameline
- switched: all nodes connect to a switch
![[Pasted image 20260615202514.png]]
### 802.3 Ethernet standards: link & physical layers
![[Pasted image 20260615202526.png]]
![[Pasted image 20260615202531.png]]
![[Pasted image 20260615202536.png]]
![[Pasted image 20260615202541.png]]
## Ethernet switch
- link layer service
- createing differetn channels , avoid collision between pair of nodes
- Switch forwading table:
	- Self-learning: 
	- when receiving frame,  switch rmbs location of sender 
	-  uknown receivier, switch proceeded to broadcast to all other and the receiver will accept and sendback to A 
![[Pasted image 20260615202755.png]]![[Pasted image 20260615202803.png]]
![[Pasted image 20260615202814.png]]
**1. Mạng LAN Ảo (Virtual LANs - VLANs)**

**Động lực hình thành:** Khi quy mạng LAN cục bộ mở rộng, việc tất cả các thiết bị kết nối vào chung một miền quảng bá (single broadcast domain) sinh ra nhiều rắc rối. Mọi lưu lượng quảng bá ở tầng liên kết (như các gói tin ARP, DHCP) đều phải truyền qua toàn bộ mạng LAN, gây ra các vấn đề về suy giảm hiệu năng, bảo mật và quyền riêng tư. Thêm vào đó là những khó khăn về mặt quản trị hành chính. 
![[Pasted image 20260615203155.png]]
Ví dụ: một người dùng thuộc khoa Khoa học Máy tính (CS) chuyển văn phòng sang tòa nhà Điện kỹ thuật (EE); họ cắm máy tính vào switch vật lý của tòa nhà EE nhưng lại muốn tiếp tục thuộc về mạng logic của khoa CS.

**Khái niệm và Nguyên lý hoạt động:** VLAN (Mạng LAN ảo) giải quyết vấn đề này bằng cách cho phép một switch vật lý duy nhất được phân chia và cấu hình thành **nhiều switch ảo** thông qua phần mềm quản lý.

- **VLAN dựa trên cổng (Port-based VLAN):** Quản trị viên có thể nhóm các cổng (port) trên switch lại với nhau. Ví dụ: các cổng từ 1-8 được gán cho VLAN của khoa EE, các cổng từ 9-15 gán cho VLAN khoa CS. Khi đó, switch vật lý hoạt động giống như hai switch ảo riêng biệt.
- **Cô lập lưu lượng (Traffic isolation):** Các khung tin (frames) xuất phát từ các cổng 1-8 sẽ chỉ có thể đến được các cổng trong nhóm 1-8, hoàn toàn cách ly với các cổng 9-15.
- **Định tuyến giữa các VLAN:** Mặc dù dùng chung một switch vật lý, nhưng hai VLAN khác nhau được coi là hai mạng con (subnet) khác nhau. Để một máy tính ở VLAN EE giao tiếp được với máy tính ở VLAN CS, lưu lượng bắt buộc phải được chuyển qua một bộ định tuyến (Router).
- **Tính linh hoạt:** Ngoài việc gán theo cổng, VLAN cũng có thể được xác định dựa trên địa chỉ MAC của thiết bị cuối, hoặc địa chỉ mạng IP, giúp việc thêm/bớt thiết bị cực kỳ linh hoạt.
![[Pasted image 20260615203416.png]]
**Kết nối VLAN qua nhiều Switch (Trunking):** Khi hệ thống mạng trải rộng trên nhiều switch vật lý, người ta kết nối các switch này bằng các cổng đặc biệt gọi là **đường trục (Trunk link)**. Khung tin Ethernet thông thường khi đi qua đường trunk sẽ được chèn thêm một trường dữ liệu định danh theo chuẩn **802.1Q VLAN tag** (bao gồm Tag Protocol Identifier và Tag Control Information). Nhờ chiếc thẻ (tag) này, switch nhận có thể biết được gói tin thuộc về VLAN nào để chuyển tiếp cho chính xác.

---

**2. Ảo hóa liên kết: Chuyển mạch nhãn đa giao thức (Link Virtualization: MPLS)**

Khác với các mạng chuyển mạch gói thông thường, **MPLS (Multiprotocol Label Switching)** là công nghệ được phát triển vào cuối những năm 1990 với mục đích tăng cường tốc độ chuyển tiếp của các bộ định tuyến IP, bằng cách kết hợp ưu điểm của mạng mạch ảo (Virtual Circuit).

- **Chuyển tiếp dựa trên nhãn (Label-based forwarding):** Trong định tuyến IP truyền thống, các router phải dùng cơ chế _so khớp tiền tố dài nhất (longest prefix matching)_ để tìm cổng ra. Với MPLS, router phân loại gói tin IP và gắn thêm vào nó một **Nhãn (Label) có độ dài cố định** (20 bit). Ở các bước nhảy tiếp theo, router chỉ cần nhìn vào giá trị của nhãn này để tìm ra cổng chuyển tiếp siêu tốc, thay vì phải tra cứu phức tạp theo địa chỉ IP.
- **Hoạt động song song với IP:** MPLS không thay thế mạng IP mà hoạt động như một công nghệ bổ trợ. Dù sử dụng nhãn riêng để định hướng đi, gói tin datagram bên trong vẫn giữ nguyên địa chỉ IP gốc. Về bản chất, nó là một lược đồ "đường hầm" (tunneling scheme) chồng một hệ thống mạng lớp 2 lên trên nền tảng mạng lớp 3 hiện có.
- **Kỹ thuật lưu lượng:** MPLS cho phép cấu hình các luồng đường đi cụ thể thông qua mạng (Traffic Engineering), rất hữu ích trong việc đảm bảo chất lượng dịch vụ (QoS) hoặc thiết lập các mạng riêng ảo (VPN) qua mạng diện rộng.

---

**3. Mạng Trung tâm Dữ liệu (Data Center Networking)**

Các trung tâm dữ liệu (Data Center) của những công ty công nghệ khổng lồ (Amazon, Google, Microsoft, Facebook) chứa từ hàng chục ngàn đến hàng trăm ngàn máy chủ. Chúng phục vụ việc lưu trữ nội dung, điện toán đám mây, máy chủ tìm kiếm và khai phá dữ liệu.

**Các thách thức chính:** Một trung tâm dữ liệu phải có khả năng phục vụ số lượng kết nối máy khách khổng lồ, chạy đồng thời nhiều ứng dụng nội bộ, duy trì độ tin cậy tuyệt đối và đặc biệt là phải **tránh được các điểm nghẽn (bottlenecks)** trong xử lý và truyền tải dữ liệu.

**Kiến trúc mạng (Data Center Architecture):**

- **Top-of-Rack (TOR) Switch:** Các máy chủ trong trung tâm được xếp vào các giá đỡ (racks). Mỗi rack sở hữu một switch riêng nằm ở trên cùng để kết nối tất cả các máy chủ trong rack đó lại với nhau.
- **Mạng lưới kết nối đa tầng (Tiered Interconnection):** Các TOR switches sẽ kết nối lên tầng mạng cao hơn gồm các Tier-1, Tier-2 switches (hoặc mô hình Spine/Fabric switch như trong kiến trúc mạng Facebook F16) để tạo ra một đồ thị mạng giao nhau chằng chịt.
- **Mạng đa đường (Multipath):** Nhờ sự liên kết phong phú giữa các switch, có hàng loạt đường đi khả thi để kết nối giữa hai rack bất kỳ. Điều này mang lại hai lợi ích lớn: (1) Tăng mạnh băng thông truyền tải giữa các rack (có thể đẩy dữ liệu trên nhiều đường cùng lúc) và (2) Tăng cường độ tin cậy thông qua sự dư thừa (nếu một switch trung tâm hỏng, dữ liệu đi vòng qua switch khác).

**Xu hướng phát triển (Trends in Data Center Networking):**

- **Mạng điều khiển bằng phần mềm (SDN):** Tại các trung tâm dữ liệu lớn, việc định tuyến và kiểm soát tắc nghẽn đôi khi không còn dùng các giao thức chuẩn truyền thống (như OSPF) nữa, mà được quản lý tập trung bởi kiến trúc SDN (Software-Defined Networking) ở tầng ứng dụng.
- **Phần cứng tùy chỉnh:** Các ông lớn công nghệ hiện nay có xu hướng tự thiết kế, tự xây dựng phần mềm định tuyến và tối biến mọi thứ trong data center của mình từ router, switch cho tới card mạng.
- **Availability Zones (Vùng sẵn sàng):** Để đảm bảo an toàn, các trung tâm dữ liệu được nhóm lại thành các "vùng sẵn sàng" nằm cách nhau vài km. Khoảng cách này đủ gần để đồng bộ dữ liệu giao dịch ở tốc độ cực cao, nhưng cũng đủ xa để đảm bảo khả năng chịu lỗi (fault tolerance) nếu có thảm họa vật lý xảy ra tại một trung tâm.