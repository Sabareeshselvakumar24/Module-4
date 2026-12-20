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
def count_lines_not_starting_with_t(filename):
  count = 0
  try:
    with open(filename, 'r') as file:
      for line in file:
        if not line.strip().startswith('T'):
          count += 1
    print("Number of lines not starting with 'T':", count)
  except FileNotFoundError:
    print(f"Error: File '{filename}' not found.")


# Replace 'story.txt' with your actual file name
count_lines_not_starting_with_t('story.txt')
```
## Output
Number of lines not starting with 'T': 3
## Result
Thus, the Python program to read a text file and count the number of lines not starting with the letter 'T' was written, executed, and verified successfully.
