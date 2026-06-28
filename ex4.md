# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# Phân tích chi tiết lý do lựa chọn

Phương án B là prompt tối ưu nhất vì áp dụng đầy đủ các nguyên tắc thiết kế prompt cho hoạt động kiểm thử phần mềm (Software Testing).

## 1. Xác định rõ vai trò (Role)

Prompt B quy định:

```text
Hãy đóng vai trò là một Senior QA Engineer.
```

Điều này giúp AI tập trung vào tư duy kiểm thử thay vì tư duy lập trình thông thường.

AI sẽ ưu tiên:

* Bao phủ test case.
* Phát hiện lỗi biên.
* Đảm bảo chất lượng phần mềm.

---

## 2. Xác định rõ mục tiêu (Goal)

Prompt nêu rõ:

```text
Viết class unit test cho PasswordValidator.
```

Mục tiêu cụ thể giúp AI không đi chệch sang:

* Refactor code.
* Viết lại thuật toán.
* Tối ưu regex.

---

## 3. Có ràng buộc kỹ thuật rõ ràng

Prompt yêu cầu:

```text
JUnit 5
Assertions
Parameterized Test
```

Điều này giúp AI sinh đúng framework kiểm thử cần sử dụng.

Nếu không chỉ rõ, AI có thể:

* Sinh JUnit 4.
* Sinh TestNG.
* Viết test thủ công bằng main().

---

## 4. Bao phủ đầy đủ Edge Cases

Prompt yêu cầu rõ:

```text
null
chuỗi rỗng
quá ngắn
quá dài
khoảng trắng
thiếu chữ hoa
thiếu chữ thường
thiếu số
thiếu ký tự đặc biệt
```

Đây là yếu tố quan trọng nhất.

Một bộ test chỉ có happy-path là chưa đủ.

---

## 5. Yêu cầu Parameterized Test

Prompt quy định:

```text
@ParameterizedTest
@ValueSource
```

Ưu điểm:

* Giảm trùng lặp code.
* Dễ mở rộng dữ liệu test.
* Chuẩn thực tế doanh nghiệp.

---

# Lý do loại trừ phương án A

Prompt A:

```text
Hãy viết unit test cho class PasswordValidator của tôi.
```

Nhược điểm:

* Không yêu cầu JUnit 5.
* Không yêu cầu Parameterized Test.
* Không liệt kê Edge Cases.
* Không quy định mức độ bao phủ.

Nguy cơ:

AI chỉ sinh vài test đơn giản như:

```java
assertTrue(...)
assertFalse(...)
```

nhưng bỏ sót các trường hợp biên quan trọng.

---

# Lý do loại trừ phương án C

Prompt C:

```text
Hãy viết lại PasswordValidator bằng regex ngắn hơn
để tôi không phải viết unit test.
```

Đây là tư duy sai trong kiểm thử phần mềm.

Nhược điểm:

* Không giải quyết yêu cầu bài toán.
* Dù regex ngắn hay dài vẫn phải kiểm thử.
* Vi phạm nguyên tắc chất lượng phần mềm.

Unit Test không thể bị thay thế bằng việc "tin tưởng code".

---

# Mã nguồn JUnit 5 Test Class

Giả sử lớp cần kiểm thử có phương thức:

```java
boolean isValid(String password)
```

---

## PasswordValidatorTest.java

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    // ===== VALID PASSWORDS =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc123@#",
            "StrongPass1!",
            "Java2025$",
            "Secure@123",
            "GoodPwd9%"
    })
    void shouldAcceptValidPasswords(String password) {

        assertTrue(
                validator.isValid(password)
        );
    }

    // ===== NULL & EMPTY =====

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmptyPassword(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== TOO SHORT =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Aa1@123"
    })
    void shouldRejectTooShortPassword(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== TOO LONG =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1234567890@XYZ!"
    })
    void shouldRejectTooLongPassword(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== NO UPPERCASE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "java1234#"
    })
    void shouldRejectPasswordWithoutUppercase(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== NO LOWERCASE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "JAVA1234#"
    })
    void shouldRejectPasswordWithoutLowercase(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== NO DIGIT =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "JavaRocks#"
    })
    void shouldRejectPasswordWithoutDigit(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== NO SPECIAL CHARACTER =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123",
            "Java2025"
    })
    void shouldRejectPasswordWithoutSpecialCharacter(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== CONTAINS SPACE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Pass 123@",
            "Java 2025#"
    })
    void shouldRejectPasswordContainingSpace(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== EXACT BOUNDARY TESTS =====

    @Test
    void shouldAcceptPasswordWithLength8() {

        assertTrue(
                validator.isValid(
                        "Aa1@1234"
                )
        );
    }

    @Test
    void shouldAcceptPasswordWithLength20() {

        assertTrue(
                validator.isValid(
                        "Abcd1234@Efgh5678$X"
                )
        );
    }
}
```

---

# Kết luận

Phương án **B** là lựa chọn tốt nhất vì:

* Có Role rõ ràng.
* Có Goal cụ thể.
* Có ràng buộc kỹ thuật đầy đủ.
* Yêu cầu Parameterized Test.
* Bao phủ toàn bộ Edge Cases.
* Tạo ra bộ kiểm thử có chất lượng gần với tiêu chuẩn QA thực tế trong doanh nghiệp.
