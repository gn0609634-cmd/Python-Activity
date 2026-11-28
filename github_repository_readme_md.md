# Python-Activity-Based-Learning

**Programming Practical / Laboratory Record — 10 Selected Case Studies**

| Field | Details |
| :--- | :--- |
| **Student Name** | **EEDUPALLI GANESH** |
| **Roll Number** | **26000484** |
| **Section** | **1** |
| **Branch** | **CSE (Computer Science and Engineering)** |
| **Year / Semester** | **I Year / I Semester** |
| **Subject** | **Python Programming** |

---

## Syllabus Compliance Statement

All 10 programming solutions in this repository are developed **strictly using only the assigned syllabus**:
- Computational Thinking, Algorithms, Flowcharts, and Pseudocode
- Variables, Data Types (`int`, `float`, `str`, `bool`), and Operators
- Conditional Statements (`if`, `elif`, `else`, nested conditionals)
- Loops (`while` and `for` loops) and Pattern Generation
- Strings, Indexing, Slicing, and String Operations
- Lists and Nested Lists (2D Matrices)
- Tuples, Tuple Operations, and Tuple Unpacking

*(No out-of-syllabus constructs such as user-defined `def` functions, dictionaries, sets, exception handling, or file I/O are used.)*

---

## Index of Selected Case Studies

| Problem No. | Case Study ID | Problem Title | Core Syllabus Concept Tested |
| :---: | :---: | :--- | :--- |
| **Problem 1** | Case Study #4 | Employee Payroll and Deduction Analysis | Variables, Data Types, Arithmetic Operators |
| **Problem 2** | Case Study #3 | Hospital Billing and Patient Classification | Conditional Statements (`if-elif-else`), Logical Operators |
| **Problem 3** | Case Study #2 | Progressive Electricity Billing & Slab Analysis | Multi-Slab Nested Conditionals, Rebates & Surcharges |
| **Problem 4** | Case Study #12 | Attendance Recovery Computation | Condition-Controlled `while` Loops |
| **Problem 5** | Case Study #27 | Advanced Symmetric Numeric Pattern Generator | Nested `for` Loops & Pattern Generation |
| **Problem 6** | Case Study #33 | Campus Registration Identifier Analyzer | Strings, Slicing, and Character Validation Methods |
| **Problem 7** | Case Study #35 | Text Compression Using Character Runs | String Traversal & Run-Length Encoding |
| **Problem 8** | Case Study #28 | Repeated Transaction & Threshold Detection | 1D Lists, `.append()`, and Membership (`in`) |
| **Problem 9** | Case Study #42 | Student Marks Matrix Analysis | Nested Lists (2D Matrix), Row/Column Aggregation |
| **Problem 10** | Case Study #49 | Tuple-Based Product Catalogue Audit | Tuples, Tuple Operations, and Tuple Unpacking |

---

## Problem 1: Employee Payroll and Deduction Analysis (Case Study #4)

### 1. Problem Statement
Calculate the monthly net salary of an employee from their basic pay, overtime hours worked, and performance incentive amount. Compute House Rent Allowance (HRA at 20% of Basic Pay), Dearness Allowance (DA at 15% of Basic Pay), and Overtime Pay (Rs. 250 per overtime hour). Gross Salary is the sum of Basic Pay, HRA, DA, Overtime Pay, and Incentive. Apply progressive deductions: Provident Fund (PF at 12% of Basic Pay) and Professional Tax (Rs. 200 if Gross Salary >= Rs. 25,000, otherwise Rs. 0). Display Gross Salary, Total Deductions, and Net Salary.

### 2. Objective
- To decompose a multi-component payroll formula into sequential arithmetic steps.
- To demonstrate numerical data types (`float`, `int`), arithmetic operators, and threshold deduction logic.

### 3. Assumptions
- Basic Pay and Incentive are non-negative floats; Overtime Hours is a non-negative integer.
- The program assumes that the user enters valid numeric input according to the problem statement.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read basic_pay, ot_hours, incentive/]
    B --> C[hra = 0.20 * basic_pay, da = 0.15 * basic_pay, ot_pay = ot_hours * 250]
    C --> D[gross_salary = basic_pay + hra + da + ot_pay + incentive, pf = 0.12 * basic_pay]
    D --> E{gross_salary >= 25000?}
    E -- Yes --> F[prof_tax = 200.0]
    E -- No --> G[prof_tax = 0.0]
    F --> H[total_deductions = pf + prof_tax, net_salary = gross_salary - total_deductions]
    G --> H
    H --> I[/Display gross_salary, total_deductions, net_salary/]
    I --> J([STOP])
```

### 5. Algorithm
1. Start.
2. Read `basic_pay`, `ot_hours`, and `incentive`.
3. Compute `hra = 0.20 * basic_pay`, `da = 0.15 * basic_pay`, and `ot_pay = ot_hours * 250.0`.
4. Compute `gross_salary = basic_pay + hra + da + ot_pay + incentive`.
5. Compute `pf = 0.12 * basic_pay`.
6. If `gross_salary >= 25000.0`, set `prof_tax = 200.0`; else set `prof_tax = 0.0`.
7. Compute `total_deductions = pf + prof_tax` and `net_salary = gross_salary - total_deductions`.
8. Display `gross_salary`, `total_deductions`, and `net_salary`.
9. Stop.

### 6. Pseudocode
```text
BEGIN
    READ basic_pay, ot_hours, incentive
    COMPUTE hra = 0.20 * basic_pay
    COMPUTE da = 0.15 * basic_pay
    COMPUTE ot_pay = ot_hours * 250.0
    COMPUTE gross_salary = basic_pay + hra + da + ot_pay + incentive
    COMPUTE pf = 0.12 * basic_pay
    IF gross_salary >= 25000.0 THEN
        SET prof_tax = 200.0
    ELSE
        SET prof_tax = 0.0
    END IF
    COMPUTE total_deductions = pf + prof_tax
    COMPUTE net_salary = gross_salary - total_deductions
    DISPLAY gross_salary, total_deductions, net_salary
