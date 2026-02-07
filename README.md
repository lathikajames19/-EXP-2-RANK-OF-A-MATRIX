# -EXP-2-RANK-OF-A-MATRIX
# Name: LATHIKA.K
# Reg no: 212224230140
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1:Read the matrix.
### Step 2:Convert the matrix into row echelon form using row operations.
### Step 3:Count the number of non-zero rows.
### Step 4:That count is the rank of the matrix. 
## Program:
```
import numpy as np

A = np.array([[1, 2, 3],
              [3, 6, 9]])

rank = np.linalg.matrix_rank(A)
print(rank)
```
## Output:

<img width="451" height="233" alt="image" src="https://github.com/user-attachments/assets/bb9dbf57-289a-4289-8e00-660777f768d9" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.
