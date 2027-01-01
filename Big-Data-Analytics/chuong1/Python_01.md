# PYTHON FOR BEGINNERS
## 25 bài thực hành lập trình Python từ cơ bản đến ứng dụng

**Đối tượng:** Người mới bắt đầu học lập trình (Beginner)

**Mục tiêu:** Hiểu Python là gì, biết cách viết chương trình, xử lý dữ liệu và giải quyết các bài toán đơn giản bằng Python.

---

# PHẦN I. LÀM QUEN VỚI PYTHON

## Task 01. Python là gì? Chương trình Python đầu tiên

**Mục tiêu:** Hiểu Python là một ngôn ngữ lập trình, dùng để giao tiếp với máy tính thông qua các câu lệnh.

**Yêu cầu:**
1. Hiển thị dòng chữ Hello Python!
2. Hiển thị tên của người học.
3. Hiển thị một thông điệp giới thiệu về Python.

**Code:**

```python
print("Hello Python!")
print("My name is John")
print("Python is a programming language")
```

**Câu hỏi suy nghĩ:**
- Hàm `print()` có tác dụng gì?
- Nếu thay đổi nội dung bên trong dấu ngoặc kép thì điều gì xảy ra?
- Python có thể thực hiện những công việc gì?

## Task 02. Làm quen với Comment

**Mục tiêu:** Hiểu cách ghi chú trong chương trình.

**Yêu cầu:**
1. Viết một chương trình hiển thị thông tin cá nhân.
2. Sử dụng dấu `#` để ghi chú từng phần của chương trình.
3. Quan sát sự khác biệt giữa câu lệnh Python và comment.

```python
# Display personal information

print("Name: John")
print("Age: 20")

# End of program
```

## Task 03. Biến (Variables)

**Mục tiêu:** Hiểu biến là nơi đặt tên để tham chiếu đến dữ liệu trong chương trình.

**Yêu cầu:**
1. Tạo biến lưu họ tên.
2. Tạo biến lưu tuổi.
3. Tạo biến lưu điểm trung bình.
4. Hiển thị các giá trị.

```python
name = "John"
age = 20
score = 8.5

print(name)
print(age)
print(score)
```

**Câu hỏi:** Khi thay đổi giá trị của biến `age`, kết quả chương trình thay đổi như thế nào?

## Task 04. Các kiểu dữ liệu cơ bản

**Mục tiêu:** Nhận biết các kiểu dữ liệu trong Python.

| Kiểu dữ liệu | Ví dụ |
|---|---|
| int | 25 |
| float | 8.5 |
| str | "Python" |
| bool | True |

**Yêu cầu:**
1. Tạo 4 biến thuộc 4 kiểu dữ liệu trên.
2. Sử dụng hàm `type()` để xác định kiểu dữ liệu.
3. Hiển thị kết quả.

```python
age = 25
price = 19.5
name = "Python"
is_student = True

print(type(age))
print(type(price))
print(type(name))
print(type(is_student))
```

## Task 05. Nhập dữ liệu từ bàn phím

**Mục tiêu:** Hiểu cách chương trình tiếp nhận dữ liệu từ người sử dụng.

**Yêu cầu:**
1. Nhập tên người dùng.
2. Nhập tuổi.
3. Hiển thị lời chào và thông tin vừa nhập.

```python
name = input("Enter your name: ")
age = input("Enter your age: ")

print("Hello", name)
print("Your age is", age)
```

**Câu hỏi:** Tại sao dữ liệu nhập bằng `input()` mặc định là kiểu chuỗi?

---

# PHẦN II. XỬ LÝ DỮ LIỆU VÀ TÍNH TOÁN

## Task 06. Các phép toán số học

**Mục tiêu:** Sử dụng Python như một máy tính.

**Yêu cầu:** Nhập hai số và tính:
- Tổng.
- Hiệu.
- Tích.
- Thương.
- Lũy thừa.
- Chia lấy phần dư.

```python
a = 20
b = 6

print("Sum:", a + b)
print("Difference:", a - b)
print("Product:", a * b)
print("Division:", a / b)
print("Power:", a ** b)
print("Remainder:", a % b)
```

## Task 07. Chuyển đổi kiểu dữ liệu

**Mục tiêu:** Hiểu tại sao cần chuyển đổi dữ liệu trước khi tính toán.

**Yêu cầu:**
1. Nhập hai số từ bàn phím.
2. Chuyển chúng thành kiểu `float`.
3. Tính tổng và trung bình cộng.

```python
a = float(input("Enter number 1: "))
b = float(input("Enter number 2: "))

total = a + b
average = total / 2

print("Total:", total)
print("Average:", average)
```

## Task 08. Xử lý chuỗi (String)

**Mục tiêu:** Biết cách xử lý văn bản trong Python.

**Yêu cầu:**
1. Nhập họ tên.
2. Hiển thị họ tên viết hoa.
3. Hiển thị họ tên viết thường.
4. Đếm số ký tự.
5. Kiểm tra chuỗi có chứa từ Python hay không.

```python
text = input("Enter a sentence: ")

print(text.upper())
print(text.lower())
print(len(text))
print("Python" in text)
```

