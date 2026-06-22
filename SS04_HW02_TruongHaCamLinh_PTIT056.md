BÀI 2: Prompt giải nghĩa Stack Trace và gỡ lỗi
Prompt tối ưu
Bạn là một Java Debugger có kinh nghiệm phân tích lỗi runtime.

Tôi đang gặp lỗi NullPointerException trong lớp UserManager. Dưới đây là mã nguồn và Stack Trace thực tế.

Mã nguồn:

import java.util.List;

public class UserManager {

    private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }
}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Yêu cầu:
- Phân tích Root Cause của lỗi.
- Chỉ ra dòng gây lỗi.
- Sửa code bằng cách khởi tạo users bằng ArrayList.
- Không làm mất tính bao đóng OOP, không public trực tiếp danh sách users.
- Viết mã Java hoàn chỉnh, an toàn, có chú thích tiếng Việt.
Code Java đã sửa
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    // Danh sách được giữ private để bảo vệ dữ liệu nội bộ
    private final List<String> users;

    // Khởi tạo danh sách trong constructor để tránh NullPointerException
    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        if (user == null || user.trim().isEmpty()) {
            throw new IllegalArgumentException("User name must not be empty");
        }

        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
