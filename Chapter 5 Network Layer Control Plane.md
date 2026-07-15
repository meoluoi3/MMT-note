# Routing protocols
- mục đích  tìm đường đi "tốt"từ sending host s đến rêcving host thông qua các mạng của router
	- path: danh sách tuần tự routers mà gói tin phải đi qua từ src đến des host
	- "tốt": ở đây có thẻ tốt về mặt chi phí, tốc độ, ít bị nghẽn nhất etc
![[Pasted image 20260614222203.png]]

# Routing algorithm classification
![[Pasted image 20260614222219.png]]


1. Phân loại các thuật toán định tuyến

Các thuật toán định tuyến thường được phân loại dựa trên 3 tiêu chí chính:

- **Toàn cục (Global) vs. Phân tán (Decentralized):**
    - _Thuật toán định tuyến toàn cục:_ Yêu cầu phải biết toàn bộ cấu trúc liên kết của mạng và chi phí của tất cả các liên kết trước khi thực hiện tính toán. Thuật toán này thường được gọi là thuật toán trạng thái liên kết (Link-State - LS).
    - _Thuật toán định tuyến phân tán:_ Không nút nào có thông tin toàn cục. Thay vào đó, mỗi bộ định tuyến chỉ biết chi phí của các liên kết kết nối trực tiếp với nó, sau đó trao đổi thông tin với các nút hàng xóm theo quy trình lặp đi lặp lại để tìm ra đường đi. Đây gọi là thuật toán vector khoảng cách (Distance-Vector - DV).
- **Tĩnh (Static) vs. Động (Dynamic):** Thuật toán tĩnh có các tuyến đường thay đổi rất chậm theo thời gian (thường do con người cấu hình thủ công), trong khi thuật toán động cập nhật tuyến đường thường xuyên để phản hồi lại các thay đổi về chi phí liên kết hoặc cấu trúc mạng.
- **Nhạy cảm với tải (Load-sensitive) vs. Không nhạy cảm với tải (Load-insensitive):** Nếu chi phí của liên kết thay đổi linh hoạt tùy theo mức độ tắc nghẽn giao thông, đó là thuật toán nhạy cảm với tải. Tuy nhiên, các giao thức định tuyến Internet ngày nay (như OSPF, BGP) chủ yếu là không nhạy cảm với tải, nghĩa là chi phí liên kết không phản ánh rõ ràng mức độ tắc nghẽn hiện tại.

---

2. Thuật toán Trạng thái liên kết (Link-State - LS) / Thuật toán Dijkstra

Thuật toán LS nổi tiếng nhất là thuật toán Dijkstra. Các giao thức thực tế áp dụng thuật toán này là OSPF và IS-IS.

**Nguyên lý hoạt động:**

- **Quảng bá thông tin (Link-state broadcast/flooding):** Để có thông tin toàn cục, mỗi nút mạng (router) sẽ phát sóng (broadcast) một gói tin trạng thái liên kết chứa danh sách các hàng xóm trực tiếp của nó và chi phí kết nối đến các hàng xóm đó. Gói tin này được phát tới tất cả các nút khác trong toàn mạng.
- Nhờ sự quảng bá này, **tất cả các nút đều có chung một bản đồ mạng (topology) giống hệt nhau**.
- **Tính toán đường đi:** Mỗi nút sẽ tự chạy thuật toán Dijkstra để tính toán chi phí tuyến đường ngắn nhất từ chính nó (đóng vai trò là nút nguồn) tới tất cả các nút đích khác trong mạng, từ đó xây dựng bảng chuyển tiếp (forwarding table).

**Các bước chạy thuật toán Dijkstra:** Thuật toán lặp đi lặp lại. Ở bước khởi tạo, nút nguồn u chỉ biết chi phí đến các hàng xóm trực tiếp của nó, các nút khác được đặt chi phí bằng vô cùng (∞). Sau mỗi vòng lặp thứ k, thuật toán sẽ tìm ra và chốt được tuyến đường ngắn nhất đến k nút đích. Ở mỗi vòng lặp, nút u tìm kiếm một nút w chưa được chốt có chi phí nhỏ nhất, thêm w vào danh sách chốt, và sau đó cập nhật lại chi phí từ u qua w để đến các hàng xóm của w (nếu chi phí mới nhỏ hơn chi phí cũ).

**Độ phức tạp và Rủi ro:**

- _Độ phức tạp tính toán:_ Để tìm đường cho n nút, cần n(n+1)/2 phép so sánh. Do đó độ phức tạp trong trường hợp xấu nhất là O(n2), hoặc O(nlogn) nếu tối ưu tốt.
- _Hiện tượng dao động định tuyến (Oscillations):_ Nếu chi phí đường truyền phụ thuộc vào khối lượng lưu lượng, thuật toán LS có thể gây ra hiện tượng các luồng giao thông liên tục chuyển qua chuyển lại giữa các tuyến đường (chạy theo chiều kim đồng hồ rồi lại đảo sang ngược chiều kim đồng hồ) khiến mạng bị mất ổn định.

---

3. Thuật toán Vector khoảng cách (Distance-Vector - DV)

Khác với LS, thuật toán DV hoạt động phân tán, lặp đi lặp lại và không đồng bộ. Thuật toán này là nền tảng cho các giao thức như RIP và BGP.

**Nguyên lý hoạt động:** Thuật toán dựa trên **Phương trình Bellman-Ford (B-F)**: dx​(y)=minv​{c(x,v)+dv​(y)}. Nghĩa là: Chi phí từ nút x đến nút đích y bằng mức tối thiểu của (chi phí trực tiếp từ x đến hàng xóm v cộng với chi phí từ v đến đích y).

- Mỗi nút duy trì một mảng (vector) lưu trữ ước lượng chi phí khoảng cách từ nó đến tất cả các nút khác trong mạng, cùng với các vector khoảng cách của những hàng xóm trực tiếp.
- Theo thời gian, mỗi nút sẽ gửi vector khoảng cách của chính nó cho các hàng xóm. Khi một nút nhận được vector mới từ hàng xóm, nó sẽ dùng phương trình B-F để tính toán lại vector khoảng cách của chính mình.
- Quá trình này cứ tiếp diễn đến khi không còn nút nào thay đổi thông tin định tuyến (trạng thái hội tụ hay "quiescent state"). Thuật toán tự dừng và chỉ được kích hoạt lại khi có sự thay đổi chi phí liên kết nội bộ hoặc nhận được thông điệp cập nhật từ hàng xóm.

