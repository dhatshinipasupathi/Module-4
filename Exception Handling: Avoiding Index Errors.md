# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")

## Output
<img width="1142" height="210" alt="image" src="https://github.com/user-attachments/assets/31dfaca5-35ce-4a08-9ddd-49ad9b52ca5f" />

## Result
Thus, the Python program to handle an IndexError using the try-except block was successfully executed, and the error was handled by displaying the custom message "You're out of list range".
