# Pandas Program: Join Two DataFrames Along Rows

## Aim
To write a Pandas program that joins two DataFrames along rows and stores the result in a new DataFrame.

## Algorithm
1. Import the Pandas library.
2. Create the first DataFrame from a dictionary.
3. Create the second DataFrame from another dictionary.
4. Concatenate both DataFrames along rows using pd.concat() with axis=0.
5. Print the joined DataFrame.

## Program
```python
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2'],
    'name': ['Arun', 'Divya'],
    'marks': [80, 88]
}
student_data2 = {
    'student_id': ['S3', 'S4'],
    'name': ['Karthik', 'Meena'],
    'marks': [75, 92]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)
joined = pd.concat([df1, df2], axis=0, ignore_index=True)

print("First DataFrame:")
print(df1)
print("Second DataFrame:")
print(df2)
print("Joined DataFrame:")
print(joined)
```

## Output
```
First DataFrame:
  student_id   name  marks
0         S1   Arun     80
1         S2  Divya     88
Second DataFrame:
  student_id     name  marks
0         S3  Karthik     75
1         S4    Meena     92
Joined DataFrame:
  student_id     name  marks
0         S1     Arun     80
1         S2    Divya     88
2         S3  Karthik     75
3         S4    Meena     92
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