**Vấn đề và Giải pháp của thuật toán DV:**

- **Tin tốt đồn nhanh (Good news travels fast):** Khi chi phí của một liên kết giảm xuống, thông tin này sẽ hội tụ qua mạng rất nhanh chóng chỉ sau một vài lần cập nhật.
- **Vấn đề Đếm đến vô cùng (Count-to-infinity / Bad news travels slow):** Khi chi phí của một liên kết tăng vọt hoặc bị đứt, các nút mạng có thể rơi vào trạng thái vòng lặp định tuyến (routing loop) do sử dụng thông tin cũ của nhau. Hai nút sẽ liên tục cập nhật tăng chi phí đường đi nảy bật qua lại cho đến khi chi phí tiến đến vô cùng.
- **Giải pháp Đảo ngược độc (Poisoned Reverse):** Để giải quyết sự cố vòng lặp giữa hai nút liền kề, kỹ thuật Poisoned Reverse được sử dụng. Cụ thể: Nếu z định tuyến đến x thông qua y, thì z sẽ "nói dối" y rằng khoảng cách từ nó đến x là vô cùng (Dz​(x)=∞). Nhờ vậy, y sẽ không bao giờ định tuyến ngược lại thông qua z, cắt đứt vòng lặp. Tuy nhiên, kỹ thuật này không chống lại được vòng lặp liên quan đến 3 nút trở lên.

---

4. So sánh hai thuật toán LS và DV

- **Độ phức tạp thông điệp (Message complexity):** LS yêu cầu gửi thông báo cho tất cả các nút nên cần O(∣N∣∣E∣) thông điệp mỗi khi có sự thay đổi chi phí. Trong khi đó, DV chỉ yêu cầu trao đổi thông điệp với những hàng xóm trực tiếp.
- **Tốc độ hội tụ (Speed of convergence):** LS có tốc độ hội tụ nhanh (O(n2)) nhưng có thể bị dao động luồng (oscillations). DV hội tụ chậm hơn, phụ thuộc vào nhiều yếu tố và có nguy cơ gặp vòng lặp định tuyến cũng như sự cố "đếm đến vô cùng".
- **Độ bền bỉ / Mạnh mẽ (Robustness):** Khi một router bị lỗi hoặc bị tấn công:
    - Với LS: Router lỗi chỉ có thể quảng cáo sai chi phí của các đường dẫn kết nối trực tiếp với chính nó. Do mỗi nút tự chạy thuật toán cục bộ, lỗi được cô lập ở mức độ nhất định.
    - Với DV: Router lỗi có thể quảng cáo một chi phí đường đi sai lệch cho bất kỳ đích đến nào (ví dụ: thông báo có đường đi chi phí bằng 0 đến mọi nơi - "black-holing"). Vì kết quả tính toán của một nút được hàng xóm sử dụng trực tiếp để tính toán tiếp, lỗi trong DV sẽ lan truyền trên toàn bộ hệ thống mạng.

# **5.3 Định tuyến nội vùng trong Internet: OSPF (Intra-AS Routing in the Internet: OSPF)**
Trong kiến trúc của mạng Internet, các bộ định tuyến nằm trong cùng một **Hệ thống tự trị (Autonomous System - AS)** – tức là một mạng dưới quyền quản lý của một tổ chức (như một ISP hoặc mạng doanh nghiệp) – sẽ chạy cùng một thuật toán định tuyến. Giao thức này được gọi là **giao thức định tuyến nội vùng (intra-AS routing protocol)**.

Giao thức **OSPF (Open Shortest Path First)** và "người anh em" của nó là IS-IS hiện là những giao thức định tuyến nội vùng được sử dụng rộng rãi nhất trên Internet.

Dưới đây là chi tiết về nguyên lý hoạt động và các đặc điểm kiến trúc của OSPF:

1. Tổng quan và Nguyên lý hoạt động cơ bản

- **Ý nghĩa tên gọi:** Chữ **"Open" (Mở)** trong OSPF mang ý nghĩa rằng đặc tả của giao thức định tuyến này được cung cấp công khai (được định nghĩa trong tài liệu RFC 2328), trái ngược với các giao thức độc quyền do một số hãng thiết bị mạng (như Cisco với giao thức EIGRP cũ) phát triển.
- **Bản chất thuật toán:** OSPF là một **giao thức trạng thái liên kết (Link-State protocol)** cổ điển. Nó hoạt động dựa trên cơ chế quảng bá tràn ngập thông tin trạng thái liên kết (flooding of link-state information) và sử dụng **thuật toán Dijkstra** để tính toán đường đi ngắn nhất.
- **Quá trình xây dựng bản đồ mạng:** Mỗi bộ định tuyến (router) chạy OSPF sẽ tự xây dựng một bản đồ cấu trúc liên kết (topology map) hoàn chỉnh của toàn bộ Hệ thống tự trị (AS). Sau đó, mỗi router sẽ chạy thuật toán Dijkstra với chính nó là nút gốc (root node) để tính toán cây đường đi ngắn nhất đến tất cả các mạng con (subnets).
- **Truyền tải thông điệp:** Một điểm đặc biệt là các thông điệp quảng bá của OSPF được đóng gói **trực tiếp vào trong gói tin IP** (với trường IP Protocol = 89) thay vì sử dụng giao thức tầng giao vận như TCP hay UDP. Do đó, bản thân OSPF phải tự triển khai các cơ chế đảm bảo truyền tin tin cậy. Các router OSPF cũng liên tục gửi thông điệp HELLO đến các hàng xóm trực tiếp để kiểm tra xem liên kết còn hoạt động hay không.

2. Các tính năng và Cải tiến nổi bật của OSPF

So với các giao thức định tuyến thế hệ cũ (như RIP), OSPF mang lại nhiều tính năng nâng cao vô cùng quan trọng:

- **Bảo mật (Security):** Tất cả các thông điệp trao đổi giữa các router OSPF đều có thể được xác thực (authenticated). Điều này ngăn chặn những kẻ tấn công (hoặc sinh viên mạng máy tính "nghịch ngợm") tiêm các thông tin định tuyến giả mạo vào mạng. OSPF hỗ trợ xác thực bằng mật khẩu đơn giản (plaintext) hoặc xác thực mã hóa mạnh **MD5** (sử dụng khóa bí mật chia sẻ và mã băm để chống lại các cuộc tấn công phát lại - replay attacks).
- **Hỗ trợ nhiều đường đi có cùng chi phí (Multiple same-cost paths):** Nếu OSPF tính toán được nhiều đường đi khác nhau nhưng có chi phí (cost) bằng nhau để đến một đích, nó cho phép sử dụng tất cả các đường đi này để cân bằng tải (load balancing), thay vì bắt buộc chỉ chọn một đường duy nhất.
- **Hỗ trợ định tuyến Multicast:** OSPF có các bản mở rộng như **MOSPF** (Multicast OSPF) sử dụng chính cơ sở dữ liệu liên kết hiện tại để hỗ trợ việc truyền dữ liệu theo nhóm (multicast routing).

3. Kiến trúc OSPF Phân cấp (Hierarchical OSPF)

Đây là đặc điểm quan trọng nhất giúp OSPF có khả năng mở rộng (scale) để áp dụng cho các mạng ISP khổng lồ. Thay vì bắt mọi router phải nhớ bản đồ của hàng chục ngàn router khác, OSPF cho phép cấu hình phân cấp Hệ thống tự trị thành hai mức: **Các vùng cục bộ (Local areas)** và **Vùng đường trục (Backbone area)**.

Kiến trúc này phân chia các bộ định tuyến thành các vai trò chuyên biệt:

- **Internal routers (Router nội vùng):** Là các router chỉ nằm bên trong một vùng (Area) cụ thể. Chúng chỉ quảng bá thông tin trạng thái liên kết (Link-State broadcast) cho các router khác **trong cùng vùng đó**. Chúng nắm giữ bản đồ chi tiết của vùng mình, nhưng không biết cấu trúc chi tiết của vùng khác (chỉ biết hướng để đi ra ngoài).
- **Area border routers (Router biên của vùng):** Nằm ở ranh giới giữa một vùng cục bộ và vùng Backbone. Nhiệm vụ của chúng là "tóm tắt" (summarize) thông tin về khoảng cách đến các mạng con trong vùng của mình, sau đó quảng bá các thông tin tóm tắt này vào vùng Backbone.
- **Backbone routers (Router đường trục):** Là các router nằm trong vùng Backbone (vùng trung tâm kết nối tất cả các vùng cục bộ lại với nhau). Chúng chạy thuật toán OSPF giới hạn trong phạm vi mạng đường trục.
- **Boundary routers (Router ranh giới AS):** Là cánh cổng kết nối hệ thống tự trị (AS) hiện tại với các hệ thống tự trị khác (các mạng ISP khác).

**Đường đi của một gói tin qua các vùng:** Khi một gói tin cần đi từ Vùng 1 sang Vùng 3 trong cùng một AS, quá trình định tuyến bắt buộc phải tuân theo luồng sau: Gói tin từ router nội vùng được định tuyến đến **Area border router** của Vùng 1 (intra-area routing) → Đi qua **vùng Backbone** để đến Area border router của Vùng 3 → Điểm cuối cùng là định tuyến nội vùng bên trong Vùng 3 để đến đích.

# **5.4: Định tuyến giữa các nhà cung cấp dịch vụ - BGP (Routing Among the ISPs: BGP)**

Như đã biết, OSPF là giao thức định tuyến nội vùng (hoạt động bên trong một mạng AS). Tuy nhiên, để định tuyến các gói tin xuyên qua nhiều AS khác nhau (ví dụ từ một smartphone ở Việt Nam đến một server ở Thung lũng Silicon), Internet cần một giao thức định tuyến liên vùng (inter-AS routing protocol). Giao thức tiêu chuẩn duy nhất đảm nhận nhiệm vụ này chính là **BGP (Border Gateway Protocol)**, được mệnh danh là "chất keo" gắn kết hàng ngàn mạng ISP trên Internet lại với nhau.

---

5.4.1 Vai trò của BGP (The Role of BGP)

Thay vì định tuyến đến một địa chỉ đích cụ thể, BGP định tuyến các gói tin đến các **tiền tố mạng (CIDRized prefixes)**, trong đó mỗi tiền tố đại diện cho một mạng con (subnet) hoặc một tập hợp các mạng con (ví dụ: `138.16.68/22`).

Là một giao thức định tuyến liên vùng, BGP cung cấp cho mỗi bộ định tuyến (router) hai chức năng cực kỳ quan trọng:

1. **Thu thập thông tin khả năng tiếp cận tiền tố (prefix reachability information) từ các AS hàng xóm:** BGP cho phép một mạng con "quảng bá" sự tồn tại của nó cho toàn bộ phần còn lại của Internet. Nếu không có BGP, mỗi mạng con sẽ là một hòn đảo cô lập, không ai biết tới.
2. **Xác định tuyến đường "tốt nhất" (best routes) đến các tiền tố:** Khi một router nhận được thông tin về nhiều đường đi khác nhau đến cùng một tiền tố, nó sẽ chạy thuật toán chọn đường của BGP (dựa trên chính sách và thông tin tiếp cận) để quyết định tuyến đường tối ưu nhất.

---

5.4.2 Quảng bá thông tin tuyến đường BGP (Advertising BGP Route Information)

Trong một AS, các router được chia làm hai loại: _Gateway router_ (nằm ở rìa AS, kết nối trực tiếp với router của AS khác) và _Internal router_ (chỉ kết nối với các thiết bị bên trong AS đó).

Quá trình quảng bá tuyến đường sử dụng 2 phiên bản của BGP:

- **eBGP (external BGP):** Dùng để trao đổi thông tin khả năng tiếp cận giữa các Gateway router thuộc các AS khác nhau.
- **iBGP (internal BGP):** Dùng để lan truyền thông tin khả năng tiếp cận đó tới tất cả các router nội bộ bên trong một AS.

Các thông điệp BGP được trao đổi qua kết nối **TCP** đáng tin cậy. Có 4 loại thông điệp chính:

- **OPEN:** Mở kết nối TCP với peer (đối tác) BGP từ xa và xác thực.
- **UPDATE:** Quảng bá một đường đi mới (hoặc thu hồi một đường đi cũ).
- **KEEPALIVE:** Giữ cho kết nối luôn mở khi không có bản tin UPDATE nào được gửi; đồng thời dùng để trả lời (ACK) bản tin OPEN.
- **NOTIFICATION:** Báo cáo lỗi trong thông điệp trước đó; cũng được dùng để đóng kết nối TCP.

