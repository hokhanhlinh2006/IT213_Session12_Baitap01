# Bài 1: Phân Tích & Lựa Chọn Phương Thức Truyền Tải (Transport) Cho MCP Server

## 1. Bảng Ma Trận So Sánh Stdio Transport và SSE Transport

| Tiêu chí kỹ thuật | Stdio (Standard Input/Output) | SSE (Server-Sent Events) |
| --- | --- | --- |
| **Kênh truyền thông vật lý** | Giao tiếp qua luồng dữ liệu chuẩn (stdin/stdout) của hệ điều hành, tức là tiến trình (process) chạy cục bộ trên cùng một máy. | Giao tiếp qua giao thức HTTP/HTTPS (TCP/IP), client kết nối tới server thông qua mạng (Internet hoặc mạng nội bộ/LAN). |
| **Phạm vi triển khai mạng** | **Cục bộ (Local):** Client (IDE/Ứng dụng) và MCP Server phải cùng nằm trên một máy vật lý hoặc container/môi trường tính toán. | **Từ xa (Remote) / Phân tán:** Client và MCP Server nằm trên các máy chủ khác nhau, hỗ trợ kiến trúc phân tán (Microservices, Cloud, v.v.). |
| **Độ trễ (Latency)** | **Rất thấp:** Gần như bằng 0 vì giao tiếp nội bộ trong bộ nhớ/kernel hệ điều hành, không có chi phí mạng, định tuyến hoặc mã hóa tầng vận chuyển. | **Cao hơn:** Phụ thuộc vào chất lượng mạng, khoảng cách địa lý, DNS, TLS handshake và chi phí đóng gói/mở gói tin qua HTTP/TCP. |
| **Mức độ phức tạp bảo mật (Security / Auth overhead)** | **Rất thấp:** Không yêu cầu cấu hình xác thực mạng vòng vèo, bảo mật tự động dựa trên quyền (permissions/ACLs) của hệ điều hành đối với tiến trình hiện tại. | **Cao:** Yêu cầu các cơ chế xác thực/ủy quyền từ xa (API Keys, OAuth2, JWT), mã hóa đường truyền (HTTPS/TLS) và quản lý firewall/CORS. |

---

## 2. Lựa Chọn Phương Thức Truyền Tải Cho Từng Kịch Bản

### Kịch Bản A: Local IDE Tooling
- **Bối cảnh:** Tích hợp MCP Server nội bộ vào IDE (Cursor/Antigravity) để đọc database PostgreSQL cục bộ hỗ trợ sinh câu truy vấn SQL trên máy cá nhân của lập trình viên.
- **Phương thức tối ưu:** **Stdio Transport**
- **Lập luận kỹ thuật:** 
  - Giao tiếp giữa IDE và MCP Server diễn ra ngay trên cùng một máy nội bộ của lập trình viên. IDE trực tiếp khởi chạy (spawn) tiến trình MCP Server dưới dạng subprocess.
  - Việc sử dụng luồng Stdio giúp đảm bảo độ trễ siêu nhỏ, phản hồi prompt và auto-complete code là tức thì.
  - Không cần yêu cầu lập trình viên phải mở hay quản lý bất kỳ cổng mạng (port) nào trên máy tính, và tiến trình MCP được phân quyền cùng cấp với quyền user của OS, đảm bảo tính bảo mật và tinh gọn nhất.

### Kịch Bản B: Cloud Multi-Tenant Microservices
- **Bối cảnh:** Tổng đài CSKH (ứng dụng Client chạy trên Kubernetes của RikkeiExpress) kết nối đến MCP Server của đối tác bên thứ ba nằm trên Cloud độc lập khác để lấy trạng thái GPS Tracker.
- **Phương thức tối ưu:** **SSE Transport**
- **Lập luận kỹ thuật:** 
  - Hai hệ thống nằm ở các môi trường trung tâm dữ liệu độc lập (Cross-cloud), không chia sẻ tài nguyên hệ điều hành. Do vậy, chỉ có thể giao tiếp từ xa qua mạng chuẩn HTTP(S).
  - SSE là giao thức một chiều (Server Push) hoạt động trên HTTP chuẩn, dễ dàng vượt qua các lớp bảo mật như NAT, Proxy, Firewall và đặc biệt thích hợp cho Server bên vận tải có thể stream trạng thái GPS về hệ thống CSKH liên tục.
  - Hỗ trợ cung cấp các tầng bảo mật vững chắc (như TLS mã hóa chuyên sâu, hay cơ chế Bearer Token qua Header HTTP) giữa 2 pháp nhân (hệ thống) khác nhau.

