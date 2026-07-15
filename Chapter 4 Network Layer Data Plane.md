# Dịch vụ và  giao thức
- chuyển segment đến host
	- sender :encapsulate segment thành datagram r gửi qua link layer 
	- receiver: đưa segment vào transport layer protocol

- Chỉ có hosts và routers
- routers nhiem jvuj là đọc header ở datagram, rồi chuyển datagram từ input ports sang output port để chueyern datagram theo dạng đường idk wtf is this talkin  bout fr

# 2 Chức năng chính tầng network
- forwarding: đưa packets từ router input link đến đúng router output link
- routing: định tuyến đường đi  để tìm đươnggf đi packet từ src đến des

# Data plane and control plane
- data plane: local, per router function, quyết định cách datagram đến cổng input router đưuocj forward ntn đến output router
- Control plane: network-wide logic, quyết định tuyến đường router đích router đi từ src đến des
	- 2 cách control plane
		- traditional routing algorithms: cài đặt trong routers (Router làm cả control plane và dataplane )
		- software-defined networking (SDN): cài đặt remotely ở server (router làm data plane, control plane sẽ được remote controller từ server sử dụng thuật toán định tuyến)
![[Pasted image 20260614220735.png]]
![[Pasted image 20260614220740.png]]

# The internet Protocol
![[Pasted image 20260614081433.png]]
- **Định dạng gói tin IPv4 và Phân mảnh (Fragmentation)**
- IP address:  địa chỉ 32-bit gán với mỗi host/router *interface*
- interface: connection giữa host/router và physical link (ví dụ một router có 2 interfaces, Ethernet có dây và wireless 802.11)
## subnets: nơi các device interface có thể reach physically đến nhauy mà ko phải đi qua router
	- 32 bit của IP được chia thành 2 mảng, subnet part và hostpart
- Mấy cục xanh xanh trong ảnh là subnet
![[Pasted image 20260614083520.png]]
- IP addressing: CIDR (Classless InterDomain Routing)
	- dạng address là a.b.c.d/x - x là # bits lấy ra làm subnet park
	![[Pasted image 20260614083951.png]]
- DHCP: Dynamic Host Configuration Protocol
	- lấy IP động từ network server 
	1.  host broadcasts có server DHCP k (DHCP discover)
	2. DHCP server trả respond là t ở đây (DHCP offer)
	3. host requesst IP ADDr (DHCP request)
	4. DHCP gửi address (DHCP ACK)
	- DHCP ko chỉ trả IP address list mà còn gửi address của first hop router
	- tên và IP của DNS server
	- network mask

# NAT: network address translation
- Tất cả máy trong mạng local chỉ dùng 1 public IPv4 addr thôi 
![[Pasted image 20260614085425.png]]

