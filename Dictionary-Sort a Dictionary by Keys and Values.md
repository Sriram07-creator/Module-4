# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
# Define a dictionary with key-value pairs
my_dict = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'orange': 'orange'}

# Sort by Keys alphabetically
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort by Values alphabetically
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the original and sorted dictionaries
print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```
## Sample Output
```
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'orange': 'orange'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'grape': 'purple', 'orange': 'orange'}
Sorted by Values: {'orange': 'orange', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```
## Result
Thus, the Python program to sort a dictionary alphabetically by its keys and values has been successfully implemented and executed.


