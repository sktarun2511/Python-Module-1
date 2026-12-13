# Student Name: TARUN K

**Registration Number:** 212226040562

## 1. Conditional Statements in Python: Even or Odd Checker

### 🎯 Aim
To determine whether an integer is even or odd using an `if...else` statement.

### 🧠 Algorithm
1. Read an integer from the user.
2. Find its remainder when divided by 2.
3. If the remainder is 0, display `EVEN`; otherwise, display `ODD`.

### 💻 Program
```python
number = int(input())

if number % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

### Output
```text
Input: 14
EVEN
```

### Result
The program correctly identifies an integer as even or odd.

## 2. Datatypes: Boolean Expression Evaluation in Python

### 🎯 Aim
To evaluate Boolean comparisons and arithmetic expressions involving `True` and `False`.

### 🧠 Algorithm
1. Evaluate `0 == True` and `False == False`.
2. Add `True` to `True`, and add `False` to `9`.
3. Print each result with its label.

### 💻 Program
```python
a = 0 == True
b = False == False
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

### Output
```text
a is False
b is True
c: 2
d: 9
```

### Result
The program evaluates and displays the requested Boolean and arithmetic expressions.

## 3. Datatypes: Character Literals in Python

### 🎯 Aim
To assign and display the character literals `'T'` and `'a'`.

### 🧠 Algorithm
1. Store `'T'` and `'a'` in separate variables.
2. Print each variable on a new line.

### 💻 Program
```python
first_character = 'T'
second_character = 'a'

print(first_character)
print(second_character)
```

### Output
```text
T
a
```

### Result
The program stores and prints both character literals.

## 4. Datatypes: Complex Number Creation in Python

### 🎯 Aim
To create a complex number from two integer inputs and display the number and its real and imaginary parts.

### 🧠 Algorithm
1. Read integers for the real and imaginary parts.
2. Create a complex number using `complex()`.
3. Print the complex number, its real part, and its imaginary part.

### 💻 Program
```python
real_part = int(input())
imaginary_part = int(input())
number = complex(real_part, imaginary_part)

print(number)
print(float(number.real))
print(float(number.imag))
```

### Output
```text
Input: 3
Input: 4
(3+4j)
3.0
4.0
```

### Result
The program creates and displays a complex number and both of its components.

## 5. Datatypes: Read and Print a String in Python

### 🎯 Aim
To read a string from the user and print the same string.

### 🧠 Algorithm
1. Read a line of text using `input()`.
2. Store it in a string variable.
3. Print the stored string.

### 💻 Program
```python
text = input()
print(text)
```

### Output
```text
Input: Python is fun
Python is fun
```

### Result
The program reads and displays the entered string.