- cài đặt (implementation):
	- outgoing datagram: đổi src (IP addr, port #) của mọi datagram dầu ra thành (NAT IP address, new port #)
		- server sẽ trả về theo ip của nt và port
	- NAT translation table: bảng mapping sourc máy và port cùng nat ip 
	- incoming datagram: thay lại (NAT IP address, new port #) của mọi incoming datagram thành (IP addr, port #) từ bảng NAT TB


## IPV6
- địa chỉ 128 bit (vì IPV4 32bit dùng hết r :v)
![[Pasted image 20260614090014.png]]
- so với IPV4 -> thiếu checksum,fragmentation/reassembly, ko có option

	 Quan trọng là không phải devices cũ nào cũng hỗ trợ IPV4 -> cần cái j đấy để truyển đổi 
-> sử dụng tunnelling: vứt IPV6 Datagram vào payload của IPV4 của IPV4 router 
![[Pasted image 20260614090237.png]]

	So sánh giữa 2 IPV6 kết nối và IPV4 kết nối IPv6
[![[Pasted image 20260614090337.png]]

![[Pasted image 20260614090415.png]]

# Kiến trúc Router
- Chia làm 2 phần:
	- Định tuyến (control plane/ software) xây dựng thuật toán định tuyến trong milisecond time frame
	- forwarding (data plane/ hardware) chuyển hướng trong nano time frame

![[Pasted image 20260614092251.png]]

Đầu vào router input ports
Gồm line termination (physical layer)
link layer protocol (receiv)
lookup,forwarding queueing:
- đọc header -> lookup output port dùng bảng forward (trong input port memory match + action) được tạo từ thuật toán định tuyến để chuyển hướng
- queueing xảy ra khi datagram đến nahnh hơn tốc độ chuyển tiếp
- estination-based forwarding: chuyển tiếp dựa vào mỗi địa chỉ IP đích
- generalized forwarding: chuyển hướng dựa trên mọi loại tập hợp trong các trường ở header
![[Pasted image 20260614092500.png]]
![[Pasted image 20260614092834.png]]
## Longest prefix matching
- Khi tìm kiếm cho entry ở forwarding table cho mọi địa chỉ đích -> luôn lấy address prefix lớn nhất mà phù hợp với địa chỉ đích
## Switching fabrics
- chuyển packet từ input link sang đúng output link
- Switching Rate: tốc độc cuyển packets từ input sang output 
![[Pasted image 20260614093044.png]]
3 loại switching fabrics;
![[Pasted image 20260614093208.png]]
### Switching via memory
- router đời thứ nhất:
	- CPU phải diều khiển switching ở máy cũ
	- packet thì vứt vào memory của hệ thống
	- tốc độ phụ thuộc vào bằng thông memory
	- ![[Pasted image 20260614093345.png]]
### Switching via a bus
- datagram từ input port memory -> output port memory thông qua shared bus
- bus contention: tốc độ switch phụ thuộc vào băng thông bus
- ![[Pasted image 20260614093529.png]]
## Switching via interconnection network
	sử dụng ma trận mạng crossbar, mạng closm hoặc cái khác để phát triển để kết nối các bộ xử lý trong hệ thống đa xử lý
- multistage switch: chuyển mạch đa tầng là bộ chuyển mạch kích thước n × n được xây dựng từ nhiều tầng gồm các bộ chuyển mạch nhỏ hơn.
- Khai thác tính song song:
	- phân mảnh gói datagram thành các cell cố định khi vào
	- chuyển các ô qua cấu trúc chuyển mạch rồi ghép lại ban đầu khi gói tin đi ra 

![[Pasted image 20260614093724.png]]

mỗi cái multistage chia coi là một mặt phẳng, khi chồng các mặt phẳng thì có thể speed up tốc độ
## Input port queuing
- Head-of-the-Line (HOL) blocking: datagram ở đầu queue chặn queue khác đi vào
## Output port queuing
![[Pasted image 20260614100146.png]]
## Buffer MMManagement

- drop: chọn packetnaof để add,drop khi full
	- tail drop: drop packet đến
	- priority: drop dựa trên một basis
- marking: chọn packet để mark signal congestion
![[Pasted image 20260614100230.png]]
## Packet Scheduling: FCFS
- packet scheduling: lựa chọn packet nào đươc gửi đến link tiếp:
	- first come, first served
	- priority
		- casc packets đi đến sẽ phải classify r send từ higest priority quêu mà có bufered packetspackets
		- ![[Pasted image 20260614100826.png]]
	-  round robin
		- classify r serr er scan cyuclically qua casc class rooif guiwr 1 packet haonf chinr htuwf each class theo thứ tự
		- ![[Pasted image 20260614101009.png]]
	- weighted fair queueing
		- Weighted Fair Queuing (WFQ): giống round robin nma mỗi class có thêm trọng số 
		- ![[Pasted image 20260614101116.png]]

- FCFS: packet gửi đi theo thứ tự đến output port  (FIFO)

# Generalized forwarding: match plus action
- Mỗi router chứa bảng chuyển tiếp (flow table/ forwarding table)
- "match plus action": kiểm tra khớp bits ở packet đến, rồi hoạt động 
	- destination-based forwarding: forward đặt từ dest IP addr
	- generalized forwarding: 
		- Nhiều trường header có thể quyết định action
		- nhiều loại action : drop/copy/modify/log packet
- Flow table abstraction:
	- flow: định nghĩa bởi giá trị trong header
	- generalized forwarding: luật xử lý packet
		- match: pattern values in packet header fields
		- actions: for matched packet: drop, forward, modify, matched packet or send matched packet to controller
		- priority: disambiguate overlapping patterns
		- counters: #bytes and #packets
Bảng flow table entries của openflow
![[Pasted image 20260614221213.png]]

![[Pasted image 20260614221258.png]]
![[Pasted image 20260614221303.png]]

- match+action: trừu tượng hóa giúp nhất thể hóa các loại devices khác nhau
![[Pasted image 20260614221401.png]]
-



## Middleboxes
- bất kỳ middlebox nào thực hiện chức năng ngoài các chức năng thông thường và tiêu chuẩn của bộ định tuyén IP trên đường truyền dữ liệu giữa máy chủ nguồn và máy chủ đích (vd: firewall, NAT, Load Balancer, proxy, cache)