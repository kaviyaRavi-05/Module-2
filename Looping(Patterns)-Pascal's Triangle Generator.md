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
```program
import math
rows = int(input("Enter the number of rows: "))
for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        val = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(val, end=" ")
    print()
```


## Sample Output

<img width="600" height="370" alt="Screenshot 2026-12-17 164117" src="https://github.com/user-attachments/assets/d14d945e-0fe3-41a0-94a6-720344cb79e5" />


## Result
The Python program generates Pascal's Triangle for the user-specified number of rows using the combination formula $C(n, k) = \frac{n!}{k!(n - k)!}$ and prints each row with proper spacing