END
```

### 7. Working Python Code
```python
# Problem 1: Employee Payroll and Deduction Analysis (Case Study #4)
basic_pay = float(input("Enter Basic Pay (Rs.): "))
ot_hours = int(input("Enter Overtime Hours: "))
incentive = float(input("Enter Performance Incentive (Rs.): "))

# Calculate Allowances and Gross Salary
hra = 0.20 * basic_pay
da = 0.15 * basic_pay
ot_pay = ot_hours * 250.0
gross_salary = basic_pay + hra + da + ot_pay + incentive

# Calculate Progressive Deductions
pf = 0.12 * basic_pay
if gross_salary >= 25000.0:
    prof_tax = 200.0
else:
    prof_tax = 0.0

total_deductions = pf + prof_tax
net_salary = gross_salary - total_deductions

print("--- MONTHLY SALARY STATEMENT ---")
print("Gross Salary     : Rs.", round(gross_salary, 2))
print("Total Deductions : Rs.", round(total_deductions, 2))
print("Net Salary       : Rs.", round(net_salary, 2))
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Normal) | Basic: `20000`, OT: `10`, Incentive: `1500` | Gross: `31000.0`, Ded: `2600.0`, Net: `28400.0` | Gross: `31000.0`, Ded: `2600.0`, Net: `28400.0` | PASS |
| TC-2 (Low Gross) | Basic: `15000`, OT: `0`, Incentive: `0` | Gross: `20250.0`, Ded: `1800.0`, Net: `18450.0` | Gross: `20250.0`, Ded: `1800.0`, Net: `18450.0` | PASS |
| TC-3 (Boundary) | Basic: `18000`, OT: `2`, Incentive: `200` | Gross: `25000.0`, Ded: `2360.0`, Net: `22640.0` | Gross: `25000.0`, Ded: `2360.0`, Net: `22640.0` | PASS |

### 9. Output Screenshot
```text
$ python3 problem1_payroll.py
Enter Basic Pay (Rs.): 20000
Enter Overtime Hours: 10
Enter Performance Incentive (Rs.): 1500
--- MONTHLY SALARY STATEMENT ---
Gross Salary     : Rs. 31000.0
Total Deductions : Rs. 2600.0
Net Salary       : Rs. 28400.0
```

### 10. Conclusion
The Employee Payroll and Deduction Analysis program was implemented using Python variables, arithmetic operators, and conditional tax rules, achieving all learning objectives.

---

## Problem 2: Hospital Billing and Patient Classification (Case Study #3)

### 1. Problem Statement
Process patient consultation fees, diagnostic charges, and treatment charges. Validate that no input is negative. Calculate the Total Raw Bill and apply a 20% senior citizen concession if patient age >= 60. Classify the patient based on Net Payable: `"Priority Insurance Track"` (>= Rs. 50,000), `"Standard Inpatient"` (Rs. 15,000 to < Rs. 50,000), or `"Outpatient Cash Track"` (< Rs. 15,000).

### 2. Objective
- To demonstrate multi-way branching using `if-elif-else` and input validation using logical `or`.

### 3. Assumptions
- Age is an integer; charges are floats. Negative inputs are rejected by validation.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read age, consult_fee, diag_fee, treat_fee/]
    B --> C{Any value < 0?}
    C -- Yes --> D[/Display Invalid Billing Constraint Error/]
    C -- No --> E[raw_bill = consult_fee + diag_fee + treat_fee]
    E --> F{age >= 60?}
    F -- Yes --> G[discount = 0.20 * raw_bill]
    F -- No --> H[discount = 0.0]
    G --> I[net_bill = raw_bill - discount]
    H --> I
    I --> J[Classify Track based on net_bill thresholds]
    J --> K[/Display raw_bill, discount, net_bill, category/]
    D --> L([STOP])
    K --> L
```

### 5. Algorithm
1. Start.
2. Read `age`, `consult_fee`, `diag_fee`, and `treat_fee`.
3. If any value is negative, print an error message and stop.
4. Compute `raw_bill = consult_fee + diag_fee + treat_fee`.
5. If `age >= 60`, set `discount = 0.20 * raw_bill`; else set `discount = 0.0`.
6. Compute `net_bill = raw_bill - discount`.
7. Classify `net_bill` into `"Priority Insurance Track"` (>= 50000), `"Standard Inpatient"` (>= 15000), or `"Outpatient Cash Track"` (< 15000).
8. Display billing details and classification.
9. Stop.

### 6. Pseudocode
```text
BEGIN
    READ age, consult_fee, diag_fee, treat_fee
    IF age < 0 OR consult_fee < 0 OR diag_fee < 0 OR treat_fee < 0 THEN
        DISPLAY "Error: Invalid billing constraint."
    ELSE
        COMPUTE raw_bill = consult_fee + diag_fee + treat_fee
        IF age >= 60 THEN
            COMPUTE discount = 0.20 * raw_bill
        ELSE
            SET discount = 0.0
        END IF
        COMPUTE net_bill = raw_bill - discount
        IF net_bill >= 50000.0 THEN
            SET category = "Priority Insurance Track"
        ELSE IF net_bill >= 15000.0 THEN
            SET category = "Standard Inpatient"
        ELSE
            SET category = "Outpatient Cash Track"
        END IF
        DISPLAY raw_bill, discount, net_bill, category
    END IF
END
```

### 7. Working Python Code
```python
# Problem 2: Hospital Billing and Patient Classification (Case Study #3)
age = int(input("Enter Patient Age: "))
consult_fee = float(input("Enter Consultation Charges (Rs.): "))
diag_fee = float(input("Enter Diagnostic Charges (Rs.): "))
treat_fee = float(input("Enter Treatment Charges (Rs.): "))

if age < 0 or consult_fee < 0 or diag_fee < 0 or treat_fee < 0:
    print("Error: Invalid billing constraint (Negative values not allowed).")
