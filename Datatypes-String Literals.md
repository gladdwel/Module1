# Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 💻 Program
```python
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## Output
```text
Enter real part: 4
Enter imaginary part: 5
Complex number: (4+5j)
Real part: 4.0
Imaginary part: 5.0
```

## Result
Thus, the Python program that reads two integers, creates a complex number using them, and prints the complex number along with its real and imaginary parts has been executed successfully, and the output was verified.
