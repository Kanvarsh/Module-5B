# NumPy Program: Replace the Second Column in a 2D Array

## Aim
To write a NumPy program that deletes the second column from a 2D array and inserts a new column at the same position.

## Algorithm
1. Import the NumPy library.
2. Create a 2D NumPy array and a new column array.
3. Delete the second column (index 1) using np.delete().
4. Insert the new column at index 1 using np.insert().
5. Print the updated array.

## Program
```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])
new_col = np.array([20, 50, 80])

removed = np.delete(arr, 1, axis=1)
updated = np.insert(removed, 1, new_col, axis=1)

print("Original array:")
print(arr)
print("Array after replacing the second column:")
print(updated)
```

## Output
```
Original array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]
Array after replacing the second column:
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