else:
    raw_bill = consult_fee + diag_fee + treat_fee
    if age >= 60:
        discount = 0.20 * raw_bill
    else:
        discount = 0.0

    net_bill = raw_bill - discount

    if net_bill >= 50000.0:
        category = "Priority Insurance Track"
    elif net_bill >= 15000.0:
        category = "Standard Inpatient"
    else:
        category = "Outpatient Cash Track"

    print("--- HOSPITAL BILLING SUMMARY ---")
    print("Raw Bill Amount : Rs.", round(raw_bill, 2))
    print("Concession      : Rs.", round(discount, 2))
    print("Net Payable     : Rs.", round(net_bill, 2))
    print("Classification  :", category)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Senior) | Age: `65`, Fees: `1000, 4000, 20000` | Net: `20000.0`, `Standard Inpatient` | Net: `20000.0`, `Standard Inpatient` | PASS |
| TC-2 (High Bill) | Age: `40`, Fees: `2000, 8000, 45000` | Net: `55000.0`, `Priority Insurance Track` | Net: `55000.0`, `Priority Insurance Track` | PASS |
| TC-3 (Invalid) | Age: `30`, Fees: `-500, 1000, 2000` | `Error: Invalid billing constraint...` | `Error: Invalid billing constraint...` | PASS |

### 9. Output Screenshot
```text
$ python3 problem2_hospital.py
Enter Patient Age: 65
Enter Consultation Charges (Rs.): 1000
Enter Diagnostic Charges (Rs.): 4000
Enter Treatment Charges (Rs.): 20000
--- HOSPITAL BILLING SUMMARY ---
Raw Bill Amount : Rs. 25000.0
Concession      : Rs. 5000.0
Net Payable     : Rs. 20000.0
Classification  : Standard Inpatient
```

### 10. Conclusion
The Hospital Billing program was implemented with input constraint checks, senior concessions, and multi-tier patient classification.

---

## Problem 3: Progressive Electricity Billing & Slab Analysis (Case Study #2)

### 1. Problem Statement
Calculate a household's electricity bill using progressive slabs: 0–100 units @ Rs. 3/unit, 101–300 units @ Rs. 5/unit, and >300 units @ Rs. 8/unit. Add Rs. 75 fixed charge. Apply a Rs. 50 rebate if units <= 100, or a 10% energy surcharge if units > 400. Compare against the previous month's bill and flag `"UNUSUAL INCREASE ALERT (>25%)"` if the current bill exceeds the previous bill by more than 25%.

### 2. Objective
- To implement piecewise progressive slab arithmetic using nested `if-elif-else` structures.

### 3. Assumptions
- Units consumed and previous bill amount are positive floating-point numbers.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read units, prev_bill/]
    B --> C[Calculate progressive slab energy_charge]
    C --> D[Apply Fixed Rs. 75, Rs. 50 Rebate if <=100, or 10% Surcharge if >400]
    D --> E{curr_bill > 1.25 * prev_bill?}
    E -- Yes --> F[trend = UNUSUAL INCREASE ALERT]
    E -- No --> G[trend = NORMAL CONSUMPTION TREND]
    F --> H[/Display energy_charge, curr_bill, trend/]
    G --> H
    H --> I([STOP])
```

### 5. Algorithm
1. Start.
2. Read `units` and `prev_bill`.
3. Compute `energy_charge` across slabs (0–100 @ 3.0, 101–300 @ 5.0, >300 @ 8.0).
4. Set `fixed_charge = 75.0`, `rebate = 50.0` (if `units <= 100`), and `surcharge = 0.10 * energy_charge` (if `units > 400`).
5. Compute `curr_bill = energy_charge + fixed_charge + surcharge - rebate`.
6. If `curr_bill > 1.25 * prev_bill`, flag unusual increase; else report normal trend.
7. Display results.
8. Stop.

### 6. Pseudocode
```text
BEGIN
    READ units, prev_bill
    IF units <= 100 THEN
        COMPUTE energy = units * 3.0
    ELSE IF units <= 300 THEN
        COMPUTE energy = (100 * 3.0) + ((units - 100) * 5.0)
    ELSE
        COMPUTE energy = (100 * 3.0) + (200 * 5.0) + ((units - 300) * 8.0)
    END IF
    SET fixed = 75.0, surcharge = 0.0, rebate = 0.0
    IF units <= 100 THEN SET rebate = 50.0
    ELSE IF units > 400 THEN COMPUTE surcharge = 0.10 * energy END IF
    COMPUTE curr_bill = energy + fixed + surcharge - rebate
    IF curr_bill > 1.25 * prev_bill THEN
        SET trend = "UNUSUAL INCREASE ALERT (>25%)"
    ELSE
        SET trend = "NORMAL CONSUMPTION TREND"
    END IF
    DISPLAY energy, curr_bill, trend
END
```

### 7. Working Python Code
```python
# Problem 3: Progressive Electricity Billing (Case Study #2)
units = float(input("Enter Current Month Units Consumed: "))
prev_bill = float(input("Enter Previous Month Bill (Rs.): "))

if units <= 100:
    energy_charge = units * 3.0
elif units <= 300:
    energy_charge = (100 * 3.0) + ((units - 100) * 5.0)
else:
    energy_charge = (100 * 3.0) + (200 * 5.0) + ((units - 300) * 8.0)

fixed_charge = 75.0
surcharge = 0.0
rebate = 0.0

if units <= 100:
    rebate = 50.0
elif units > 400:
    surcharge = 0.10 * energy_charge

curr_bill = energy_charge + fixed_charge + surcharge - rebate

if curr_bill > (1.25 * prev_bill):
    trend = "UNUSUAL INCREASE ALERT (>25%)"
else:
    trend = "NORMAL CONSUMPTION TREND"

