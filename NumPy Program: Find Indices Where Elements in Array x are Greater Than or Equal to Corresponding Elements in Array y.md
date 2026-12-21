# NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## Aim
To write a NumPy program that finds the indices where elements of array x are greater than or equal to the corresponding elements of array y.

## Algorithm
1. Import the NumPy library.
2. Create two NumPy arrays x and y with the same shape.
3. Compare them element-wise with x >= y.
4. Use np.where() to obtain the indices where the condition is True.
5. Print the indices.

## Program
```python
import numpy as np

x = np.array([5, 12, 7, 20, 9])
y = np.array([3, 12, 10, 15, 9])
indices = np.where(x >= y)

print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices[0])
```

## Output
```
Array x: [ 5 12  7 20  9]
Array y: [ 3 12 10 15  9]
Indices where x >= y: [0 1 3 4]
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