## Task 09. Toán tử so sánh và Logic

**Mục tiêu:** Biết cách kiểm tra điều kiện đúng hoặc sai.

**Yêu cầu:** Nhập tuổi và kiểm tra:
1. Người dùng có đủ 18 tuổi không?
2. Tuổi có nằm trong khoảng 18 đến 60 không?
3. Người dùng có dưới 18 tuổi hoặc trên 60 tuổi không?

```python
age = int(input("Enter age: "))

print(age >= 18)
print(18 <= age <= 60)
print(age < 18 or age > 60)
```

## Task 10. Làm quen với f-string

**Mục tiêu:** Kết hợp dữ liệu và văn bản để tạo thông báo.

**Yêu cầu:** Nhập tên, tuổi và điểm trung bình; hiển thị thành một câu hoàn chỉnh.

```python
name = "John"
age = 20
score = 8.5

print(f"My name is {name}")
print(f"I am {age} years old")
print(f"My average score is {score}")
```

---

# PHẦN III. ĐIỀU KHIỂN LUỒNG CHƯƠNG TRÌNH

## Task 11. Cấu trúc điều kiện if

**Mục tiêu:** Hiểu cách chương trình đưa ra quyết định.

**Yêu cầu:** Nhập điểm trung bình và xếp loại:
- Điểm từ 8 trở lên: Giỏi.
- Điểm từ 6.5 đến dưới 8: Khá.
- Điểm từ 5 đến dưới 6.5: Trung bình.
- Dưới 5: Yếu.

```python
score = float(input("Enter score: "))

if score >= 8:
    print("Excellent")
elif score >= 6.5:
    print("Good")
elif score >= 5:
    print("Average")
else:
    print("Weak")
```

## Task 12. Cấu trúc lặp for

**Mục tiêu:** Hiểu cách máy tính thực hiện một công việc nhiều lần.

**Yêu cầu:**
1. In các số từ 1 đến 10.
2. Tính tổng các số từ 1 đến 100.
3. In bảng cửu chương của số 5.

```python
for i in range(1, 11):
    print(i)

total = 0

for i in range(1, 101):
    total += i

print("Total:", total)
```

## Task 13. Cấu trúc lặp while

**Mục tiêu:** Hiểu vòng lặp dựa trên điều kiện.

**Yêu cầu:** Viết chương trình yêu cầu người dùng nhập mật khẩu. Chương trình tiếp tục yêu cầu nhập lại cho đến khi mật khẩu đúng.

```python
password = ""

while password != "python123":
    password = input("Enter password: ")

print("Access granted!")
```

## Task 14. Kết hợp vòng lặp và điều kiện

**Mục tiêu:** Giải quyết bài toán bằng cách kết hợp nhiều cấu trúc lập trình.

**Yêu cầu:**
1. In các số từ 1 đến 50.
2. Chỉ hiển thị các số chia hết cho 3.
3. Tính tổng các số chia hết cho 3.

```python
total = 0

for i in range(1, 51):
    if i % 3 == 0:
        print(i)
        total += i

print("Total:", total)
```

---

# PHẦN IV. CẤU TRÚC DỮ LIỆU

## Task 15. Danh sách (List)

**Mục tiêu:** Hiểu cách lưu nhiều giá trị trong cùng một cấu trúc dữ liệu.

**Yêu cầu:**
1. Tạo danh sách 5 điểm số.
2. Hiển thị danh sách.
3. Truy cập phần tử đầu tiên và cuối cùng.
4. Tính số lượng phần tử.

```python
scores = [7.5, 8.0, 6.5, 9.0, 8.5]

print(scores)
print(scores[0])
print(scores[-1])
print(len(scores))
```

## Task 16. Thêm, sửa và xóa dữ liệu trong List

**Mục tiêu:** Biết cách cập nhật dữ liệu.

**Yêu cầu:**
1. Tạo danh sách tên 3 sinh viên.
2. Thêm một sinh viên.
3. Thay đổi tên sinh viên đầu tiên.
4. Xóa một sinh viên.
5. Hiển thị danh sách sau khi cập nhật.

```python
students = ["An", "Binh", "Cuong"]

students.append("Dung")
students[0] = "Anh"
students.remove("Binh")

print(students)
```

## Task 17. Dictionary – Dữ liệu dạng cặp Key và Value

**Mục tiêu:** Hiểu cách tổ chức dữ liệu có cấu trúc.

**Yêu cầu:** Tạo một Dictionary lưu thông tin sinh viên gồm:
- Mã sinh viên.
- Họ tên.
- Tuổi.
- Điểm trung bình.

```python
student = {
    "id": "SV001",
    "name": "Nguyen Van A",
    "age": 20,
    "score": 8.5
}

print(student["name"])
print(student["score"])
```

## Task 18. Kết hợp List và Dictionary

**Mục tiêu:** Mô phỏng dữ liệu thực tế.

**Yêu cầu:** Tạo danh sách gồm 3 sinh viên. Mỗi sinh viên là một Dictionary.

```python
students = [
    {"name": "An", "score": 8.0},
    {"name": "Binh", "score": 7.5},
    {"name": "Cuong", "score": 9.0}
]

for student in students:
    print(student["name"], student["score"])
```