print("--- ELECTRICITY BILL STATEMENT ---")
print("Energy Charges : Rs.", round(energy_charge, 2))
print("Current Bill   : Rs.", round(curr_bill, 2))
print("Billing Trend  :", trend)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Rebate) | Units: `80`, Prev: `250` | Energy: `240.0`, Bill: `265.0`, `NORMAL CONSUMPTION TREND` | Energy: `240.0`, Bill: `265.0`, `NORMAL CONSUMPTION TREND` | PASS |
| TC-2 (Slab 2) | Units: `250`, Prev: `1000` | Energy: `1050.0`, Bill: `1125.0`, `NORMAL CONSUMPTION TREND` | Energy: `1050.0`, Bill: `1125.0`, `NORMAL CONSUMPTION TREND` | PASS |
| TC-3 (Surcharge) | Units: `450`, Prev: `2000` | Energy: `2500.0`, Bill: `2825.0`, `UNUSUAL INCREASE ALERT (>25%)` | Energy: `2500.0`, Bill: `2825.0`, `UNUSUAL INCREASE ALERT (>25%)` | PASS |

### 9. Output Screenshot
```text
$ python3 problem3_electricity.py
Enter Current Month Units Consumed: 450
Enter Previous Month Bill (Rs.): 2000
--- ELECTRICITY BILL STATEMENT ---
Energy Charges : Rs. 2500.0
Current Bill   : Rs. 2825.0
Billing Trend  : UNUSUAL INCREASE ALERT (>25%)
```

### 10. Conclusion
The Progressive Electricity Billing system was implemented and verified for all consumption slabs, rebates, surcharges, and trend comparisons.

---

## Problem 4: Attendance Recovery Computation (Case Study #12)

### 1. Problem Statement
Calculate a student's current attendance percentage from classes held and classes attended, and use a `while` loop to determine the minimum consecutive future classes required to reach a target eligibility threshold percentage.

### 2. Objective
- To apply condition-controlled `while` loops for iterative convergence problems.

### 3. Assumptions
- `held > 0`, `0 <= attended <= held`, and `0 < target < 100`.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read held, attended, target/]
    B --> C[curr_pct = attended / held * 100, extra = 0]
    C --> D{"((attended + extra) / (held + extra)) * 100 < target?"}
    D -- Yes --> E[extra = extra + 1]
    E --> D
    D -- No --> F[new_pct = ((attended + extra) / (held + extra)) * 100]
    F --> G[/Display curr_pct, extra, new_pct/]
    G --> H([STOP])
```

### 5. Algorithm
1. Start.
2. Read `held`, `attended`, and `target`.
3. Compute `curr_pct = (attended / held) * 100.0` and set `extra = 0`.
4. While `((attended + extra) / (held + extra)) * 100.0 < target`, increment `extra = extra + 1`.
5. Compute `new_pct` and display `curr_pct`, `extra`, and `new_pct`.
6. Stop.

### 6. Pseudocode
```text
BEGIN
    READ held, attended, target
    COMPUTE curr_pct = (attended / held) * 100.0
    SET extra = 0
    WHILE ((attended + extra) / (held + extra)) * 100.0 < target DO
        SET extra = extra + 1
    END WHILE
    COMPUTE new_pct = ((attended + extra) / (held + extra)) * 100.0
    DISPLAY curr_pct, extra, new_pct
END
```

### 7. Working Python Code
```python
# Problem 4: Attendance Recovery Computation (Case Study #12)
held = int(input("Enter Total Classes Held: "))
attended = int(input("Enter Classes Attended: "))
target = float(input("Enter Target Attendance %: "))

curr_pct = (attended / held) * 100.0
extra = 0

while ((attended + extra) / (held + extra)) * 100.0 < target:
    extra = extra + 1

new_pct = ((attended + extra) / (held + extra)) * 100.0

print("--- ATTENDANCE RECOVERY REPORT ---")
print("Current Attendance       :", round(curr_pct, 2), "%")
print("Consecutive Classes Req. :", extra)
print("Post-Recovery Attendance :", round(new_pct, 2), "%")
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Deficit) | Held: `40`, Attended: `24`, Target: `75` | Current: `60.0 %`, Req: `24`, Post: `75.0 %` | Current: `60.0 %`, Req: `24`, Post: `75.0 %` | PASS |
| TC-2 (Eligible) | Held: `50`, Attended: `40`, Target: `75` | Current: `80.0 %`, Req: `0`, Post: `80.0 %` | Current: `80.0 %`, Req: `0`, Post: `80.0 %` | PASS |
| TC-3 (Boundary) | Held: `30`, Attended: `20`, Target: `75` | Current: `66.67 %`, Req: `10`, Post: `75.0 %` | Current: `66.67 %`, Req: `10`, Post: `75.0 %` | PASS |

### 9. Output Screenshot
```text
$ python3 problem4_attendance.py
Enter Total Classes Held: 40
Enter Classes Attended: 24
Enter Target Attendance %: 75
--- ATTENDANCE RECOVERY REPORT ---
Current Attendance       : 60.0 %
Consecutive Classes Req. : 24
Post-Recovery Attendance : 75.0 %
```

### 10. Conclusion
The Attendance Recovery program was implemented using a `while` loop to simulate consecutive class attendance until the eligibility threshold is reached.

---

## Problem 5: Advanced Symmetric Numeric Pattern Generator (Case Study #27)

### 1. Problem Statement
Produce a centered symmetric palindromic numeric pyramid pattern based on user-specified dimension `N` (`1 <= N <= 9`), with validation for invalid dimensions.

### 2. Objective
- To master nested `for` loops for multi-column symmetric pattern generation.

### 3. Assumptions
- Dimension `N` is an integer validated to be between 1 and 9 inclusive.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read dimension n/]
    B --> C{1 <= n <= 9?}
    C -- No --> D[/Display Invalid Dimension Error/]
    C -- Yes --> E[For row i = 1 to n]
    E --> F[Print n-i leading spaces, ascending 1..i, descending i-1..1]
    F --> E
    E --> G([STOP])
    D --> G