---

5.4.3 Xác định các tuyến đường tốt nhất (Determining the Best Routes)

Một tuyến đường BGP được quảng bá (BGP route) bao gồm một **Tiền tố (Prefix) + Các thuộc tính (Attributes)**. Hai thuộc tính quan trọng nhất là:

1. **AS-PATH:** Chứa danh sách các AS (Hệ thống tự trị) mà thông báo quảng bá đã đi qua. Mỗi khi một quảng bá đi qua một AS, số hiệu của AS đó (ASN) sẽ được thêm vào danh sách. Thuộc tính này còn được BGP sử dụng để **ngăn chặn vòng lặp** (loop): nếu một router thấy ASN của chính mạng mình nằm trong AS-PATH, nó sẽ từ chối đường đi đó.
2. **NEXT-HOP:** Là địa chỉ IP của giao diện router đầu tiên thuộc AS tiếp theo nằm trên con đường AS-PATH đó.

**Định tuyến củ khoai tây nóng (Hot Potato Routing):** Khi có nhiều Gateway có thể đi đến đích, nguyên tắc của Hot Potato Routing là chọn cổng Gateway có chi phí định tuyến nội vùng (intra-domain cost) nhỏ nhất để đẩy gói tin ra khỏi mạng của mình càng nhanh càng tốt, mà _không cần quan tâm đến chi phí của các chặng liên vùng (inter-domain) tiếp theo_.

**Thuật toán chọn đường của BGP:** Nếu một router biết được nhiều con đường đi đến cùng một đích, nó sẽ loại bỏ các đường bị vòng lặp, sau đó tuần tự xét theo các tiêu chí sau để chọn ra 1 đường duy nhất:

1. Đường có giá trị thuộc tính **Ưu tiên cục bộ (Local Preference)** cao nhất (đây là quyết định dựa trên chính sách - policy).
2. Đường có danh sách **AS-PATH ngắn nhất**.
3. Đường có router **NEXT-HOP gần nhất** (áp dụng nguyên tắc Hot Potato Routing).
4. Các tiêu chí bổ sung khác (ví dụ: ID của router BGP).

---

5.4.4 IP-Anycast

Bên cạnh chức năng định tuyến, BGP còn được sử dụng để triển khai dịch vụ **IP-Anycast**, đặc biệt phổ biến trong hệ thống DNS và mạng phân phối nội dung (CDN).

- **Nguyên lý:** Khác với Unicast (1 IP gắn với 1 máy), trong IP-Anycast, cùng một địa chỉ IP được gán cho nhiều máy chủ khác nhau đặt tại nhiều vị trí địa lý phân tán trên toàn cầu.
- **Hoạt động:** Các máy chủ này đồng loạt quảng bá cùng một dải IP đó qua BGP. Khi router nhận được các quảng bá này, nó coi như đây là các đường đi khác nhau đến _cùng một đích vật lý_. Thuật toán chọn đường của BGP sẽ tự nhiên định tuyến gói tin của người dùng đến máy chủ "gần nhất" về mặt khoảng cách mạng (AS-hop). Hệ thống 13 cụm DNS Root Server của Internet đang hoạt động dựa trên chính cơ chế IP-Anycast này.

---

5.4.5 Chính sách định tuyến (Routing Policy)

Trong BGP, **Chính sách định tuyến (Policy)** là yếu tố tối thượng, vượt lên trên mọi thuật toán tối ưu về khoảng cách hay tốc độ. BGP cho phép các mạng ISP áp đặt chính sách thương mại của mình vào việc định tuyến.

Ví dụ tiêu biểu về mối quan hệ **Nhà cung cấp - Khách hàng (Provider - Customer)**:

- Một ISP cung cấp dịch vụ (Provider) có chính sách: _Chỉ định tuyến lưu lượng xuất phát từ mạng khách hàng của mình, hoặc đi đến mạng khách hàng của mình._ ISP không muốn mang vác miễn phí "lưu lượng quá cảnh" (transit traffic) giữa các ISP đối thủ.
- Đối với mạng Khách hàng có kết nối đa hướng (Multi-homed access ISP - kết nối với nhiều nhà cung cấp cùng lúc): Khách hàng này sẽ áp dụng chính sách _không bao giờ quảng bá_ tuyến đường của nhà cung cấp A cho nhà cung cấp B. Nhờ "nói dối" rằng mình không có đường đi, mạng khách hàng ngăn chặn việc bị biến thành trạm trung chuyển miễn phí cho lưu lượng giao tiếp giữa A và B.

---

5.4.6 Ghép nối các phần lại với nhau: Có mặt trên Internet (Putting the Pieces Together: Obtaining Internet Presence)

Phần này không đi sâu vào chi tiết kỹ thuật mới, mà là một ví dụ tổng hợp về cách toàn bộ hệ sinh thái mạng tương tác. Để một công ty "hiện diện" trên Internet, họ cần một chuỗi các bước móc nối nhiều giao thức:

1. **Nhận không gian IP:** Công ty nhận một dải IP (prefix) từ nhà cung cấp ISP hoặc từ cơ quan quản lý (ICANN).
2. **Định danh:** Công ty đăng ký một tên miền (domain name) thông qua một nhà đăng ký (Registrar) và thiết lập thông tin này vào các máy chủ DNS.
3. **Có mặt qua BGP:** Quan trọng nhất, mạng của công ty (hoặc ISP của họ) phải sử dụng **BGP** để quảng bá tiền tố IP đó ra toàn cầu. Khi và chỉ khi thông điệp cập nhật BGP lan truyền khắp Internet, các mạng khác mới biết cách định tuyến gói tin tìm đến máy chủ của công ty này. BGP chính là bước cuối cùng đem lại sự sống cho một mạng nội bộ hòa vào thế giới.


Kiến trúc SDN (Software-Defined Networking) mang tính cách mạng bằng cách phân tách rõ ràng mặt phẳng dữ liệu (data plane) và mặt phẳng điều khiển (control plane). Kiến trúc SDN sở hữu 4 đặc điểm cốt lõi:

