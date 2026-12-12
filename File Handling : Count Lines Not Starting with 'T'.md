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
```
def count_lines_not_starting_with_T():
    count = 0
    try:
        with open("story.txt", "r") as file:
            for line in file:
                # Check if the line does not start with 'T'
                if not line.startswith('T'):
                    count += 1
        print("Number of lines not starting with 'T':", count)
    except FileNotFoundError:
        print("Error: The file 'story.txt' was not found.")

# Sample creation of 'story.txt' for demonstration
with open("story.txt", "w") as f:
    f.write("The quick brown fox jumps over the lazy dog.\n")
    f.write("A journey of a thousand miles begins with a single step.\n")
    f.write("To be or not to be, that is the question.\n")
    f.write("Python is a versatile programming language.\n")

# Call the function
count_lines_not_starting_with_T()
```

## Output
```
Number of lines not starting with 'T': 2
```

## Result
Thus, the Python program to read story.txt and count the number of lines that do not start with 'T' has been successfully implemented and executed.

