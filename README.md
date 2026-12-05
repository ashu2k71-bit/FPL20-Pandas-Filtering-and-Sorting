
# FPL20: Pandas Filtering and Sorting

## Description
A Python program that filters eligible students and sorts them using Pandas.

## Eligibility Criteria
- Marks must be at least 60.
- Attendance must be at least 75%.
- Sort by marks in descending order.
- Sort names alphabetically when marks are equal.

## How to Run

```bash
pip install pandas
python main.py
```

## Sample Test Case 1: Eligible Students

### Input
```text
4
Aman 85 90
Rohan 55 80
Neha 75 85
Rahul 90 70
```

### Output
```text
Name  Marks  Attendance
Aman     85          90
Neha     75          85
Total Eligible: 2
```

## Sample Test Case 2: No Eligible Students

### Input
```text
3
Aman 50 80
Rohan 80 60
Neha 40 50
```

### Output
```text
No Eligible Students
Total Eligible: 0
```

## Sample Test Case 3: Tied Marks

### Input
```text
4
Rohan 85 90
Aman 85 80
Neha 95 90
Karan 85 75
```

### Output
```text
 Name  Marks  Attendance
 Neha     95          90
 Aman     85          80
Karan     85          75
Rohan     85          90
Total Eligible: 4
```