```

### 5. Algorithm
1. Start.
2. Read `n`. If `n < 1` or `n > 9`, display error and stop.
3. For `i` from `1` to `n`: print `n - i` double spaces, print numbers `1` to `i`, print numbers `i - 1` down to `1`, and print a newline.
4. Stop.

### 6. Pseudocode
```text
BEGIN
    READ n
    IF n < 1 OR n > 9 THEN
        DISPLAY "Error: Invalid dimension."
    ELSE
        FOR i FROM 1 TO n DO
            PRINT (n - i) double spaces
            FOR j FROM 1 TO i DO PRINT j END FOR
            FOR j FROM i - 1 DOWNTO 1 DO PRINT j END FOR
            PRINT NEWLINE
        END FOR
    END IF
END
```

### 7. Working Python Code
```python
# Problem 5: Advanced Numeric Pattern Generator (Case Study #27)
n = int(input("Enter Pyramid Dimension N (1-9): "))

if n < 1 or n > 9:
    print("Error: Invalid dimension! Please enter N between 1 and 9.")
else:
    print("--- SYMMETRIC NUMERIC PATTERN ---")
    for i in range(1, n + 1):
        for s in range(n - i):
            print("  ", end="")
        for j in range(1, i + 1):
            print(j, end=" ")
        for j in range(i - 1, 0, -1):
            print(j, end=" ")
        print()
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Normal) | `N = 4` | 4-row symmetric pyramid ending with `1 2 3 4 3 2 1` | 4-row symmetric pyramid ending with `1 2 3 4 3 2 1` | PASS |
| TC-2 (Boundary) | `N = 1` | Single row `1` | Single row `1` | PASS |
| TC-3 (Invalid) | `N = 0` | `Error: Invalid dimension!...` | `Error: Invalid dimension!...` | PASS |

### 9. Output Screenshot
```text
$ python3 problem5_pattern.py
Enter Pyramid Dimension N (1-9): 4
--- SYMMETRIC NUMERIC PATTERN ---
      1 
    1 2 1 
  1 2 3 2 1 
1 2 3 4 3 2 1 
```

### 10. Conclusion
The Symmetric Numeric Pattern Generator was implemented using nested `for` loops and input range validation.

---

## Problem 6: Campus Registration Identifier Analyzer (Case Study #33)

### 1. Problem Statement
Validate an 8-character student registration identifier (`YYBBBNNN`), extract the admission year (`YY`), branch code (`BBB` in `CSE`, `ECE`, `MEC`), and 3-digit roll serial (`NNN != 000`), and classify the student record.

### 2. Objective
- To demonstrate string slicing, `.isdigit()`, and structural validation rules.

### 3. Assumptions
- Input is a string stripped of surrounding whitespace.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read reg_id/]
    B --> C{len == 8 and valid slices?}
    C -- No --> D[/Display INVALID ID Status/]
    C -- Yes --> E[Map Branch Code & Extract Year 20+YY and Serial NNN]
    E --> F[/Display Valid Classification Report/]
    D --> G([STOP])
    F --> G
```

### 5. Algorithm
1. Start.
2. Read `reg_id`. Check `len(reg_id) == 8`.
3. Slice `yy = reg_id[0:2]`, `bbb = reg_id[2:5]`, `nnn = reg_id[5:8]`.
4. Verify `yy.isdigit()`, `bbb` in `("CSE", "ECE", "MEC")`, and `nnn.isdigit()` with `nnn != "000"`.
5. Display extracted details if valid; otherwise display error.
6. Stop.

### 6. Pseudocode
```text
BEGIN
    READ reg_id
    IF LENGTH(reg_id) != 8 THEN
        DISPLAY "INVALID ID"
    ELSE
        SET yy = reg_id[0:2], bbb = reg_id[2:5], nnn = reg_id[5:8]
        IF IS_DIGIT(yy) AND bbb IN ("CSE","ECE","MEC") AND IS_DIGIT(nnn) AND nnn != "000" THEN
            DISPLAY "VALID", "20" + yy, bbb, nnn
        ELSE
            DISPLAY "INVALID ID"
        END IF
    END IF
END
```

### 7. Working Python Code
```python
# Problem 6: Campus Registration Identifier Analyzer (Case Study #33)
reg_id = input("Enter 8-Character Registration ID (YYBBBNNN): ").strip()

if len(reg_id) != 8:
    print("Status : INVALID ID (Must be exactly 8 characters)")
else:
    yy = reg_id[0:2]
    bbb = reg_id[2:5]
    nnn = reg_id[5:8]

    valid_branch = (bbb == "CSE" or bbb == "ECE" or bbb == "MEC")

    if yy.isdigit() and valid_branch and nnn.isdigit() and nnn != "000":
        if bbb == "CSE":
            dept = "Computer Science & Engineering"
        elif bbb == "ECE":
            dept = "Electronics & Communication Engineering"
        else:
            dept = "Mechanical Engineering"

        print("--- REGISTRATION ID ANALYSIS ---")
        print("Status         : VALID")
        print("Admission Year : 20" + yy)
        print("Branch         :", bbb, "-", dept)
        print("Roll Serial    :", nnn)
    else:
        print("Status : INVALID ID (Failed year, branch, or serial format rules)")
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Valid) | `26CSE484` | `VALID`, Year `2026`, `CSE`, Serial `484` | `VALID`, Year `2026`, `CSE`, Serial `484` | PASS |
| TC-2 (Bad Branch) | `26CIV102` | `Status : INVALID ID...` | `Status : INVALID ID...` | PASS |
| TC-3 (Short ID) | `26CSE48` | `Status : INVALID ID (Must be exactly 8 characters)` | `Status : INVALID ID (Must be exactly 8 characters)` | PASS |

### 9. Output Screenshot
```text
$ python3 problem6_reg_analyzer.py
Enter 8-Character Registration ID (YYBBBNNN): 26CSE484
--- REGISTRATION ID ANALYSIS ---
Status         : VALID
Admission Year : 2026
Branch         : CSE - Computer Science & Engineering
Roll Serial    : 484
```

### 10. Conclusion
The Campus Registration Identifier Analyzer was implemented using string slicing and character verification methods.

---

## Problem 7: Text Compression Using Character Runs (Case Study #35)

### 1. Problem Statement
Encode a string by grouping consecutive repeated characters into character-count runs and compare original and encoded lengths to determine whether compression is beneficial.