1. **Chuyển tiếp dựa trên luồng (Flow-based forwarding):** Quyết định chuyển tiếp gói tin được thực hiện dựa trên bất kỳ giá trị trường tiêu đề nào ở tầng giao vận, tầng mạng hoặc tầng liên kết (thay vì chỉ dựa vào IP đích như định tuyến truyền thống).
2. **Phân tách mặt phẳng dữ liệu và điều khiển:** Mặt phẳng dữ liệu bao gồm các switch phần cứng đơn giản, thực thi cực nhanh các quy tắc "khớp và hành động" (match-plus-action). Mặt phẳng điều khiển gồm các máy chủ và phần mềm tính toán các quy tắc đó.
3. **Các chức năng điều khiển mạng nằm bên ngoài switch:** Mặt phẳng điều khiển là phần mềm chạy trên các máy chủ từ xa, bao gồm một **Bộ điều khiển SDN (SDN Controller)** và các **Ứng dụng điều khiển mạng**.
4. **Mạng có thể lập trình (A programmable network):** Các ứng dụng điều khiển hoạt động như "bộ não", lập trình và kiểm soát mạng thông qua các API do Bộ điều khiển SDN cung cấp.

---

5.5.1 Bộ điều khiển SDN và Các ứng dụng điều khiển mạng SDN (The SDN Control Plane: SDN Controller and SDN Network-control Applications)

Bộ điều khiển SDN (đôi khi được gọi là Hệ điều hành mạng) là một hệ thống thường được thiết kế phân tán (chạy trên nhiều máy chủ để tăng hiệu năng và chịu lỗi) nhưng mang tính tập trung về mặt logic. Cấu trúc của Bộ điều khiển được chia thành 3 lớp từ dưới lên trên:

- **Lớp giao tiếp (Communication layer):** Nằm ở dưới cùng, giao tiếp với các thiết bị mạng (switch) thông qua **Giao diện hướng Nam (Southbound API)**. Giao thức phổ biến nhất ở đây là **OpenFlow**. Lớp này cho phép bộ điều khiển gửi lệnh xuống switch và nhận lại các báo cáo sự kiện (như thiết bị mới, liên kết bị đứt, gói tin không khớp).
- **Lớp quản lý trạng thái toàn mạng (Network-wide state-management layer):** Để đưa ra quyết định định tuyến hay cấu hình đúng đắn, bộ điều khiển phải duy trì một cơ sở dữ liệu phân tán chứa trạng thái cập nhật nhất của mọi máy chủ, liên kết, switch, cũng như bản sao các bảng luồng và bộ đếm (counters) của mạng.
- **Giao diện tới lớp ứng dụng điều khiển mạng:** Nằm ở trên cùng, tương tác với các ứng dụng mạng thông qua **Giao diện hướng Bắc (Northbound API)**, thường sử dụng REST API. Các ứng dụng có thể đọc/ghi trạng thái mạng và đăng ký theo dõi các sự kiện để tự động phản hồi lại sự cố.

**Các ứng dụng điều khiển mạng (Network-control applications)** hoàn toàn tách biệt và có thể do bên thứ ba cung cấp. Chúng lập trình mạng để thực hiện các chức năng như định tuyến, tường lửa, và cân bằng tải. Hai bộ điều khiển nguồn mở phổ biến hiện nay là **OpenDaylight (ODL)** và **ONOS**.

---

5.5.2 Giao thức OpenFlow (OpenFlow Protocol)

Giao thức OpenFlow hoạt động ở lớp giao tiếp (Giao diện hướng Nam) giữa Bộ điều khiển SDN và switch, sử dụng **TCP** trên cổng mặc định là **6653** để truyền thông điệp.

**Các thông điệp quan trọng từ Bộ điều khiển gửi đến Switch bao gồm**:

- **Configuration:** Truy vấn và thiết lập các thông số cấu hình của switch.
- **Modify-State:** Thêm, xóa hoặc sửa đổi các mục (entries) trong bảng luồng của switch, và cài đặt thuộc tính cổng.
- **Read-State:** Thu thập số liệu thống kê và giá trị từ các bộ đếm.
- **Send-Packet:** Yêu cầu switch gửi một gói tin nằm trong tải trọng (payload) của thông điệp ra một cổng cụ thể.

**Các thông điệp quan trọng từ Switch gửi báo cáo cho Bộ điều khiển**:

- **Flow-Removed:** Thông báo một mục trong bảng luồng đã bị xóa (do hết thời gian sống - timeout hoặc do lệnh cập nhật).
- **Port-status:** Báo cáo về sự thay đổi trạng thái của cổng (ví dụ: cáp bị rút, cổng bị sập).
- **Packet-in:** Khi một gói tin đi vào switch nhưng không khớp với bất kỳ quy tắc nào trong bảng luồng, nó sẽ được đóng gói vào thông điệp này và gửi lên Bộ điều khiển để xin chỉ thị xử lý.

---

5.5.3 Tương tác giữa Mặt phẳng dữ liệu và Điều khiển: Một ví dụ (Data and Control Plane Interaction: An Example)

Trong mạng định tuyến Link-State truyền thống, thuật toán Dijkstra chạy trên tất cả router. Trong SDN, thuật toán Dijkstra chỉ chạy trên ứng dụng của Bộ điều khiển. Hãy xem luồng sự kiện xảy ra khi liên kết giữa switch **s1** và **s2** bị đứt:

1. Switch s1 phát hiện mất kết nối, lập tức gửi thông điệp OpenFlow **Port-status** để báo cáo cho Bộ điều khiển.
2. Lớp quản lý trạng thái của Bộ điều khiển nhận thông báo và cập nhật ngay lập tức vào cơ sở dữ liệu trạng thái liên kết.
3. Ứng dụng định tuyến (đã đăng ký theo dõi trạng thái mạng trước đó qua Northbound API) được kích hoạt gọi lệnh xử lý.
4. Ứng dụng định tuyến truy xuất cơ sở dữ liệu đồ thị mạng và tính toán lại các tuyến đường mới (Least-cost path).
5. Ứng dụng tương tác với tiến trình quản lý bảng luồng để xác định nội dung bảng luồng mới cho các switch bị ảnh hưởng.
6. Trình quản lý sử dụng giao thức OpenFlow (thông điệp **Modify-State**) để cài đặt bảng luồng mới xuống các switch s1, s2 và s4 để luân chuyển dòng dữ liệu theo hướng mới.

