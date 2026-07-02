1. Mega-Prompt
   Bạn là Senior Java QA Engineer và Software Test Engineer có nhiều kinh nghiệm về Java, JUnit 5, Mockito và kiểm thử phần mềm.

Hãy thực hiện toàn bộ yêu cầu sau trong một lần trả lời.

Bối cảnh:
Tôi có class UserAuthentication với phương thức:

login(String username, String password)

Tôi không cung cấp source code của phương thức này. Hãy tự giả định logic hợp lý dựa trên tên hàm và các kịch bản kiểm thử.

Giả định:
- Nếu username và password đúng thì login thành công.
- Nếu sai mật khẩu thì login thất bại.
- Nếu tài khoản bị khóa thì login thất bại.
- Nếu username chứa chuỗi SQL Injection thì login thất bại và được xem là dữ liệu độc hại.
- Nếu password rỗng thì login thất bại.

Yêu cầu:

1. Sinh bộ Mock Data theo định dạng JSON gồm đúng 5 user tương ứng với các trường hợp:
- Đăng nhập thành công.
- Sai mật khẩu.
- Tài khoản bị khóa.
- Username chứa SQL Injection.
- Password rỗng.

Mỗi user gồm các trường:
- username
- password
- accountLocked
- expectedResult
- description

2. Sau đó viết mã nguồn Java sử dụng:
- JUnit 5
- Jackson ObjectMapper để đọc file JSON
- Không sử dụng Database
- Đọc Mock Data từ file users.json
- Tự giả định class UserAuthentication để test
- Tạo Test Case kiểm tra tất cả 5 trường hợp.

3. Mã nguồn phải đầy đủ import.

4. Giải thích ngắn gọn cách hoạt động của Test Case.

Trình bày kết quả theo thứ tự:
- JSON
- Java
- Giải thích.
2. Mock Data (JSON)
   [
   {
   "username": "admin",
   "password": "Admin@123",
   "accountLocked": false,
   "expectedResult": true,
   "description": "Thông tin đăng nhập đúng"
   },
   {
   "username": "admin",
   "password": "WrongPassword",
   "accountLocked": false,
   "expectedResult": false,
   "description": "Sai mật khẩu"
   },
   {
   "username": "lockedUser",
   "password": "Locked@123",
   "accountLocked": true,
   "expectedResult": false,
   "description": "Tài khoản bị khóa"
   },
   {
   "username": "' OR '1'='1",
   "password": "hack123",
   "accountLocked": false,
   "expectedResult": false,
   "description": "SQL Injection"
   },
   {
   "username": "emptyPassword",
   "password": "",
   "accountLocked": false,
   "expectedResult": false,
   "description": "Mật khẩu rỗng"
   }
   ]
3. Mã nguồn JUnit 5 (Java)
   import com.fasterxml.jackson.core.type.TypeReference;
   import com.fasterxml.jackson.databind.ObjectMapper;
   import org.junit.jupiter.api.Assertions;
   import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

class UserAuthenticationTest {

    static class User {
        public String username;
        public String password;
        public boolean accountLocked;
        public boolean expectedResult;
        public String description;
    }

    static class UserAuthentication {

        public boolean login(String username, String password) {

            if (username == null || password == null) {
                return false;
            }

            if (username.contains("'") || username.toLowerCase().contains("or")) {
                return false;
            }

            if (password.isEmpty()) {
                return false;
            }

            if (username.equals("lockedUser")) {
                return false;
            }

            return username.equals("admin") && password.equals("Admin@123");
        }
    }

    @Test
    void testLoginFromJson() throws Exception {

        ObjectMapper mapper = new ObjectMapper();

        List<User> users = mapper.readValue(
                new File("users.json"),
                new TypeReference<List<User>>() {}
        );

        UserAuthentication authentication = new UserAuthentication();

        for (User user : users) {

            boolean actual = authentication.login(user.username, user.password);

            Assertions.assertEquals(
                    user.expectedResult,
                    actual,
                    user.description
            );
        }
    }
}