### 2. Objective
- To practice index-based string traversal and run-length encoding logic.

### 3. Assumptions
- Input is a non-empty string; case sensitivity is maintained.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read text/]
    B --> C[encoded = '', count = 1]
    C --> D[Loop i from 1 to len-1: count consecutive matching chars & append runs]
    D --> E[Append final character run to encoded]
    E --> F{len(encoded) < len(text)?}
    F -- Yes --> G[Status = BENEFICIAL]
    F -- No --> H[Status = NOT BENEFICIAL]
    G --> I[/Display text, encoded, lengths, Status/]
    H --> I
    I --> J([STOP])
```

### 5. Algorithm
1. Start.
2. Read `text`. Initialize `encoded = ""` and `count = 1`.
3. Loop `i` from `1` to `len(text) - 1`: if `text[i] == text[i-1]`, increment `count`; else append `text[i-1] + str(count)` to `encoded` and reset `count = 1`.
4. Append last character run.
5. Compare `len(encoded) < len(text)` and display compression report.
6. Stop.

### 6. Pseudocode
```text
BEGIN
    READ text
    SET encoded = "", count = 1
    FOR i FROM 1 TO LENGTH(text) - 1 DO
        IF text[i] == text[i - 1] THEN
            SET count = count + 1
        ELSE
            SET encoded = encoded + text[i - 1] + TO_STRING(count)
            SET count = 1
        END IF
    END FOR
    SET encoded = encoded + text[LENGTH(text) - 1] + TO_STRING(count)
    DISPLAY text, encoded, LENGTH(encoded) < LENGTH(text)
END
```

### 7. Working Python Code
```python
# Problem 7: Text Compression Using Character Runs (Case Study #35)
text = input("Enter String to Compress: ").strip()

if len(text) == 0:
    print("Error: Empty string entered.")
else:
    encoded = ""
    count = 1

    for i in range(1, len(text)):
        if text[i] == text[i - 1]:
            count = count + 1
        else:
            encoded = encoded + text[i - 1] + str(count)
            count = 1

    encoded = encoded + text[len(text) - 1] + str(count)

    orig_len = len(text)
    enc_len = len(encoded)

    if enc_len < orig_len:
        benefit = "BENEFICIAL (Compressed size is smaller)"
    else:
        benefit = "NOT BENEFICIAL (Encoded size >= Original size)"

    print("--- RUN-LENGTH COMPRESSION REPORT ---")
    print("Original String :", text, "(Length:", orig_len, ")")
    print("Encoded String  :", encoded, "(Length:", enc_len, ")")
    print("Evaluation      :", benefit)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Beneficial) | `AAAAABBBBCCCC` | `A5B4C4` (6 vs 13), `BENEFICIAL` | `A5B4C4` (6 vs 13), `BENEFICIAL` | PASS |
| TC-2 (Not Beneficial) | `ABCD` | `A1B1C1D1` (8 vs 4), `NOT BENEFICIAL` | `A1B1C1D1` (8 vs 4), `NOT BENEFICIAL` | PASS |
| TC-3 (Equal Length) | `AABBCC` | `A2B2C2` (6 vs 6), `NOT BENEFICIAL` | `A2B2C2` (6 vs 6), `NOT BENEFICIAL` | PASS |

### 9. Output Screenshot
```text
$ python3 problem7_compression.py
Enter String to Compress: AAAAABBBBCCCC
--- RUN-LENGTH COMPRESSION REPORT ---
Original String : AAAAABBBBCCCC (Length: 13 )
Encoded String  : A5B4C4 (Length: 6 )
Evaluation      : BENEFICIAL (Compressed size is smaller)
```

### 10. Conclusion
The Run-Length Text Compression program was implemented and verified across beneficial and non-beneficial test cases.

---

## Problem 8: Repeated Transaction & Threshold Detection (Case Study #28)

### 1. Problem Statement
Process a sequence of transaction IDs and amounts using lists, detect duplicate transaction IDs, flag transactions exceeding Rs. 50,000, and output a consolidated list of suspicious entries.

### 2. Objective
- To perform duplicate detection and threshold filtering using 1D lists and the `in` membership operator.

### 3. Assumptions
- Transaction count `N > 0`; amounts are floats.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read N transactions/]
    B --> C[Initialize seen_ids, dup_ids, high_val_ids, suspicious = empty lists]
    C --> D[Loop i = 1 to N: Read tx_id, amount]
    D --> E[Check if tx_id in seen_ids and if amount > 50000; update lists]
    E --> F[/Display dup_ids, high_val_ids, suspicious/]
    F --> G([STOP])
```

### 5. Algorithm
1. Start.
2. Read `n` and initialize `seen_ids`, `dup_ids`, `high_val_ids`, and `suspicious` as empty lists.
3. Loop `n` times: read `tx_id` and `amount`.
4. If `tx_id in seen_ids`, add to `dup_ids` and `suspicious`; else add to `seen_ids`.
5. If `amount > 50000.0`, add to `high_val_ids` and `suspicious`.
6. Display all audit lists.
7. Stop.

### 6. Pseudocode
```text
BEGIN
    READ n
    SET seen_ids = [], dup_ids = [], high_val_ids = [], suspicious = []
    FOR i FROM 1 TO n DO
        READ tx_id, amount
        IF tx_id IN seen_ids THEN
            IF tx_id NOT IN dup_ids THEN APPEND tx_id TO dup_ids END IF
            IF tx_id NOT IN suspicious THEN APPEND tx_id TO suspicious END IF
        ELSE
            APPEND tx_id TO seen_ids
        END IF
        IF amount > 50000.0 THEN
            APPEND tx_id TO high_val_ids
            IF tx_id NOT IN suspicious THEN APPEND tx_id TO suspicious END IF
        END IF
    END FOR
    DISPLAY dup_ids, high_val_ids, suspicious
END
```

### 7. Working Python Code
```python
# Problem 8: Repeated Transaction Detection (Case Study #28)
n = int(input("Enter Number of Transactions: "))

