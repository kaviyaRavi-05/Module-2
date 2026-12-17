# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```program
def result(a, b):
    mod = a % b
    print(mod)

num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))
result(num1, num2)
```


## Output

<img width="643" height="362" alt="Screenshot 2026-12-17 163017" src="https://github.com/user-attachments/assets/caf2d487-4684-406e-92de-bcb159a60808" />


## Result
The Python program follows the algorithm to define result(a, b), compute a % b, print the remainder, read two integer inputs from the user, and invoke result with those values.
