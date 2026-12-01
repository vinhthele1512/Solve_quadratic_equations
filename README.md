# Solve_quadratic_equations
Solve quadratic equations using python.

# Quadratic Equation Solver | Giải Phương Trình Bậc 2 🧮

A simple Python program to solve quadratic equations (\(ax^2 + bx + c = 0\)), handling all mathematical edge cases and invalid user inputs.  
*Một chương trình Python cơ bản dùng để giải phương trình bậc 2 (\(ax^2 + bx + c = 0\)), xử lý đầy đủ các trường hợp toán học đặc biệt và kiểm tra lỗi nhập liệu.*

---

## ✨ Features | Tính năng chính

* **Full Case Handling / Xử lý mọi trường hợp:** 
  * Infinitely many solutions / Vô số nghiệm (\(a = b = c = 0\)).
  * No solution / Vô nghiệm (\(a = b = 0, c \neq 0\) hoặc \(\Delta < 0\)).
  * Linear equation / Phương trình bậc nhất (\(a = 0, b \neq 0\)).
  * Double root / Nghiệm kép (\(\Delta = 0\)).
  * Two distinct solutions / Hai nghiệm phân biệt (\(\Delta > 0\)).
* **Strict Input Validation / Kiểm tra dữ liệu chặt chẽ:** 
  * Prevents crashes when entering letters or special characters (`ValueError`).
  * Blocks invalid float values such as `NaN`, `inf`, and `-inf`.
* **Clean Zero Output / Chuẩn hóa số 0:** Automatically avoids displaying `-0.0` in results.
* **Continuous Loop / Chạy liên tục:** Allows solving multiple equations back-to-back until the user chooses to exit (enter `1` to stop).
* **Pure Python / Python thuần:** Uses built-in functions only; no external libraries required.

---

## 🚀 How to Run | Cách chạy chương trình

1. Make sure **Python 3** is installed on your machine. *(Đảm bảo máy đã cài đặt Python 3).*
2. Clone this repository or download the `.py` file. *(Tải file code về máy).*
3. Open your Terminal / Command Prompt, navigate to the folder containing the file, and run: *(Mở Terminal tại thư mục chứa file và chạy lệnh sau):*

```bash
python Sovle_quadratic_equations.py
```
*(Note: Replace the filename if yours is named differently / Thay đổi tên file nếu bạn lưu với tên khác).*

---

## 💻 Usage Example | Ví dụ minh họa

```text
Hello, world !
Enter number a: abc
You are not allowed to enter any characters other than numbers.
Enter number a: inf
Please choose a number outside nan, inf and -inf.
Enter number a: 1
Enter number b: -3
Enter number c: 2
The equation has two distinct solutions.
x1= 2.0
x2= 1.0
Select 1 to stop, select any to continue: 1
```

---

## 👤 Author | Tác giả

* **Le The Vinh (Ltvih)**