**Bài tập mở rộng:** Tính điểm trung bình của cả lớp.

## Task 19. Tuple và Set

**Mục tiêu:** Làm quen với hai cấu trúc dữ liệu khác.

**Yêu cầu:**
1. Tạo Tuple chứa các ngày trong tuần.
2. Tạo Set chứa các mã sinh viên, trong đó có một số mã trùng nhau.
3. Quan sát sự khác biệt giữa Tuple và Set.

```python
days = ("Monday", "Tuesday", "Wednesday")

student_ids = {"SV001", "SV002", "SV001", "SV003"}

print(days)
print(student_ids)
```

---

# PHẦN V. HÀM VÀ TỔ CHỨC CHƯƠNG TRÌNH

## Task 20. Xây dựng hàm (Function)

**Mục tiêu:** Hiểu cách chia chương trình thành các chức năng nhỏ.

**Yêu cầu:**
1. Viết hàm tính tổng hai số.
2. Viết hàm tính bình phương một số.
3. Gọi các hàm và hiển thị kết quả.

```python
def calculate_sum(a, b):
    return a + b

def square(number):
    return number ** 2

print(calculate_sum(10, 20))
print(square(5))
```

## Task 21. Hàm có tham số và giá trị trả về

**Mục tiêu:** Hiểu cách truyền dữ liệu vào hàm và nhận kết quả.

**Yêu cầu:** Viết hàm tính điểm trung bình của một danh sách điểm.

```python
def calculate_average(scores):
    return sum(scores) / len(scores)

scores = [8, 7, 9, 10, 6]

result = calculate_average(scores)

print("Average:", result)
```

## Task 22. Sử dụng thư viện Python

**Mục tiêu:** Hiểu Python có thể sử dụng các thư viện để mở rộng chức năng.

**Yêu cầu:**
1. Sử dụng thư viện `math` để tính căn bậc hai.
2. Sử dụng thư viện `random` để tạo số ngẫu nhiên.
3. Quan sát kết quả qua nhiều lần chạy.

```python
import math
import random

number = 25

print(math.sqrt(number))
print(random.randint(1, 100))
```

## Task 23. Xử lý lỗi với try-except

**Mục tiêu:** Biết cách xử lý lỗi khi người dùng nhập dữ liệu không hợp lệ.

**Yêu cầu:** Viết chương trình chia hai số. Nếu người dùng nhập sai dữ liệu hoặc mẫu số bằng 0, chương trình phải thông báo lỗi thay vì dừng đột ngột.

```python
try:
    a = float(input("Enter a: "))
    b = float(input("Enter b: "))

    result = a / b

    print("Result:", result)

except ValueError:
    print("Please enter valid numbers")

except ZeroDivisionError:
    print("Cannot divide by zero")
```

---

# PHẦN VI. LÀM VIỆC VỚI FILE VÀ DỮ LIỆU

## Task 24. Đọc và ghi dữ liệu vào File

**Mục tiêu:** Hiểu cách Python lưu trữ và đọc dữ liệu từ bên ngoài chương trình.

**Yêu cầu:**
1. Ghi một đoạn văn bản vào file `data/students.txt`.
2. Đọc nội dung file.
3. Hiển thị nội dung ra màn hình.

```python
# Write data
with open("data/students.txt", "w", encoding="utf-8") as file:
    file.write("An\n")
    file.write("Binh\n")
    file.write("Cuong\n")

# Read data
with open("data/students.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

## Task 25. Mini Project – Xây dựng chương trình quản lý khách hàng

**Mục tiêu:** Tổng hợp các kiến thức đã học để xây dựng một chương trình nhỏ có tính ứng dụng.

**Yêu cầu:**

Xây dựng chương trình quản lý danh sách khác hàng với các chức năng:

1. Đếm số khách hàng
2. Hiển thị danh sách họ tên khách hàng.
3. Hiển thị thông tin khách hàng có tên: Sophia Garcia
4. Tính tuổi trung bình của khách hàng.
5. Bổ sung thông tin của bạn vào danh sách

**Dữ liệu:**

1. VD.xml
2. VD.json

# PHẦN VII. TỔNG KẾT VÀ TỰ ĐÁNH GIÁ

Sau khi hoàn thành 25 task, người học cần trả lời được các câu hỏi:

1. Python là gì? Python được sử dụng trong những lĩnh vực nào?
2. Biến và kiểu dữ liệu có vai trò gì?
3. Sự khác biệt giữa List và Dictionary?
4. Khi nào sử dụng If-Else?
5. Sự khác biệt giữa vòng lặp For và While?
6. Function có tác dụng gì?
7. Thư viện Python là gì?
8. Tại sao cần xử lý lỗi?
9. Python có thể đọc và ghi dữ liệu từ file như thế nào?
10. Có thể sử dụng Python để xây dựng những ứng dụng nào?

**Khuyến nghị:** Không nên chỉ copy code mẫu. Người học cần tự viết lại chương trình, thay đổi dữ liệu đầu vào và quan sát sự thay đổi của kết quả.