Qua ví dụ này, ta thấy ưu điểm vượt trội của SDN: Việc cập nhật tính năng hay thay đổi thuật toán mạng giờ đây chỉ đơn thuần là viết lại phần mềm ứng dụng trên Bộ điều khiển, thay vì phải nâng cấp firmware trên từng router riêng lẻ.

---

5.5.4 SDN: Quá khứ và Tương lai (SDN: Past and Future)

- **Quá khứ:** Những luận điểm đầu tiên về việc tách biệt mặt phẳng dữ liệu và điều khiển đã được khởi xướng vào năm 2004. Đến năm 2007, dự án **Ethane** đã đi tiên phong tạo ra mạng gồm hàng trăm switch "khớp và hành động" đơn giản do một bộ điều khiển trung tâm quản lý. Ethane sau đó phát triển thành dự án **OpenFlow**, đánh dấu sự ra đời của khái niệm SDN.
- **Tương lai:**
    - Sự thành công của SDN đang thúc đẩy xu hướng **Ảo hóa chức năng mạng (NFV - Network Functions Virtualization)**, thay thế các thiết bị middleboxes chuyên dụng đắt tiền (tường lửa phần cứng, cân bằng tải) bằng các máy chủ thông dụng chạy phần mềm.
    - Công nghệ SDN đang mở rộng khỏi phạm vi một trung tâm dữ liệu để ứng dụng vào định tuyến liên vùng (inter-AS) và hiện đang là nền tảng cốt lõi không thể thiếu của mạng di động **5G**.
    - **Thách thức:** Hệ thống SDN tập trung đòi hỏi phải được giải quyết triệt để các bài toán về tính ổn định, độ tin cậy (ultra-reliable), bảo mật từ gốc (security baked-in), khả năng mở rộng ở cấp độ Internet, cũng như nghiên cứu kiểm soát tắc nghẽn bằng SDN thay cho TCP truyền thống.


**5.6 Giao thức Thông điệp Điều khiển Internet (ICMP: The Internet Control Message Protocol)**

Giao thức Thông điệp Điều khiển Internet (ICMP) được sử dụng bởi các máy chủ (hosts) và các bộ định tuyến (routers) để trao đổi thông tin với nhau ở tầng mạng (network-layer). Mục đích phổ biến nhất của ICMP là **báo cáo lỗi (error reporting)**. Ví dụ, khi bạn truy cập một trang web và gặp lỗi "Destination network unreachable" (Mạng đích không thể tiếp cận), thông báo này có nguồn gốc chính từ việc một router không tìm thấy đường đi đến máy đích nên đã tạo một thông điệp ICMP gửi ngược lại cho bạn để báo lỗi.

**1. Vị trí Kiến trúc và Cách đóng gói (Architecture & Encapsulation)** Mặc dù ICMP thường được coi là một phần của giao thức IP, nhưng về mặt kiến trúc, nó nằm ngay phía trên giao thức IP. Các thông điệp ICMP được đóng gói bên trong các gói tin IP (IP datagrams) tương tự như cách các đoạn tin TCP hay UDP được truyền dưới dạng dữ liệu tải (payload) của IP. Khi một máy tính nhận được gói tin IP chứa giao thức tầng trên là ICMP (được định danh bằng protocol number = 1), nó sẽ phân kênh (demultiplex) gói tin đó lên cho quy trình ICMP xử lý.

**2. Định dạng Thông điệp ICMP (Message Format)** Một thông điệp ICMP tiêu chuẩn bao gồm các trường chính:

- **Trường Loại (Type)** và **Trường Mã (Code)**: Dùng để xác định loại thông điệp và nguyên nhân cụ thể.
- **Dữ liệu kèm theo**: Bao gồm tiêu đề (header) và 8 byte đầu tiên của gói tin IP đã gây ra lỗi ban đầu. Điều này giúp máy gửi xác định được chính xác gói dữ liệu (datagram) nào là thủ phạm gây ra thông báo lỗi này.

**3. Các loại thông điệp ICMP điển hình (ICMP Message Types & Codes)** Dưới đây là một số loại thông điệp ICMP cốt lõi thường gặp trên Internet:

- **Type 0, Code 0:** Echo reply (Phản hồi trả lời ping)
- **Type 8, Code 0:** Echo request (Gói tin yêu cầu ping)
- **Type 3: Destination unreachable (Đích đến không thể tiếp cận)**, với các mã (Code) chi tiết:
    - Code 0: Mạng đích không thể tiếp cận (dest. network unreachable)
    - Code 1: Máy chủ đích không thể tiếp cận (dest. host unreachable)
    - Code 2: Giao thức đích không thể tiếp cận (dest. protocol unreachable)
    - Code 3: Cổng đích không thể tiếp cận (dest. port unreachable)
    - Code 6: Mạng đích không xác định (dest. network unknown)
    - Code 7: Máy chủ đích không xác định (dest. host unknown)
- **Type 4, Code 0:** Source quench (Dập tắt nguồn). Ban đầu được dùng để báo hiệu tắc nghẽn (congestion control) nhằm ép máy gửi giảm tốc độ phát. Tuy nhiên ngày nay hiếm khi được sử dụng do tầng giao vận (TCP) đã tự trang bị cơ chế kiểm soát tắc nghẽn riêng.
- **Type 11, Code 0:** TTL expired (Thời gian sống của gói tin đã hết).
- **Type 12, Code 0:** Bad IP header (Tiêu đề IP bị lỗi).

**4. Ứng dụng thực tế của ICMP: Ping và Traceroute** ICMP là nền tảng cốt lõi của hai công cụ chẩn đoán mạng vô cùng nổi tiếng:

