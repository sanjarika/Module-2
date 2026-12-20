# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
import math

rows = int(input())

for i in range(rows):
    print(" " * (rows - i - 1), end="")
    row_vals = [str(math.comb(i, j)) for j in range(i + 1)]
    print(" ".join(row_vals))
```

## Sample Output
<img width="614" height="679" alt="image" src="https://github.com/user-attachments/assets/f4f06e5c-10ac-4976-8864-8067dc6f5e5b" />


## Result
The program executed successfully.
