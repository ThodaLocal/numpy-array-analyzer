# NumPy Array Analyzer

Lab 4 (FPL19) — Programming for Problem-solving using Python 2, Section E.

A Python program that reads a list of integers and creates a NumPy array. It displays:

- The maximum, minimum and mean of the array (mean with exactly two decimal places)
- The elements at indices 1, 3, 5, ... using slicing
- The array after adding 5 to every element (vectorized operation)

## Program

`numpy_array_analyzer.py`

## Sample Input / Output

### Sample 1

Input:
```
5
10 20 30 40 50
```

Output:
```
Array: [10 20 30 40 50]
Maximum: 50
Minimum: 10
Mean: 30.00
Elements at indices 1, 3, 5, ...: [20 40]
Array after adding 5: [15 25 35 45 55]
```

### Sample 2 (with negative numbers and zero)

Input:
```
6
-10 0 5 -3 8 2
```

Output:
```
Array: [-10   0   5  -3   8   2]
Maximum: 8
Minimum: -10
Mean: 0.33
Elements at indices 1, 3, 5, ...: [ 0 -3  2]
Array after adding 5: [-5  5 10  2 13  7]
```

### Sample 3

Input:
```
4
7 3 9 1
```

Output:
```
Array: [7 3 9 1]
Maximum: 9
Minimum: 1
Mean: 5.00
Elements at indices 1, 3, 5, ...: [3 1]
Array after adding 5: [12  8 14  6]
```