- **Chương trình Ping:** Khi bạn gõ lệnh ping, máy của bạn sẽ gửi đi một thông điệp **ICMP Type 8 Code 0 (Echo request)** tới máy đích. Khi máy đích nhận được yêu cầu này, nó sẽ gửi ngược lại một thông điệp **ICMP Type 0 Code 0 (Echo reply)**. Cơ chế này được hỗ trợ trực tiếp bởi hệ điều hành.
- **Chương trình Traceroute:** Công cụ này lợi dụng cách xử lý trường TTL (Time-to-Live) của router và thông báo lỗi ICMP để vẽ ra bản đồ đường đi qua các router:
    1. Máy nguồn gửi một chuỗi các đoạn tin UDP với một số hiệu cổng (port) bất thường/không tồn tại tới đích.
    2. Gói thứ nhất được cài đặt giá trị `TTL = 1`, gói thứ hai có `TTL = 2`, và tiếp tục tăng dần.
    3. Khi gói tin thứ n đến router thứ n, trường TTL sẽ bị giảm về 0 (hết hạn). Theo quy tắc của IP, router sẽ loại bỏ gói tin và gửi trả lại máy nguồn một thông điệp **ICMP Type 11 Code 0 (TTL expired)**. Thông điệp này mang theo tên và địa chỉ IP của router đó, giúp Traceroute thu thập được danh sách các router trên đường đi và tính toán được thời gian vòng (RTT).
    4. **Điểm dừng:** Khi gói tin có TTL đủ lớn để đến được máy chủ đích, do Traceroute cố tình dùng một cổng UDP không tồn tại, máy chủ đích sẽ trả về thông điệp **ICMP Type 3 Code 3 (Port unreachable)**. Khi nhận được thông điệp này, máy nguồn biết rằng mình đã chạm tới đích và tiến trình quét Traceroute hoàn tất.

**5. Phiên bản ICMP cho IPv6 (ICMPv6)** Khi giao thức IPv6 ra đời, ICMP cũng được nâng cấp lên phiên bản mới (ICMPv6) theo tài liệu RFC 4443. Bên cạnh việc cấu trúc lại các Type và Code hiện có, ICMPv6 bổ sung thêm các chuẩn mới phù hợp với tính năng của IPv6. Tiêu biểu nhất là thông báo lỗi **"Packet Too Big"** (do IPv6 cấm các router trung gian thực hiện phân mảnh (fragmentation); nếu gói tin quá to, router sẽ drop nó và trả về thông báo lỗi "Packet Too Big" bằng ICMPv6 để máy nguồn tự thu nhỏ dữ liệu và gửi lại). Ngoài ra còn có các thông báo lỗi mới như "unrecognized IPv6 options".


Quản lý mạng (Network Management) bao gồm việc triển khai, tích hợp và điều phối các phần cứng, phần mềm, và yếu tố con người để giám sát, kiểm tra, lấy thông tin, cấu hình, phân tích, đánh giá và điều khiển các tài nguyên mạng nhằm đáp ứng các yêu cầu về hiệu năng và chất lượng dịch vụ (QoS),.

---

5.7.1 Khung quản lý mạng (The Network Management Framework)

Khung quản lý mạng bao gồm các thành phần chính sau,,:

1. **Máy chủ quản lý (Managing server):** Là một ứng dụng (thường có sự can thiệp của con người) chạy tại trung tâm điều hành mạng (NOC). Nó là trung tâm kiểm soát việc thu thập, xử lý, phân tích và điều phối thông tin cũng như các lệnh quản lý mạng.
2. **Thiết bị được quản lý (Managed device):** Là các thiết bị mạng (như host, router, switch, middlebox...) có chứa các thành phần phần cứng và phần mềm có thể cấu hình và quản lý được.
3. **Dữ liệu / Trạng thái (Data):** Mỗi thiết bị được quản lý sẽ chứa dữ liệu (trạng thái) của riêng nó, bao gồm:
    - _Dữ liệu cấu hình (Configuration data):_ Các thông tin do người quản trị cấu hình (ví dụ: địa chỉ IP).
    - _Dữ liệu vận hành (Operational data):_ Thông tin thiết bị thu thập được trong quá trình chạy (ví dụ: danh sách hàng xóm OSPF).
    - _Thống kê thiết bị (Device statistics):_ Số đếm và chỉ số trạng thái (ví dụ: số lượng gói tin bị loại bỏ).
4. **Tác nhân quản lý mạng (Network management agent):** Là một tiến trình phần mềm chạy trên thiết bị được quản lý, làm nhiệm vụ giao tiếp với máy chủ quản lý và thực hiện các lệnh điều khiển tại thiết bị đó.
5. **Giao thức quản lý mạng (Network management protocol):** Giao thức chạy giữa máy chủ quản lý và các thiết bị, cho phép máy chủ truy vấn trạng thái, gửi lệnh, và cho phép các tác nhân thông báo sự kiện bất thường. Bản thân giao thức này không quản lý mạng mà chỉ cung cấp "công cụ" để nhà quản trị sử dụng.

Có ba phương pháp tiếp cận chính để quản lý thiết bị mạng,,,,:

- **CLI (Command Line Interface):** Quản trị viên gửi lệnh trực tiếp qua SSH hoặc Telnet. Cách này dễ xảy ra lỗi và khó mở rộng cho mạng lớn.
- **SNMP/MIB:** Quản trị viên truy vấn/chỉnh sửa dữ liệu của thiết bị qua giao thức SNMP. Tuy nhiên, cách này chủ yếu dùng để giám sát và thao tác trên từng thiết bị đơn lẻ.
- **NETCONF/YANG:** Hướng tới quản lý tổng thể toàn mạng (holistic), tập trung mạnh vào quản lý cấu hình trên nhiều thiết bị cùng lúc với ngôn ngữ mô hình hóa YANG.

---

5.7.2 Giao thức Quản lý Mạng Đơn giản (SNMP) và Cơ sở Thông tin Quản lý (MIB)

Giao thức SNMP (phổ biến là SNMPv3) hoạt động ở tầng ứng dụng, dùng để truyền tải các thông điệp điều khiển và thông tin giữa máy chủ quản lý và tác nhân.

**Cách thức hoạt động:**

- **Chế độ Request/Response (Yêu cầu/Phản hồi):** Máy chủ quản lý gửi yêu cầu (để lấy hoặc sửa đổi giá trị MIB), tác nhân tại thiết bị nhận yêu cầu, thực thi và gửi phản hồi,.
- **Chế độ Trap (Bẫy sự kiện):** Tác nhân chủ động gửi một thông điệp (Trap message) đến máy chủ quản lý để thông báo về một sự kiện bất thường (ví dụ: một liên kết bị đứt),.

**Thông điệp SNMP (PDUs):** SNMP có 7 loại thông điệp chính (PDU),:

- _GetRequest, GetNextRequest, GetBulkRequest:_ Dùng để yêu cầu lấy dữ liệu từ một hoặc một khối lớn các đối tượng MIB.
- _SetRequest:_ Dùng để gán hoặc thay đổi giá trị của một đối tượng MIB.
- _Response:_ Phản hồi lại các yêu cầu Get hoặc Set.
- _SNMPv2-Trap:_ Thông báo sự kiện bất thường từ tác nhân đến máy chủ.

Các thông điệp SNMP thường được đóng gói trong **UDP datagram**. Vì UDP không tin cậy, phần tiêu đề của thông điệp SNMP chứa trường `Request ID` để máy chủ quản lý có thể phát hiện mất gói tin và tự quyết định việc truyền lại (retransmit).

**Cơ sở Thông tin Quản lý (MIB - Management Information Base):**

- Dữ liệu vận hành và cấu hình của thiết bị được biểu diễn dưới dạng các đối tượng và tập hợp lại thành MIB,. Ví dụ: số lượng UDP datagram được gửi đi, số lượng IP datagram bị hủy do lỗi header,,.
- Các đối tượng MIB được định nghĩa bằng một ngôn ngữ gọi là **SMI (Structure of Management Information)**,.

---

5.7.3 Giao thức Cấu hình Mạng (NETCONF) và YANG

Sự ra đời của NETCONF và YANG giải quyết các nhược điểm của SNMP/CLI, hỗ trợ mạnh mẽ việc cấu hình mạng tự động và xử lý giao dịch trên nhiều thiết bị cùng lúc (multi-device transactions),,.

**Giao thức NETCONF:**

- Hoạt động dựa trên mô hình **RPC (Remote Procedure Call - Gọi thủ tục từ xa)**,.
- Các thông điệp NETCONF được mã hóa bằng cấu trúc **XML** và được trao đổi qua các kết nối bảo mật, hướng nối (như TLS trên nền TCP),.
- Một phiên (session) NETCONF bắt đầu bằng bản tin `<hello>` để trao đổi năng lực (capabilities), sau đó dùng `<rpc>` để gửi lệnh (như lấy, cấu hình dữ liệu) và `<rpc-reply>` để nhận phản hồi. Thông báo tự động từ thiết bị được gửi qua `<notification>`,,.
- Các thao tác (Operations) nổi bật,,:
    - `<get-config>` và `<get>`: Trích xuất dữ liệu cấu hình hoặc dữ liệu trạng thái.
    - `<edit-config>`: Thay đổi cấu hình của thiết bị.
    - `<lock>` và `<unlock>`: Khóa cơ sở dữ liệu cấu hình để ngăn chặn các lệnh thay đổi từ nguồn khác trong khi đang thực hiện cập nhật.

**Ngôn ngữ YANG:**

- YANG là một ngôn ngữ mô hình hóa dữ liệu (data modeling language),,. Nếu SNMP dùng SMI để mô tả MIB, thì NETCONF dùng YANG để mô tả cấu trúc, cú pháp và ngữ nghĩa của dữ liệu quản lý mạng,.
- YANG cung cấp các kiểu dữ liệu tích hợp sẵn và cho phép thể hiện các **ràng buộc (constraints)** giữa các luồng dữ liệu,. Điều này giúp đảm bảo rằng các tập lệnh cấu hình NETCONF được gửi đi là hoàn toàn hợp lệ, nhất quán và không có lỗi,. Từ mã nguồn YANG, người ta có thể tự động sinh ra các tài liệu XML mô tả năng lực của thiết bị,

**5.8 Tổng kết chương (Summary)**

Chương 5 khép lại hành trình gồm hai chương đi sâu vào tìm hiểu phần lõi mạng (network core) – một cuộc hành trình được bắt đầu bằng việc nghiên cứu mặt phẳng dữ liệu (data plane) của tầng mạng ở Chương 4 và kết thúc bằng mặt phẳng điều khiển (control plane) ở Chương 5.

Dưới đây là những điểm tổng kết cốt lõi mà bạn cần ghi nhớ:

- **Bản chất của mặt phẳng điều khiển:** Chúng ta đã tìm hiểu được rằng mặt phẳng điều khiển đóng vai trò là logic toàn mạng (network-wide logic). Nó không chỉ điều khiển cách một gói tin (datagram) được chuyển tiếp qua các bộ định tuyến (routers) dọc theo đường đi từ máy chủ nguồn đến máy chủ đích, mà còn chịu trách nhiệm về cách cấu hình và quản lý các thành phần cũng như dịch vụ ở tầng mạng.
- **Các thuật toán và giao thức định tuyến:** Chương này đã trình bày cách các thuật toán định tuyến (như Link-State và Distance-Vector) được ứng dụng trong cả hai phương pháp tiếp cận: kiểm soát tại từng bộ định tuyến (per-router control) và kiểm soát tập trung bằng phần mềm (SDN control). Đây chính là nền tảng cơ bản cho hai giao thức định tuyến Internet được triển khai rộng rãi nhất hiện nay: giao thức định tuyến nội vùng **OSPF** (Mục 5.3) và giao thức định tuyến liên vùng **BGP** (Mục 5.4).
- **Kiến trúc Mạng điều khiển bằng phần mềm (SDN):** Ở Mục 5.5, chúng ta đã tiếp cận mặt phẳng điều khiển theo mô hình SDN. Trọng tâm của phần này là việc phân tích sâu vào các ứng dụng điều khiển mạng SDN, bộ điều khiển SDN (SDN controller), và giao thức **OpenFlow** đóng vai trò là cầu nối giao tiếp (cổng hướng Nam) giữa bộ điều khiển và các thiết bị mạng do SDN quản lý.
- **Quản lý mạng IP:** Cuối cùng, ở các Mục 5.6 và 5.7, chúng ta đã bao quát những thành phần cơ bản và thiết yếu nhất (nuts and bolts) để duy trì và quản lý một mạng IP thực tế. Đó là Giao thức Thông điệp Điều khiển Internet (**ICMP**) dùng để báo lỗi và chẩn đoán đường truyền, cùng với các công cụ/giao thức quản lý mạng chuyên nghiệp như **SNMP** và **NETCONF/YANG**.

Với việc hoàn thành Chương 5, bạn đã kết thúc toàn bộ việc nghiên cứu tầng mạng (Network Layer) và sẵn sàng bước xuống tầng tiếp theo của ngăn xếp giao thức: Tầng Liên kết dữ liệu (Link Layer) ở Chương 6.