seen_ids = []
dup_ids = []
high_val_ids = []
suspicious = []

for i in range(n):
    tx_id = input("Enter Transaction ID: ").strip()
    amount = float(input("Enter Amount (Rs.): "))

    if tx_id in seen_ids:
        if tx_id not in dup_ids:
            dup_ids.append(tx_id)
        if tx_id not in suspicious:
            suspicious.append(tx_id)
    else:
        seen_ids.append(tx_id)

    if amount > 50000.0:
        high_val_ids.append(tx_id)
        if tx_id not in suspicious:
            suspicious.append(tx_id)

print("--- TRANSACTION AUDIT SUMMARY ---")
print("Duplicate IDs       :", dup_ids)
print("Threshold (>50k) IDs:", high_val_ids)
print("Suspicious Entries  :", suspicious)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Mixed) | `N=4`: `(TX101,12000), (TX102,65000), (TX101,12000), (TX103,4500)` | Dup: `['TX101']`, High: `['TX102']`, Susp: `['TX102', 'TX101']` | Dup: `['TX101']`, High: `['TX102']`, Susp: `['TX102', 'TX101']` | PASS |
| TC-2 (Clean) | `N=2`: `(TX201,5000), (TX202,15000)` | Dup: `[]`, High: `[]`, Susp: `[]` | Dup: `[]`, High: `[]`, Susp: `[]` | PASS |
| TC-3 (Both) | `N=2`: `(TX999,75000), (TX999,75000)` | Dup: `['TX999']`, High: `['TX999', 'TX999']`, Susp: `['TX999']` | Dup: `['TX999']`, High: `['TX999', 'TX999']`, Susp: `['TX999']` | PASS |

### 9. Output Screenshot
```text
$ python3 problem8_transactions.py
Enter Number of Transactions: 4
Enter Transaction ID: TX101
Enter Amount (Rs.): 12000
Enter Transaction ID: TX102
Enter Amount (Rs.): 65000
Enter Transaction ID: TX101
Enter Amount (Rs.): 12000
Enter Transaction ID: TX103
Enter Amount (Rs.): 4500
--- TRANSACTION AUDIT SUMMARY ---
Duplicate IDs       : ['TX101']
Threshold (>50k) IDs: ['TX102']
Suspicious Entries  : ['TX102', 'TX101']
```

### 10. Conclusion
The Repeated Transaction Detection program was implemented using 1D lists and linear membership scanning.

---

## Problem 9: Student Marks Matrix Analysis (Case Study #42)

### 1. Problem Statement
Analyse a 2D nested list matrix of student marks across subjects, calculate row-wise student totals/averages, identify the top performer, and detect subjects with a class average below 50.0.

### 2. Objective
- To construct and traverse 2D nested lists (`matrix[r][c]`) across both rows and columns.

### 3. Assumptions
- `rows > 0`, `cols > 0`, and marks are floats in `0..100`.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read rows, cols and populate 2D matrix/]
    B --> C[Row Loop: compute each student total & avg, track max_total topper]
    C --> D[Col Loop: compute each subject average & flag subjects < 50.0]
    D --> E[/Display Student Totals, Topper, and Weak Subjects/]
    E --> F([STOP])
```

### 5. Algorithm
1. Start.
2. Read `rows` and `cols` and populate the 2D nested list `matrix`.
3. Traverse rows to compute each student's total and average and identify the top scorer.
4. Traverse columns to compute each subject's mean and append subjects with average `< 50.0` to `weak_subjects`.
5. Display all results.
6. Stop.

### 6. Pseudocode
```text
BEGIN
    READ rows, cols
    POPULATE matrix[rows][cols]
    SET max_total = -1, topper = 1
    FOR r FROM 0 TO rows - 1 DO
        COMPUTE row_total = SUM(matrix[r]), row_avg = row_total / cols
        IF row_total > max_total THEN SET max_total = row_total, topper = r + 1 END IF
    END FOR
    SET weak_subjects = []
    FOR c FROM 0 TO cols - 1 DO
        COMPUTE col_avg = SUM(matrix[0..rows-1][c]) / rows
        IF col_avg < 50.0 THEN APPEND (c + 1) TO weak_subjects END IF
    END FOR
    DISPLAY topper, weak_subjects
END
```

### 7. Working Python Code
```python
# Problem 9: Student Marks Matrix Analysis (Case Study #42)
rows = int(input("Enter Number of Students: "))
cols = int(input("Enter Number of Subjects: "))

matrix = []
for r in range(rows):
    row_marks = []
    for c in range(cols):
        m = float(input("Student " + str(r + 1) + " Subject " + str(c + 1) + " Mark: "))
        row_marks.append(m)
    matrix.append(row_marks)

print("--- STUDENT MARKS MATRIX REPORT ---")
max_total = -1.0
topper = 1

for r in range(rows):
    row_total = 0.0
    for c in range(cols):
        row_total = row_total + matrix[r][c]
    row_avg = row_total / cols
    print("Student", r + 1, "-> Total:", round(row_total, 2), "| Avg:", round(row_avg, 2))
    if row_total > max_total:
        max_total = row_total
        topper = r + 1

weak_subjects = []
for c in range(cols):
    col_sum = 0.0
    for r in range(rows):
        col_sum = col_sum + matrix[r][c]
    col_avg = col_sum / rows
    if col_avg < 50.0:
        weak_subjects.append(c + 1)

print("Top Performer  : Student", topper, "(Total:", round(max_total, 2), ")")
print("Weak Subjects  :", weak_subjects)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (2x3) | `R=2, C=3`: `[80,40,90]`, `[90,50,85]` | Topper: `Student 2` (`225.0`), Weak: `[2]` | Topper: `Student 2` (`225.0`), Weak: `[2]` | PASS |
| TC-2 (All High) | `R=2, C=2`: `[75,85]`, `[80,70]` | Topper: `Student 1` (`160.0`), Weak: `[]` | Topper: `Student 1` (`160.0`), Weak: `[]` | PASS |
| TC-3 (Single) | `R=1, C=2`: `[45,95]` | Topper: `Student 1` (`140.0`), Weak: `[1]` | Topper: `Student 1` (`140.0`), Weak: `[1]` | PASS |

