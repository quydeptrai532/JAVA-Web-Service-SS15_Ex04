Phần 1 - Phân tích logic
1. Vai trò của UserDetailsService và PasswordEncoder

UserDetailsService (Người cung cấp thông tin): Đây là một interface cốt lõi của Spring Security, đóng vai trò như một "cây cầu" nối giữa hệ thống bảo mật và cơ sở dữ liệu của bạn. Nó chỉ có duy nhất một nhiệm vụ: nhận vào một username, đi tìm kiếm trong database (hoặc bất kỳ nguồn dữ liệu nào khác), và trả về một đối tượng UserDetails chứa các thông tin như username, mật khẩu đã mã hóa, trạng thái tài khoản (bị khóa hay không) và danh sách các quyền (Roles). Nó không làm nhiệm vụ kiểm tra mật khẩu.

PasswordEncoder (Người kiểm định và mã hóa): Interface này chịu trách nhiệm xử lý mật khẩu an toàn. Nó có hai phương thức chính:

encode(): Biến mật khẩu gốc thành một chuỗi băm (hash) không thể dịch ngược để lưu vào database.

matches(): So sánh mật khẩu người dùng vừa nhập (plain text) với chuỗi băm lưu trong database xem có khớp nhau hay không.

2. Tại sao lưu mật khẩu 'plain text' hoặc dùng NoOpPasswordEncoder lại cực kỳ nguy hiểm?

Dù cơ sở dữ liệu của bạn có được tường lửa bảo vệ nhiều lớp, rủi ro rò rỉ dữ liệu (Data Breach) vẫn luôn hiện hữu qua các lỗ hổng như SQL Injection, đánh cắp bản backup, hoặc thậm chí là rủi ro nội bộ từ nhân viên quản trị.
Nếu mật khẩu được lưu dạng plain text:

Thiệt hại tức thì: Hacker có ngay lập tức toàn bộ tài khoản và mật khẩu của người dùng.

Hiệu ứng domino: Người dùng thường có thói quen sử dụng một mật khẩu cho nhiều dịch vụ (email, ngân hàng, mạng xã hội). Việc lộ mật khẩu trên hệ thống thư viện của bạn có thể khiến người dùng mất tài khoản ở các nền tảng quan trọng khác.

3. Tại sao BCryptPasswordEncoder là tiêu chuẩn vàng?

BCryptPasswordEncoder không chỉ đơn giản là băm (hash) mật khẩu mà nó có hai đặc tính bảo mật vượt trội:

Có sử dụng Salt (Muối): BCrypt tự động tạo ra một chuỗi ngẫu nhiên (salt) trộn vào mật khẩu trước khi băm. Điều này có nghĩa là hai người dùng đặt cùng một mật khẩu là "123456", chuỗi băm lưu trong database của họ sẽ hoàn toàn khác nhau. Điều này vô hiệu hóa các cuộc tấn công bằng bảng tra cứu (Rainbow Tables).

Tính toán chậm có chủ ý (Work Factor): Thuật toán BCrypt được thiết kế để tốn tài nguyên CPU và thời gian xử lý. Trong khi hacker có thể thử hàng tỷ mật khẩu MD5 mỗi giây, BCrypt sẽ ép tốc độ này xuống chỉ còn vài chục hoặc vài trăm lượt thử mỗi giây, khiến các cuộc tấn công vét cạn (Brute-force) trở nên bất khả thi về mặt thời gian.

Phần 2 - Thực thi: Sơ đồ luồng kiến trúc giải pháp
Dưới đây là sơ đồ luồng (Graph TD) mô tả chi tiết cách Spring Security tương tác với CustomUserDetailsService và PasswordEncoder khi có một yêu cầu đăng nhập.
graph TD
A[Người dùng] -->|Gửi POST /login \n(username, raw_password)| B(Authentication Filter)
B -->|Tạo ra| C[UsernamePasswordAuthenticationToken]
C -->|Chuyển giao cho| D(AuthenticationManager)
D -->|Ủy quyền cho| E(DaoAuthenticationProvider)

    subgraph Tương tác với Database
        E -->|Gọi hàm loadUserByUsername| F(CustomUserDetailsService)
        F -->|Truy vấn DB| G[(Database: Bảng Users)]
        G -->|Trả về User Entity| F
        F -->|Chuyển đổi và trả về| H[Đối tượng UserDetails \n(Hashed_Password, Roles)]
    end
    
    H -->|Giao lại cho| E
    
    subgraph Quá trình kiểm tra mật khẩu
        E -->|Truyền raw_password & Hashed_Password| I(BCryptPasswordEncoder)
        I -->|Gọi hàm matches()| J{So sánh khớp?}
    end
    
    J -->|Không khớp| K[Ném ngoại lệ BadCredentialsException \n(Trả về 401 Unauthorized)]
    J -->|Khớp| L[Tạo đối tượng Authentication \n(Đăng nhập thành công)]
    L --> M[Lưu vào SecurityContext \n(Cấp quyền truy cập)]