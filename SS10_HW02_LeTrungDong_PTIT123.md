# BÀI 2: TỐI ƯU HÓA PROMPT ĐẶC TẢ YÊU CẦU CHỨC NĂNG (DẠNG TỐI ƯU PROMPT)

## Cấu trúc Prompt Hệ thống và Đặc tả Chức năng Module Xác thực Shop AI

### I. PROMPT HỆ THỐNG TỐI ƯU (CẤU TRÚC 5 THÀNH PHẦN)

[Role]
Act as an Expert System Analyst and Cybersecurity Specialist with deep experience in OAuth2/JWT and Role-Based Access Control (RBAC).

[Goal]
Hãy viết tài liệu Yêu cầu chức năng (Functional Requirements - FR) chi tiết, khắt khe và bảo mật cao cho module "Đăng nhập & Xác thực" của dự án hệ thống thương mại điện tử Shop AI.

[Context]
Hệ thống Shop AI sử dụng cơ chế stateless authentication dựa trên mã thông báo JWT (gồm Access Token ngắn hạn và Refresh Token bảo mật). Việc phân quyền truy cập hệ thống được quản lý chặt chẽ thông qua mô hình phân quyền dựa trên vai trò (RBAC - Role-Based Access Control).

[Constraints & Edge Cases]
Tài liệu FR phải bao gồm các quy tắc nghiệp vụ và đặc tả xử lý hệ thống nghiêm ngặt cho 3 kịch bản ngoại lệ (Edge Cases) sau:
1. Trường hợp người dùng nhập sai mật khẩu quá 5 lần liên tiếp: Đặc tả cơ chế khóa tài khoản tạm thời (Lockout Policy), thời gian khóa, log ghi nhận và thông báo an toàn ra giao diện để tránh tấn công dò mã (Brute-force mitigation).
2. Trường hợp JWT Access Token hết hạn (Expired Token) khi phiên làm việc của người dùng đang diễn ra: Đặc tả luồng tự động làm mới mã thông báo (Silent Token Refresh) bằng Refresh Token mà không làm gián đoạn trải nghiệm người dùng, cùng kịch bản Refresh Token cũng hết hạn.
3. Trường hợp tài khoản đang ở trạng thái khóa (Inactive/Suspended) nhưng người dùng cố tình thực hiện đăng nhập: Đặc tả mã phản hồi HTTP, thông báo hiển thị cho người dùng, và cơ chế chặn xử lý từ tầng Security Filter trước khi đi vào các tầng nghiệp vụ sâu hơn.

[Format]
Cấu trúc đầu ra của tài liệu FR phải tuân theo định dạng Markdown chuẩn doanh nghiệp bao gồm các phần:
1. Tổng quan tính năng (Feature Overview)
2. Luồng xử lý chính (Main Flow)
3. Quy tắc nghiệp vụ & Đặc tả Edge Cases (Business Rules & Exception Flows)
4. Yêu cầu dữ liệu & Mã phản hồi (Data & API Response Specs - HTTP Status, Error Codes)

---

### II. KẾT QUẢ ĐẦU RA: FUNCTIONAL REQUIREMENTS SPECIFICATION (FRS)
**MODULE: AUTHENTICATION & AUTHORIZATION (SHOP AI)**

#### 1. Tổng quan tính năng (Feature Overview)
Tính năng Đăng nhập cung cấp cơ chế xác thực danh tính người dùng thông qua Email/Mật khẩu. Hệ thống áp dụng cơ chế Stateless Authentication sử dụng JSON Web Token (JWT) kết hợp Phân quyền dựa trên vai trò (RBAC) để cấp quyền truy cập tài nguyên dựa theo các vai trò hệ thống: `ROLE_CUSTOMER`, `ROLE_MERCHANT`, `ROLE_ADMIN`.