### 9. Output Screenshot
```text
$ python3 problem9_matrix.py
Enter Number of Students: 2
Enter Number of Subjects: 3
Student 1 Subject 1 Mark: 80
Student 1 Subject 2 Mark: 40
Student 1 Subject 3 Mark: 90
Student 2 Subject 1 Mark: 90
Student 2 Subject 2 Mark: 50
Student 2 Subject 3 Mark: 85
--- STUDENT MARKS MATRIX REPORT ---
Student 1 -> Total: 210.0 | Avg: 70.0
Student 2 -> Total: 225.0 | Avg: 75.0
Top Performer  : Student 2 (Total: 225.0 )
Weak Subjects  : [2]
```

### 10. Conclusion
The Student Marks Matrix Analysis program was implemented using 2D nested lists to compute row-wise and column-wise academic metrics.

---

## Problem 10: Tuple-Based Product Catalogue Audit (Case Study #49)

### 1. Problem Statement
Store product identifiers, prices, and stock quantities as immutable tuples inside a catalogue tuple. Using **tuple unpacking**, detect invalid records (`price <= 0` or `qty < 0`), compute total inventory value, and flag valid items requiring replenishment (`qty < 10`).

### 2. Objective
- To demonstrate tuple creation, concatenation (`+`), and tuple unpacking (`for pid, price, qty in catalogue:`).

### 3. Assumptions
- `N > 0`; product IDs are strings, prices are floats, quantities are integers.

### 4. Flowchart
```mermaid
flowchart TD
    A([START]) --> B[/Read N products and pack into catalogue tuple/]
    B --> C[Unpack each record: for pid, price, qty in catalogue]
    C --> D{price <= 0 or qty < 0?}
    D -- Yes --> E[Add pid to invalid_records tuple]
    D -- No --> F[total_value += price * qty; if qty < 10 add pid to replenish_items]
    E --> G[/Display total_value, invalid_records, replenish_items/]
    F --> G
    G --> H([STOP])
```

### 5. Algorithm
1. Start.
2. Read `n` and build nested tuple `catalogue` by concatenating `(pid, price, qty)` tuples.
3. Traverse `catalogue` with tuple unpacking `for pid, price, qty in catalogue:`.
4. If `price <= 0` or `qty < 0`, add `pid` to `invalid_records`; else add `price * qty` to `total_value` and if `qty < 10`, add `pid` to `replenish_items`.
5. Display audit results.
6. Stop.

### 6. Pseudocode
```text
BEGIN
    READ n
    SET catalogue = ()
    FOR i FROM 1 TO n DO
        READ pid, price, qty
        SET catalogue = catalogue + ((pid, price, qty),)
    END FOR
    SET total_value = 0.0, invalid_records = (), replenish_items = ()
    FOR EACH (pid, price, qty) IN catalogue DO
        IF price <= 0.0 OR qty < 0 THEN
            SET invalid_records = invalid_records + (pid,)
        ELSE
            COMPUTE total_value = total_value + (price * qty)
            IF qty < 10 THEN SET replenish_items = replenish_items + (pid,) END IF
        END IF
    END FOR
    DISPLAY total_value, invalid_records, replenish_items
END
```

### 7. Working Python Code
```python
# Problem 10: Tuple-Based Product Catalogue Audit (Case Study #49)
n = int(input("Enter Number of Products: "))

catalogue = ()
for i in range(n):
    pid = input("Enter Product ID: ").strip()
    price = float(input("Enter Unit Price (Rs.): "))
    qty = int(input("Enter Stock Quantity: "))
    record = (pid, price, qty)
    catalogue = catalogue + (record,)

total_value = 0.0
invalid_records = ()
replenish_items = ()

# Audit using Tuple Unpacking
for pid, price, qty in catalogue:
    if price <= 0.0 or qty < 0:
        invalid_records = invalid_records + (pid,)
    else:
        total_value = total_value + (price * qty)
        if qty < 10:
            replenish_items = replenish_items + (pid,)

print("--- PRODUCT CATALOGUE AUDIT REPORT ---")
print("Total Inventory Value : Rs.", round(total_value, 2))
print("Invalid Record IDs    :", invalid_records)
print("Replenish (<10) IDs   :", replenish_items)
```

### 8. Test Cases
| Test Case | Input | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :---: |
| TC-1 (Mixed) | `N=3`: `(P101,500,20), (P102,1200,5), (P103,-50,12)` | Value: `16000.0`, Invalid: `('P103',)`, Restock: `('P102',)` | Value: `16000.0`, Invalid: `('P103',)`, Restock: `('P102',)` | PASS |
| TC-2 (Valid) | `N=2`: `(P201,100,15), (P202,200,10)` | Value: `3500.0`, Invalid: `()`, Restock: `()` | Value: `3500.0`, Invalid: `()`, Restock: `()` | PASS |
| TC-3 (Invalid) | `N=1`: `(P301,250,-3)` | Value: `0.0`, Invalid: `('P301',)`, Restock: `()` | Value: `0.0`, Invalid: `('P301',)`, Restock: `()` | PASS |

### 9. Output Screenshot
```text
$ python3 problem10_tuples.py
Enter Number of Products: 3
Enter Product ID: P101
Enter Unit Price (Rs.): 500
Enter Stock Quantity: 20
Enter Product ID: P102
Enter Unit Price (Rs.): 1200
Enter Stock Quantity: 5
Enter Product ID: P103
Enter Unit Price (Rs.): -50
Enter Stock Quantity: 12
--- PRODUCT CATALOGUE AUDIT REPORT ---
Total Inventory Value : Rs. 16000.0
Invalid Record IDs    : ('P103',)
Replenish (<10) IDs   : ('P102',)
```

### 10. Conclusion
The Tuple-Based Product Catalogue Audit program was implemented using nested tuples, tuple concatenation, and tuple unpacking.