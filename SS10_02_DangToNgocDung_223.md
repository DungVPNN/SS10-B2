# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## Phần 1: Prompt tối ưu (5 thành phần)

```
**[Vai trò]**
Bạn là một Business Analyst cấp cao với hơn 10 năm kinh nghiệm viết tài liệu SRS cho các hệ thống e-commerce có tích hợp bảo mật nâng cao.

**[Mục tiêu]**
Viết tài liệu Functional Requirements (FR) hoàn chỉnh cho module Authentication (Đăng nhập) của dự án "Shop AI" — một nền tảng thương mại điện tử.

**[Ngữ cảnh]**
- Hệ thống sử dụng chuẩn xác thực JWT (JSON Web Token) để quản lý phiên đăng nhập.
- Phân quyền người dùng theo mô hình RBAC (Role-Based Access Control) với các vai trò: ADMIN, SELLER, CUSTOMER.
- Luồng đăng nhập: Người dùng nhập email + mật khẩu → Hệ thống xác thực → Cấp Access Token (thời hạn 30 phút) và Refresh Token (thời hạn 7 ngày).
- Hệ thống có cơ chế quản lý trạng thái tài khoản: Active, Inactive, Banned.

**[Ràng buộc]**
Tài liệu FR bắt buộc phải đặc tả chi tiết cách hệ thống xử lý 3 trường hợp ngoại lệ (Edge Cases) sau:
1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp → mô tả cơ chế khóa tạm thời, thời gian chờ, và cách mở khóa.
2. Access Token JWT hết hạn (expired) trong khi phiên làm việc đang diễn ra → mô tả cơ chế Refresh Token, hành vi hệ thống khi cả hai token đều hết hạn.
3. Tài khoản ở trạng thái Inactive (đã bị khóa bởi admin) nhưng người dùng cố tình đăng nhập → mô tả thông báo lỗi, hành vi hệ thống, và hướng dẫn người dùng.

**[Định dạng]**
Trình bày theo cấu trúc tài liệu SRS chuẩn IEEE 830 gồm:
- FR ID (mã định danh yêu cầu, ví dụ: FR-AUTH-001)
- Tên yêu cầu
- Mô tả chi tiết
- Actors (các tác nhân liên quan)
- Pre-conditions (điều kiện tiên quyết)
- Main Flow (luồng chính)
- Alternative Flows (luồng thay thế)
- Exception Flows (luồng ngoại lệ — bắt buộc bao gồm 3 Edge Cases ở trên)
- Post-conditions (kết quả sau khi thực hiện)
- Business Rules (quy tắc nghiệp vụ)
Sử dụng bảng và danh sách đánh số để trình bày rõ ràng.
```

---

## Phần 2: Tài liệu Functional Requirements do AI sinh ra

