
# LU-DECOMPOSITION

## AIM:
To write a Python program to find the LU Decomposition of a matrix.

## Equipment Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm:

1. Import the required package `scipy.linalg` using `lu`.
2. Get input from the user and print the L and U matrices using `print()`.
3. Import `lu_factor` and `lu_solve` from `scipy.linalg` and store the LU decomposition in a variable.
4. Print the result.

## Program:

### (i) To find the L and U matrix

```python
# Program to find L and U matrix using LU decomposition.
# Developed by: UDHAYA DHARSHINI T
# Register Number: 212225230288

import numpy as np
from scipy.linalg import lu

matrix = np.array(eval(input()))

P, L, U = lu(matrix)

print(L)
print(U)
```

### Output:

```text
Enter the matrix:
[[1, 2], [3, 4]]

L Matrix:
[[1.  0. ]
 [0.33333333 1. ]]

U Matrix:
[[3. 4.]
 [0. 0.66666667]]
```

### (ii) To find the LU Decomposition of a matrix

```python
# Program to solve a matrix using LU decomposition.
# Developed by: UDHAYA DHARSHINI T
# Register Number: 212225230288

import numpy as np
from scipy.linalg import lu_factor, lu_solve

A = np.array(eval(input()))
B = np.array(eval(input()))

lu, pivot = lu_factor(A)

result = lu_solve((lu, pivot), B)

print(result)
```


## Output:
<img width="1920" height="1150" alt="Screenshot 2026-02-07 085220" src="https://github.com/user-attachments/assets/1173a332-7b5d-4a0b-9093-639b58df86ff" />
<img width="1920" height="1150" alt="Screenshot 2026-02-07 085231" src="https://github.com/user-attachments/assets/f41eb657-f00b-4a68-b85e-a36a8db879d3" />




## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

