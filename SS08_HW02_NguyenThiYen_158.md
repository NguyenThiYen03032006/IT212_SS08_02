# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Phân tích lỗi từ Stack Trace

### Mã nguồn gây lỗi

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws Exception {

        // Lỗi logic:
        // Không kiểm tra userId có tồn tại hay không

        String sql =
                "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps =
                connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

---

### Stack Trace thực tế

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:

Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS
FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

---

## 2. Giải thích lỗi

### Loại lỗi

```text
JdbcSQLIntegrityConstraintViolationException
```

Đây là lỗi vi phạm ràng buộc toàn vẹn dữ liệu (Integrity Constraint).

---

### Ràng buộc bị vi phạm

```text
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
```

Điều này có nghĩa:

* Cột transactions.user_id là khóa ngoại.
* Nó tham chiếu đến users.id.
* Mọi giá trị user_id trong bảng transactions phải tồn tại trong bảng users.

---

### Dữ liệu gây lỗi

```text
(99)
```

Giá trị user_id = 99 được insert.

Nhưng trong bảng USERS không tồn tại:

```text
ID = 99
```

Do đó H2 Database từ chối câu lệnh INSERT.

---

### Root Cause (Nguyên nhân gốc rễ)

Lỗi không nằm ở câu SQL.

Lỗi nằm ở tầng Repository:

```java
ps.setLong(2, userId);
ps.executeUpdate();
```

Hệ thống insert trực tiếp transaction mà không kiểm tra:

```text
User có tồn tại hay không
```

Khi user không tồn tại:

```text
Repository vẫn thực hiện INSERT
↓
Database phát hiện vi phạm khóa ngoại
↓
Ném ngoại lệ
↓
Hệ thống sập
```

---

## 3. Prompt gỡ lỗi tối ưu

Bạn là một Senior Java Debugger và Database Troubleshooting Expert.

Hãy phân tích lỗi Java dưới đây theo quy trình chuyên nghiệp.

### Mã nguồn

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws Exception {

        String sql =
            "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps =
            connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

### Stack Trace

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:

Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS
FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

### Yêu cầu

1. Đóng vai Java Debugger chuyên nghiệp.

2. Giải nghĩa toàn bộ Stack Trace.

3. Chỉ ra nguyên nhân gốc rễ (Root Cause).

4. Mô tả luồng xảy ra lỗi từng bước.

5. Đề xuất hướng khắc phục.

6. Refactor lại mã nguồn.

7. Trước khi INSERT:

   * Kiểm tra userId có tồn tại trong bảng USERS hay không.

8. Nếu user không tồn tại:

   * Không gọi INSERT.
   * Ném UserNotFoundException.

9. Sinh đầy đủ:

   * UserNotFoundException
   * Hàm existsUser()
   * TransactionRepository đã sửa

10. Code phải:

    * Java 17
    * JDBC thuần
    * Có try-with-resources
    * Tránh Resource Leak
    * Có comment giải thích

Trước khi xuất code:

* Phân tích lỗi
* Root Cause
* Thuật toán sửa lỗi

Sau đó mới sinh code hoàn chỉnh.

---

# 4. Minh chứng phản hồi AI

## Phân tích lỗi

Ngoại lệ:

```text
JdbcSQLIntegrityConstraintViolationException
```

cho biết hệ quản trị cơ sở dữ liệu đã từ chối thao tác INSERT vì vi phạm khóa ngoại.

---

## Root Cause

Dữ liệu:

```text
user_id = 99
```

được insert vào bảng:

```text
transactions
```

nhưng bảng:

```text
users
```

không tồn tại:

```text
id = 99
```

Do Repository không kiểm tra sự tồn tại của User trước khi lưu giao dịch.

---

## Thuật toán sửa lỗi

```text
Nhận userId

Kiểm tra userId tồn tại trong USERS

Nếu không tồn tại:
    throw UserNotFoundException

Nếu tồn tại:
    thực hiện INSERT transaction

Trả kết quả thành công
```

---

# UserNotFoundException

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User not found with id = " + userId);
    }
}
```

---

# TransactionRepository đã sửa

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Kiểm tra User có tồn tại hay không
     */
    private boolean existsUser(Long userId) throws Exception {

        String sql =
                "SELECT 1 FROM users WHERE id = ?";

        try (
                PreparedStatement ps =
                        connection.prepareStatement(sql)
        ) {

            ps.setLong(1, userId);

            try (
                    ResultSet rs =
                            ps.executeQuery()
            ) {
                return rs.next();
            }
        }
    }

    /**
     * Lưu giao dịch an toàn
     */
    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws Exception {

        // Kiểm tra User trước khi INSERT

        if (!existsUser(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql =
                "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (
                PreparedStatement ps =
                        connection.prepareStatement(sql)
        ) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }
}
```

---

# Ví dụ sử dụng

```java
try {

    repository.saveTransaction(
            "TX001",
            99L,
            5000
    );

} catch (UserNotFoundException e) {

    System.out.println(
            "Business Error: " + e.getMessage()
    );
}
```

---

# Kết quả sau khi sửa

Trước:

```text
Database Throw Foreign Key Exception
↓
Application Crash
```

Sau:

```text
Kiểm tra User
↓
Không tồn tại
↓
UserNotFoundException
↓
Xử lý nghiệp vụ an toàn
↓
Không làm sập hệ thống
```