```
# FUNCTIONAL REQUIREMENTS — MODULE AUTHENTICATION
## Dự án: Shop AI (E-commerce Platform)

---

### FR-AUTH-001: Đăng nhập hệ thống

| Mục              | Nội dung                                                        |
|-------------------|-----------------------------------------------------------------|
| **FR ID**         | FR-AUTH-001                                                     |
| **Tên yêu cầu**  | Đăng nhập hệ thống bằng email và mật khẩu                      |
| **Mô tả**        | Cho phép người dùng đã có tài khoản đăng nhập vào hệ thống Shop AI bằng email và mật khẩu. Hệ thống xác thực thông tin, cấp JWT token và phân quyền theo vai trò RBAC. |
| **Actors**        | Customer, Seller, Admin                                         |

#### Pre-conditions:
1. Người dùng đã có tài khoản trong hệ thống với trạng thái Active.
2. Người dùng truy cập trang đăng nhập của Shop AI.
3. Hệ thống Authentication Service đang hoạt động bình thường.

#### Main Flow:
| Bước | Actor         | Hành động                                                                 |
|------|---------------|---------------------------------------------------------------------------|
| 1    | Người dùng    | Truy cập trang đăng nhập, nhập email và mật khẩu.                        |
| 2    | Hệ thống      | Validate định dạng email và độ dài mật khẩu (tối thiểu 8 ký tự).        |
| 3    | Hệ thống      | Truy vấn database kiểm tra email có tồn tại hay không.                   |
| 4    | Hệ thống      | Kiểm tra trạng thái tài khoản (Active / Inactive / Banned).              |
| 5    | Hệ thống      | So khớp mật khẩu đã hash (BCrypt) với mật khẩu trong database.           |
| 6    | Hệ thống      | Xác thực thành công → Reset bộ đếm đăng nhập sai về 0.                  |
| 7    | Hệ thống      | Sinh Access Token (JWT, thời hạn 30 phút) và Refresh Token (thời hạn 7 ngày). |
| 8    | Hệ thống      | Trả về response gồm: Access Token, Refresh Token, thông tin user (id, email, role). |
| 9    | Người dùng    | Được chuyển hướng đến trang chủ tương ứng với vai trò (Admin Dashboard / Seller Dashboard / Customer Homepage). |

#### Alternative Flows:

**AF-01: Email không tồn tại trong hệ thống**
| Bước | Hành động                                                                           |
|------|--------------------------------------------------------------------------------------|
| 3a   | Hệ thống không tìm thấy email trong database.                                       |
| 3b   | Trả về thông báo lỗi: "Email hoặc mật khẩu không chính xác." (không tiết lộ email có tồn tại hay không vì lý do bảo mật). |
| 3c   | Người dùng quay lại bước 1.                                                          |

**AF-02: Sai định dạng email hoặc mật khẩu trống**
| Bước | Hành động                                                                           |
|------|--------------------------------------------------------------------------------------|
| 2a   | Hệ thống phát hiện email sai định dạng hoặc mật khẩu không đủ 8 ký tự.             |
| 2b   | Hiển thị validation error ngay trên form mà không gửi request lên server.            |

#### Exception Flows:

**EX-01: Nhập sai mật khẩu quá 5 lần liên tiếp**
| Bước | Hành động                                                                           |
|------|--------------------------------------------------------------------------------------|
| 5a   | Mật khẩu không khớp → Hệ thống tăng bộ đếm `failed_login_attempts` lên 1.          |
| 5b   | Nếu `failed_login_attempts < 5`: Trả về lỗi "Email hoặc mật khẩu không chính xác. Bạn còn X lần thử." |
| 5c   | Nếu `failed_login_attempts >= 5`: Hệ thống khóa tạm thời tài khoản trong **15 phút**. |
| 5d   | Trả về thông báo: "Tài khoản đã bị khóa tạm thời do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau 15 phút hoặc sử dụng chức năng Quên mật khẩu." |
| 5e   | Ghi log sự kiện bảo mật: `SECURITY_WARNING - Account locked due to brute-force attempt - email: [email] - IP: [ip_address] - timestamp: [time]`. |
| 5f   | Sau 15 phút, bộ đếm `failed_login_attempts` tự động reset về 0, tài khoản được mở khóa. |
| 5g   | Nếu bị khóa tạm thời 3 lần trong 24 giờ → Hệ thống gửi email cảnh báo bảo mật đến người dùng. |

**EX-02: Access Token JWT hết hạn trong phiên làm việc**
| Bước | Hành động                                                                           |
|------|--------------------------------------------------------------------------------------|
| T1   | Người dùng gửi request với Access Token đã hết hạn (expired).                       |
| T2   | JWT Security Filter phát hiện token expired → Trả về HTTP 401 với mã lỗi `TOKEN_EXPIRED`. |
| T3   | Client tự động gửi request đến endpoint `/api/v1/auth/refresh` kèm Refresh Token.   |
| T4a  | Nếu Refresh Token còn hạn → Hệ thống sinh Access Token mới, trả về cho client. Phiên làm việc tiếp tục mà người dùng không bị gián đoạn. |
| T4b  | Nếu Refresh Token cũng đã hết hạn → Trả về HTTP 401 với mã lỗi `REFRESH_TOKEN_EXPIRED`. |
| T5   | Client nhận mã `REFRESH_TOKEN_EXPIRED` → Xóa toàn bộ token ở local storage → Chuyển hướng người dùng về trang đăng nhập. |
| T6   | Hiển thị thông báo: "Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại."          |

**EX-03: Tài khoản Inactive cố tình đăng nhập**
| Bước | Hành động                                                                           |
|------|--------------------------------------------------------------------------------------|
| 4a   | Hệ thống kiểm tra trạng thái tài khoản = `INACTIVE`.                               |
| 4b   | Từ chối đăng nhập ngay lập tức, không tiến hành bước xác thực mật khẩu.             |
| 4c   | Trả về thông báo: "Tài khoản của bạn đã bị vô hiệu hóa. Vui lòng liên hệ bộ phận hỗ trợ qua email support@shopai.vn hoặc hotline 1900-xxxx để được hỗ trợ kích hoạt lại." |
| 4d   | Ghi log: `AUTH_REJECTED - Inactive account login attempt - email: [email] - IP: [ip_address] - timestamp: [time]`. |
| 4e   | Không tăng bộ đếm `failed_login_attempts` (vì lỗi không liên quan đến sai mật khẩu). |

#### Post-conditions:
1. Đăng nhập thành công: Người dùng có Access Token và Refresh Token hợp lệ, được phân quyền đúng vai trò RBAC.
2. Đăng nhập thất bại: Không có token nào được cấp, bộ đếm lỗi được cập nhật (nếu sai mật khẩu), log bảo mật được ghi nhận.

#### Business Rules:
| Mã     | Quy tắc                                                                              |
|--------|---------------------------------------------------------------------------------------|
| BR-01  | Số lần nhập sai mật khẩu tối đa: 5 lần liên tiếp.                                   |
| BR-02  | Thời gian khóa tạm thời sau 5 lần sai: 15 phút.                                     |
| BR-03  | Access Token có thời hạn 30 phút kể từ lúc cấp.                                     |
| BR-04  | Refresh Token có thời hạn 7 ngày kể từ lúc cấp.                                     |
| BR-05  | Thông báo lỗi đăng nhập không được tiết lộ email có tồn tại trong hệ thống hay không.|
| BR-06  | Tài khoản Inactive không được phép thực hiện bất kỳ thao tác xác thực nào.           |
| BR-07  | Mọi sự kiện đăng nhập thất bại đều phải được ghi log với IP address và timestamp.    |
| BR-08  | Mật khẩu được lưu trữ dưới dạng hash BCrypt, không lưu plaintext.                   |
```