#### 2. Luồng xử lý chính (Main Flow)
* **Mã chức năng:** UC-AUTH-01
* **Tác nhân:** Người dùng chưa xác thực (Unauthenticated User)
* **Điều kiện tiên quyết (Pre-conditions):** Tài khoản người dùng đã được kích hoạt trên hệ thống và không bị khóa.
* **Các bước thực hiện:**
  1. Người dùng gửi yêu cầu đăng nhập bằng cách cung cấp `email` và `password` qua API Endpoint `/api/v1/auth/login`.
  2. Hệ thống kiểm tra định dạng dữ liệu đầu vào (Validation).
  3. Tầng Security truy vấn thông tin người dùng từ Cơ sở dữ liệu và thực hiện đối sánh mã băm mật khẩu (BCrypt).
  4. Hệ thống xác định danh sách Quyền (`Authorities`) và Vai trò (`Roles`) gắn liền với tài khoản.
  5. Hệ thống khởi tạo cặp mã thông báo bao gồm:
     * **Access Token:** Có hiệu lực trong 15 phút, chứa thông tin `sub` (Subject), `roles`, `iat` (Issued At), `exp` (Expiration).
     * **Refresh Token:** Có hiệu lực trong 7 ngày, được mã hóa và lưu trong HTTP-Only Cookie để chống tấn công XSS.
  6. Hệ thống phản hồi mã `200 OK`, trả về Access Token trong JSON Body và thiết lập Refresh Token trong Cookie. Người dùng chuyển sang trạng thái đã đăng nhập (Authenticated).

#### 3. Quy tắc nghiệp vụ & Đặc tả Edge Cases (Business Rules & Exception Flows)

##### EX-01: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp (Brute-force Protection)
* **Quy tắc nghiệp vụ:** Hệ thống duy trì một biến đếm số lần đăng nhập sai (`failed_attempt_count`) lưu trong Redis cache với thời gian sống (TTL) là 30 phút.
* **Luồng xử lý:**
  * Từ lần thứ 1 đến lần thứ 4: Hệ thống ghi nhận, tăng biến đếm, trả về mã `401 Unauthorized`, mã lỗi `ERR_INVALID_CREDENTIALS` kèm thông báo chung: *"Email hoặc mật khẩu không chính xác. Bạn còn [5 - X] lần thử."*
  * Đến lần thứ 5 liên tiếp: Hệ thống tự động cập nhật trạng thái tạm khóa của tài khoản trong Redis (`is_locked: true`), đặt thời gian hết hạn khóa là 15 phút. Đồng thời ghi nhận log hệ thống cấp độ WARNING: `Brute-force alert on account [Email]`.
  * Trong thời gian khóa: Mọi yêu cầu đăng nhập tiếp theo từ tài khoản này sẽ bị chặn ngay lập tức mà không cần đối sánh mật khẩu. Hệ thống trả về mã `423 Locked`, mã lỗi `ERR_ACCOUNT_TEMPORARILY_LOCKED` kèm thông báo: *"Tài khoản đã bị tạm khóa do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau 15 phút."*

