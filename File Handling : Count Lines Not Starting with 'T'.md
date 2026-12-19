# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith('T'):
            count += 1

print("Number of lines:", count)

## Output
<img width="1357" height="262" alt="image" src="https://github.com/user-attachments/assets/4704d32f-4d3f-4696-a8ef-37d8c6efe639" />

## Result
Thus, the Python program to count the number of lines in the file story.txt that do not start with the letter 'T' using file handling was successfully executed, and the output was verified.
