# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## Aim
To create and display a DataFrame using Pandas from a dictionary with custom index labels.

## Algorithm
1. Import the Pandas library.
2. Create a dictionary with name, score, attempts and qualify fields.
3. Create a list of custom index labels.
4. Build the DataFrame using pd.DataFrame() with the dictionary and labels.
5. Display the DataFrame.

## Program
```python
import pandas as pd

exam_data = {
    'name': ['Anu', 'Bala', 'Chitra'],
    'score': [85, 72, 90],
    'attempts': [1, 2, 1],
    'qualify': ['yes', 'no', 'yes']
}
labels = ['a', 'b', 'c']

df = pd.DataFrame(exam_data, index=labels)
print(df)
```

## Output
```
     name  score  attempts qualify
a     Anu     85         1     yes
b    Bala     72         2      no
c  Chitra     90         1     yes
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