### Kịch Bản C: Local Automated Testing Suite
- **Bối cảnh:** Ứng dụng Spring Boot chạy trên máy tester (QA) tích hợp công cụ đọc/ghi file log tự động ở thư mục cục bộ `C:/test-reports/` thông qua ChatClient.
- **Phương thức tối ưu:** **Stdio Transport**
- **Lập luận kỹ thuật:**
  - Tất cả nằm trọn trong máy móc của bộ phận kiểm thử nội bộ (Local App + Local Files). Spring Boot và MCP tool đều chạy trên cùng một máy (Windows local QA tester).
  - Sử dụng Stdio giúp cho AI agent gọi thẳng các tool được ủy quyền cục bộ để đọc ghi file thông qua sub-process rất trơn tru mà không cần tốn công setup server mạng.
  - Bảo mật rất tốt nhờ việc process Stdio này đã kế thừa trực tiếp quyền đọc/ghi ổ `C:/test-reports/` trên nền tảng của QA.

---

## 3. Rủi Ro & Nhược Điểm Nếu Lựa Chọn Sai Phương Thức Truyền Tải

### Kịch Bản A (Local IDE Mode) - Nếu chọn SSE:
- **Tạo ra lỗ hổng bảo mật cục bộ:** Việc mở HTTP Port (như localhost:8080) cho Tool Database dễ gặp tình trạng Server-Side Request Forgery (SSRF) hoặc ứng dụng phần mềm độc hại (malware) khác trên máy có thể gọi bất hợp pháp vào API để trích xuất database schema.
- **Over-engineering:** Làm phức tạp hóa một tác vụ cục bộ. IDE phải đợi Server HTTP khởi động và binding tới port mạng, đồng hành theo đó là chi phí TCP Stack (thay đổi packet) không đáng có dễ làm lag trải nghiệm.
- **Lãng phí tài nguyên quản lý vòng đời (Lifecycle):** IDE không thể kiểm soát, đóng vòng đời (kill) của web server một cách khăng khít tự động như đối với child Stdio process khi dev tắt dự án.

### Kịch Bản B (Cloud Microservices Mode) - Nếu chọn Stdio:
- **Bất khả thi về kết nối hạ tầng vật lý:** Standard I/O chỉ hỗ trợ kết nối tiến trình trên cùng chung môi trường kernel/chạy chung một Host OS. Kubernetes của công ty và Cloud của hãng vận tải độc lập hoàn toàn không thể giao tiếp process I/O với nhau.
- **Không hỗ trợ kiến trúc Multi-Tenant:** Stdio mang bản chất là tương tác 1:1 single connection (một client cho một instance process). Cloud Microservices yêu cầu một mô hình client-server truyền thống hỗ trợ ngàn kết nối (Concurrency/Scalability) mà chỉ kiến trúc web HTTP như SSE mới đem lại.

### Kịch Bản C (Local QA Testing) - Nếu chọn SSE:
- **Xung đột Port trên HĐH:** Máy trạm QA thường chạy rất nhiều service giả lập hòng phục vụ Testing. Khởi chạy thêm SSE tools dễ đứt gãy nếu port binding (ví dụ 3000, 8080) bị tranh chấp.
- **Rủi ro lộ file hệ thống:** Nếu lập trình viên QA cấu hình bind nhầm HTTP interface thành `0.0.0.0` thay vì `127.0.0.1`, toàn bộ thư mục `C:/test-reports/` sẽ public phơi bày cho bất kì đối tượng nào nằm trong mạng WAN/LAN công ty có thể lấy được.
- **Chi phí cấu hình Firewalls HĐH (Windows Defender):** Người sử dụng liên tục bị làm phiền để cấp quyền cho tool chạy port mạng nội bộ. Điều này gây tốn thời gian và lãng phí nỗ lực triển khai testing tự động.
