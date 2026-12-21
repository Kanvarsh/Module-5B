# NumPy Program: Column-wise Sorting of a 2D Array

## Aim
To write a NumPy program that sorts the elements in each column of a 2D array in ascending order.

## Algorithm
1. Import the NumPy library.
2. Create a 2D NumPy array.
3. Sort each column using np.sort() with axis=0.
4. Print the original array and the column-wise sorted array.

## Program
```python
import numpy as np

arr = np.array([[9, 4, 2],
                [1, 7, 5],
                [6, 3, 8]])
sorted_cols = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Column-wise sorted array:")
print(sorted_cols)
```

## Output
```
Original array:
[[9 4 2]
 [1 7 5]
 [6 3 8]]
Column-wise sorted array:
[[1 3 2]
 [6 4 5]
 [9 7 8]]
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