##### EX-02: JWT Access Token hết hạn trong lúc phiên làm việc đang diễn ra (Silent Token Refresh)
* **Quy tắc nghiệp vụ:** Khi Access Token hết hạn, client không bắt người dùng đăng nhập lại ngay mà phải thực hiện cơ chế làm mới ngầm (Silent Refresh).
* **Luồng xử lý:**
  * Khi client gửi request kèm Access Token hết hạn đến một API được bảo vệ, `JWT Security Filter` chặn lại, xác thực chữ ký cấu trúc hợp lệ nhưng kiểm tra thấy trường `exp` nhỏ hơn thời gian hiện tại. Hệ thống trả về mã `401 Unauthorized`, mã lỗi `ERR_TOKEN_EXPIRED`.
  * **Hành động phía Client:** Khi nhận mã lỗi `ERR_TOKEN_EXPIRED`, ứng dụng client (Web/App) lập tức giữ lại request ban đầu và tự động gọi API Endpoint `/api/v1/auth/refresh` bằng phương thức POST, đính kèm `Refresh Token` trích xuất từ HTTP-Only Cookie.
  * **Xử lý tại Backend:**
    * **Kịch bản A (Refresh Token hợp lệ):** Hệ thống giải mã Refresh Token, kiểm tra tính toàn vẹn và đối chiếu trạng thái trong DB/Redis. Nếu hợp lệ, hệ thống sinh một Access Token mới (hiệu lực 15 phút) và trả về `200 OK`. Client nhận Access Token mới và tiếp tục thực hiện lại request bị gián đoạn ban đầu. Người dùng không nhận ra gián đoạn.
    * **Kịch bản B (Refresh Token hết hạn/Hợp lệ nhưng bị thu hồi):** Hệ thống trả về mã `401 Unauthorized`, mã lỗi `ERR_REFRESH_TOKEN_INVALID`. Client xóa toàn bộ trạng thái phiên, xóa Cookie và điều hướng người dùng về trang `/login` yêu cầu đăng nhập thủ công từ đầu.

##### EX-03: Tài khoản người dùng ở trạng thái khóa (Inactive/Suspended) thực hiện đăng nhập
* **Quy tắc nghiệp vụ:** Mọi tài khoản có cờ trạng thái `status = 'INACTIVE'` hoặc `status = 'SUSPENDED'` trong Cơ sở dữ liệu sẽ bị từ chối quyền truy cập ngay tại cổng bảo mật bảo vệ vòng ngoài.
* **Luồng xử lý:**
  * Ngay khi người dùng nhấn Đăng nhập, sau khi kiểm tra Email tồn tại, `JWT Security Filter` sẽ kiểm tra trường trạng thái `status` của đối tượng User trước khi tiến hành xác thực mật khẩu.
  * Nếu `status` không ở trạng thái hoạt động (`ACTIVE`), hệ thống lập tức chấm dứt tiến trình xử lý, không thực hiện hàm băm so sánh mật khẩu nhằm tiết kiệm tài nguyên CPU và tránh rò rỉ thông tin trạng thái qua Timing Attack.
  * Hệ thống phản hồi mã HTTP `403 Forbidden`, mã lỗi nội bộ `ERR_ACCOUNT_DISABLED` kèm thông báo hiển thị trên UI: *"Tài khoản của bạn đã bị khóa hoặc chưa kích hoạt. Vui lòng liên hệ quản trị viên để biết thêm chi tiết."*

#### 4. Yêu cầu dữ liệu & Mã phản hồi (Data & API Response Specs)

| HTTP Status | Internal Error Code | Cấu trúc dữ liệu JSON phản hồi | Ý nghĩa & Ngữ cảnh áp dụng |
| :--- | :--- | :--- | :--- |
| `200 OK` | *None* | `{"access_token": "eyJhbG...", "token_type": "Bearer"}` | Xác thực thành công, cấp quyền truy cập. |
| `401 Unauthorized` | `ERR_INVALID_CREDENTIALS` | `{"error": "ERR_INVALID_CREDENTIALS", "message": "..."}` | Nhập sai Email hoặc Mật khẩu (Dưới 5 lần). |
| `401 Unauthorized` | `ERR_TOKEN_EXPIRED` | `{"error": "ERR_TOKEN_EXPIRED", "message": "Access token expired"}` | Mã Access Token hết hạn, kích hoạt Silent Refresh. |
| `403 Forbidden` | `ERR_ACCOUNT_DISABLED` | `{"error": "ERR_ACCOUNT_DISABLED", "message": "..."}` | Đăng nhập vào tài khoản có trạng thái Inactive/Suspended. |
| `423 Locked` | `ERR_ACCOUNT_TEMPORARILY_LOCKED`| `{"error": "ERR_ACCOUNT_TEMPORARILY_LOCKED", "message": "..."}`| Nhập sai quá 5 lần, tài khoản bị lock 15 phút. |