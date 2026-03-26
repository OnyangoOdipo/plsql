# PL/SQL — Practice Programs

> **Name:** `Shadrack Onyango Odipo`
> **Adm. No.:** `CS/MG/2466/09/21`
> 1. Assignment operator (`:=`)
> 2. `DEFAULT` keyword
> 3. Substitution variables (`&`)
> 4. `SELECT INTO`
> 5. Operator precedence
> 6. Comments (single-line `--` and multi-line `/* */`)

---

## Setup

```sql
SET SERVEROUTPUT ON;
```

---

## Table of Contents

| # | Program | Topics |
|---|---------|--------|
| 1 | [Sum of Two Numbers](#1-sum-of-two-numbers) | Assignment operator (`:=`) |
| 2 | [Sum of Three Numbers](#2-sum-of-three-numbers) | `DEFAULT` keyword |
| 3 | [Circle Calculations](#3-circle-calculations) | Substitution variables, `CONSTANT` |
| 4 | [Employee Lookup — Hardcoded ID](#4-employee-lookup--hardcoded-id) | `SELECT INTO`, `DEFAULT` |
| 5 | [Employee Lookup — User Input](#5-employee-lookup--user-input) | Substitution variables, `SELECT INTO`, exceptions |
| 6 | [Operator Precedence](#6-operator-precedence) | BODMAS/PEMDAS, `:=` and `DEFAULT` |
| 7 | [User Input Expressions](#7-user-input-expressions) | Power operator (`**`), precedence |
| 8 | [Print Numbers 1–10](#8-print-numbers-110-ascending--descending) | `LOOP`, `FOR LOOP`, `WHILE LOOP` |
| 9 | [Print Multiples of 5](#9-print-multiples-of-5-between-0-and-50) | `LOOP`, `FOR LOOP`, `WHILE LOOP` |
| 10 | [Print Welcome Message Five Times](#10-print-a-welcome-message-five-times) | Substitution variables, all loop types |
| 11 | [Even or Odd Checker](#11-even-or-odd-checker) | `IF/ELSE`, `MOD()` |
| 12 | [Positive, Negative, or Zero](#12-positive-negative-or-zero-checker) | `IF/ELSIF/ELSE` |
| 13 | [Multiplication Result Checker](#13-multiplication-result-checker) | `IF/ELSE`, arithmetic |
| 14 | [Adult or Minor Checker](#14-adult-or-minor-checker) | `IF/ELSE`, `VARCHAR2` |
| 15 | [Student Grade Calculator](#15-student-grade-calculator) | `IF/ELSIF/ELSE` chain |
| 16 | [Grade Description Lookup](#16-grade-description-lookup) | `CASE` statement, `UPPER()` |

---

## 1. Sum of Two Numbers

**Topics:** Assignment operator (`:=`) — some variables initialized in `DECLARE`, one assigned in `BEGIN`

```sql
DECLARE
    /* Variables initialized using the assignment operator in DECLARE */
    a NUMBER := 10;   -- assignment operator (:=) used here
    b NUMBER := 50;   -- assignment operator (:=) used here
    c NUMBER;         -- declared only; value will be assigned in BEGIN
BEGIN
    c := a + b;       -- assignment operator used inside BEGIN section

    DBMS_OUTPUT.PUT_LINE('1. Sum of a and b is: ' || c);
END;
/
```

---

## 2. Sum of Three Numbers

**Topics:** `DEFAULT` keyword for initializing variables in `DECLARE`

```sql
DECLARE
    /* Using DEFAULT keyword instead of := for variable initialization */
    a NUMBER DEFAULT 20;  -- DEFAULT keyword
    b NUMBER DEFAULT 20;  -- DEFAULT keyword
    c NUMBER DEFAULT 20;  -- DEFAULT keyword
    d NUMBER;             -- no initial value; will be assigned in BEGIN
BEGIN
    d := a + b + c;       -- assignment operator in BEGIN

    DBMS_OUTPUT.PUT_LINE('2. Sum of a, b, and c is: ' || d);
END;
/
```

---

## 3. Circle Calculations

**Topics:** Substitution variables (`&`), `CONSTANT`, assigning in `BEGIN` — `radius` is declared in `DECLARE` but assigned in `BEGIN` via `&`

```sql
DECLARE
    pi            CONSTANT NUMBER := 3.14159; -- CONSTANT: value cannot change
    radius        NUMBER;                     -- declared here, assigned in BEGIN
    diameter      NUMBER;
    circumference NUMBER;
    area          NUMBER;
BEGIN
    radius        := &radius;             -- substitution variable: user provides value

    diameter      := 2 * radius;
    circumference := 2 * pi * radius;
    area          := pi * radius * radius;

    DBMS_OUTPUT.PUT_LINE('3. Circle (radius = ' || radius || ' cm):');
    DBMS_OUTPUT.PUT_LINE('   Diameter      : ' || diameter);
    DBMS_OUTPUT.PUT_LINE('   Circumference : ' || circumference);
    DBMS_OUTPUT.PUT_LINE('   Area          : ' || area);
END;
/
```

---

## 4. Employee Lookup — Hardcoded ID

**Topics:** `SELECT INTO`, `DEFAULT` keyword

```sql
DECLARE
    emp_id     NUMBER  DEFAULT 102; -- DEFAULT used instead of :=
    emp_name   VARCHAR2(250);
    emp_salary NUMBER;
BEGIN
    /*
     * SELECT INTO fetches exactly ONE row from the table
     * into the declared variables emp_name and emp_salary.
     * If no row is found, NO_DATA_FOUND exception is raised.
     */
    SELECT first_name, salary
    INTO   emp_name, emp_salary
    FROM   employees
    WHERE  employee_id = emp_id;

    DBMS_OUTPUT.PUT_LINE('4. Employee Name  : ' || emp_name);
    DBMS_OUTPUT.PUT_LINE('   Employee Salary: ' || emp_salary);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee found with ID ' || emp_id);
END;
/
```

---

## 5. Employee Lookup — User Input

**Topics:** Substitution variables (`&`), `SELECT INTO`, exception handling

```sql
DECLARE
    emp_id     NUMBER := &emp_id;  -- substitution variable: user enters ID
    emp_name   VARCHAR2(250);
    emp_salary NUMBER;
BEGIN
    SELECT first_name, salary
    INTO   emp_name, emp_salary
    FROM   employees
    WHERE  employee_id = emp_id;

    DBMS_OUTPUT.PUT_LINE('5. Employee Name  : ' || emp_name);
    DBMS_OUTPUT.PUT_LINE('   Employee Salary: ' || emp_salary);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee found with ID ' || emp_id);
END;
/
```

---

## 6. Operator Precedence

**Topics:** Arithmetic precedence (BODMAS/PEMDAS), mix of `:=` and `DEFAULT`

| Expression | Evaluation | Result |
|---|---|---|
| `5 + 12/4` | Division before addition | `8` |
| `100 + (20/5 + (8-3))` | Innermost brackets first | `109` |

```sql
DECLARE
    /* Mixing := and DEFAULT to show both styles work */
    a        NUMBER := 5;        -- assignment operator
    b        NUMBER DEFAULT 12;  -- DEFAULT keyword
    c        NUMBER DEFAULT 4;   -- DEFAULT keyword
    result_a NUMBER;             -- for expression a)
    result_b NUMBER;             -- for expression b with declaration inside the BEGIN)
BEGIN
    -- a) Division has higher precedence than addition (no brackets needed)
    result_a := a + b / c;   -- evaluates as 5 + (12/4) = 5 + 3 = 8

    -- b) Innermost brackets are evaluated first, then outer brackets
    result_b := 100 + (20/5 + (8 - 3));  -- = 100 + (4 + 5) = 100 + 9 = 109

    DBMS_OUTPUT.PUT_LINE('The answer for 5 + 12/4 is                 = ' || result_a);
    DBMS_OUTPUT.PUT_LINE('The answer for  100 + (20/5 + (8 - 3)) is  = ' || result_b);
END;
/
```

---

## 7. User Input Expressions

**Topics:** Substitution variables, power operator (`**`), precedence

| Expression | Rule |
|---|---|
| `x + y**2` | Power computed before addition |
| `y**2 - x/5` | Power and division computed before subtraction |

```sql
DECLARE
    x        NUMBER := &x;   -- substitution variable: user enters x
    y        NUMBER := &y;   -- substitution variable: user enters y
    result_a NUMBER;
    result_b NUMBER;
BEGIN
    result_a := x + y**2;      -- y**2 has higher precedence than +
    result_b := y**2 - x / 5;  -- y**2 and x/5 are computed before -

    DBMS_OUTPUT.PUT_LINE('The answer for  x + y^2   is   = ' || result_a);
    DBMS_OUTPUT.PUT_LINE('The answer for  y^2 - x/5 is   = ' || result_b);
END;
/
```

---

## 8. Print Numbers 1–10 (Ascending & Descending)

**Topics:** Basic `LOOP` (`EXIT WHEN`), `FOR LOOP` (`REVERSE`), `WHILE LOOP`

### Method A — Basic LOOP

Increments `i` inside the loop body; `EXIT WHEN` fires once `i` exceeds 10.

```sql
DECLARE
    i NUMBER := 1;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    LOOP
        DBMS_OUTPUT.PUT_LINE(i);
        i := i + 1;
        EXIT WHEN i > 10;      -- stop as soon as i exceeds 10
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Descending order:');
    i := 10;                   -- reset counter for the descending pass
    LOOP
        DBMS_OUTPUT.PUT_LINE(i);
        i := i - 1;
        EXIT WHEN i < 1;       -- stop once i drops below 1
    END LOOP;
END;
/
```

### Method B — FOR LOOP

Oracle manages `i` automatically from 1 to 10. The `REVERSE` keyword makes the same range iterate from 10 down to 1.

```sql
DECLARE
    -- i is implicitly declared by the FOR statement; no explicit variable needed
BEGIN
    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    FOR i IN 1..10 LOOP          -- i goes 1, 2, 3 ... 10 automatically
        DBMS_OUTPUT.PUT_LINE(i);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Descending order:');
    FOR i IN REVERSE 1..10 LOOP  -- REVERSE makes i go 10, 9, 8 ... 1
        DBMS_OUTPUT.PUT_LINE(i);
    END LOOP;
END;
/
```

### Method C — WHILE LOOP

The condition is evaluated BEFORE each iteration; the loop will not execute even once if the starting condition is already false.

```sql
DECLARE
    i NUMBER := 1;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    WHILE i <= 10 LOOP         -- keep looping while i is within range
        DBMS_OUTPUT.PUT_LINE(i);
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Descending order:');
    i := 10;                   -- reset counter for the descending pass
    WHILE i >= 1 LOOP          -- keep looping until i falls below 1
        DBMS_OUTPUT.PUT_LINE(i);
        i := i - 1;
    END LOOP;
END;
/
```

---

## 9. Print Multiples of 5 Between 0 and 50

**Topics:** Basic `LOOP`, `WHILE LOOP`, `FOR LOOP`, manual step increment

### Method A — Basic LOOP

Manually decrements/increments `i` by 5 each iteration.

```sql
DECLARE
    i NUMBER := 50;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Descending order:');
    LOOP
        DBMS_OUTPUT.PUT_LINE(i);
        i := i - 5;            -- step down by 5
        EXIT WHEN i < 0;       -- stop once we pass 0
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    i := 0;                    -- reset counter for the ascending pass
    LOOP
        DBMS_OUTPUT.PUT_LINE(i);
        i := i + 5;            -- step up by 5
        EXIT WHEN i > 50;      -- stop once we pass 50
    END LOOP;
END;
/
```

### Method B — WHILE LOOP

Condition checked before each iteration; step of 5 applied in body.

```sql
DECLARE
    i NUMBER := 50;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Descending order:');
    WHILE i >= 0 LOOP          -- include 0 in the output
        DBMS_OUTPUT.PUT_LINE(i);
        i := i - 5;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    i := 0;                    -- reset counter for the ascending pass
    WHILE i <= 50 LOOP         -- include 50 in the output
        DBMS_OUTPUT.PUT_LINE(i);
        i := i + 5;
    END LOOP;
END;
/
```

### Method C — FOR LOOP

Oracle's `FOR` loop always steps by 1, so we loop `0..10` and multiply each value by 5 to produce the multiples (0, 5, 10 … 50).

```sql
DECLARE
    -- i is implicitly declared by the FOR statement
BEGIN
    DBMS_OUTPUT.PUT_LINE('Descending order:');
    FOR i IN REVERSE 0..10 LOOP  -- i goes 10..0; multiply gives 50..0
        DBMS_OUTPUT.PUT_LINE(i * 5);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Ascending order:');
    FOR i IN 0..10 LOOP          -- i goes 0..10; multiply gives 0..50
        DBMS_OUTPUT.PUT_LINE(i * 5);
    END LOOP;
END;
/
```

---

## 10. Print a Welcome Message Five Times

**Topics:** Substitution variables (`&`), Basic `LOOP`, `FOR LOOP`, `WHILE LOOP`

### Method A — Basic LOOP

A manual counter tracks how many times the message has been printed.

```sql
DECLARE
    name VARCHAR2(50) := '&name'; -- user supplies their name at runtime
    age  NUMBER       := &age;    -- user supplies their age at runtime
    i    NUMBER;                  -- loop counter; assigned in BEGIN
BEGIN
    i := 1;                       -- initialise counter before the loop starts
    LOOP
        DBMS_OUTPUT.PUT_LINE('Welcome, ' || name || '. You are ' || age || ' years old.');
        i := i + 1;
        EXIT WHEN i > 5;          -- stop after the 5th message
    END LOOP;
END;
/
```

### Method B — FOR LOOP

Oracle manages the counter automatically; cleanest approach for a fixed number of repetitions.

```sql
DECLARE
    name VARCHAR2(50) := '&name';
    age  NUMBER       := &age;
BEGIN
    FOR i IN 1..5 LOOP            -- repeat exactly 5 times (i = 1, 2, 3, 4, 5)
        DBMS_OUTPUT.PUT_LINE('Welcome, ' || name || '. You are ' || age || ' years old.');
    END LOOP;
END;
/
```

### Method C — WHILE LOOP

Counter declared and managed manually; condition checked each cycle. Forgetting to increment `i` here would cause an infinite loop.

```sql
DECLARE
    name VARCHAR2(50) := '&name';
    age  NUMBER       := &age;
    i    NUMBER;                  -- loop counter; assigned in BEGIN
BEGIN
    i := 1;                       -- initialise counter before the loop starts
    WHILE i <= 5 LOOP             -- keep going until we have printed 5 times
        DBMS_OUTPUT.PUT_LINE('Welcome, ' || name || '. You are ' || age || ' years old.');
        i := i + 1;               -- increment counter or the loop runs forever
    END LOOP;
END;
/
```

---

## 11. Even or Odd Checker

**Topics:** `IF/ELSE`, `MOD` function, substitution variable

**Logic:**
- `MOD(n, 2) = 0` → even
- `MOD(n, 2) = 1` → odd

```sql
DECLARE
    v_number NUMBER; -- the number to be tested; assigned in BEGIN
BEGIN
    v_number := &Enter_a_Number; -- user supplies the number at runtime

    IF MOD(v_number, 2) = 0 THEN
        -- remainder is zero, so the number divides evenly by 2
        DBMS_OUTPUT.PUT_LINE(v_number || ' is an EVEN number.');
    ELSE
        -- remainder is 1, so the number cannot be divided evenly by 2
        DBMS_OUTPUT.PUT_LINE(v_number || ' is an ODD number.');
    END IF;
END;
/
```

---

## 12. Positive, Negative, or Zero Checker

**Topics:** `IF/ELSIF/ELSE`, substitution variable

**Logic:**
- `n > 0` → positive
- `n < 0` → negative
- `n = 0` → zero

```sql
DECLARE
    v_number NUMBER; -- the number to evaluate; assigned in BEGIN
BEGIN
    v_number := &Enter_a_Number; -- user supplies the number at runtime

    IF v_number > 0 THEN
        -- number lies to the right of zero on the number line
        DBMS_OUTPUT.PUT_LINE(v_number || ' is a POSITIVE number.');
    ELSIF v_number < 0 THEN
        -- number lies to the left of zero on the number line
        DBMS_OUTPUT.PUT_LINE(v_number || ' is a NEGATIVE number.');
    ELSE
        -- neither positive nor negative; must be exactly zero
        DBMS_OUTPUT.PUT_LINE('The number entered is ZERO (0).');
    END IF;
END;
/
```

---

## 13. Multiplication Result Checker

**Topics:** `IF/ELSE`, arithmetic operator (`*`), substitution variables

**Logic:** Multiply the two user-supplied numbers, then compare the product against 500 to decide which message to display.

```sql
DECLARE
    v_num1   NUMBER; -- first  operand; assigned in BEGIN
    v_num2   NUMBER; -- second operand; assigned in BEGIN
    v_result NUMBER; -- product of v_num1 and v_num2; computed in BEGIN
BEGIN
    v_num1   := &Enter_First_Number;  -- user supplies the first number
    v_num2   := &Enter_Second_Number; -- user supplies the second number
    v_result := v_num1 * v_num2;      -- perform the multiplication

    DBMS_OUTPUT.PUT_LINE('Result: ' || v_num1 || ' x ' || v_num2 || ' = ' || v_result);

    IF v_result > 500 THEN
        -- product exceeds the threshold of 500
        DBMS_OUTPUT.PUT_LINE('The result (' || v_result || ') is GREATER than 500.');
    ELSE
        -- product is at or below the threshold of 500
        DBMS_OUTPUT.PUT_LINE('The result (' || v_result || ') does NOT exceed 500.');
    END IF;
END;
/
```

---

## 14. Adult or Minor Checker

**Topics:** `IF/ELSE`, `VARCHAR2`, hardcoded variable assignment in `BEGIN`

**Logic:** Age `>= 18` qualifies as an adult; anything less is a minor. Name and age are assigned inside `BEGIN` as required.

```sql
DECLARE
    v_name VARCHAR2(50); -- person's full name; assigned in BEGIN
    v_age  NUMBER;       -- person's age in years; assigned in BEGIN
BEGIN
    -- assign values inside BEGIN 
    v_name := 'John Doe';
    v_age  := 20;

    IF v_age >= 18 THEN
        -- age meets or exceeds the legal adult threshold
        DBMS_OUTPUT.PUT_LINE(v_name || ' is an ADULT (age ' || v_age || ').');
    ELSE
        -- age is below the legal adult threshold
        DBMS_OUTPUT.PUT_LINE(v_name || ' is a MINOR (age ' || v_age || ').');
    END IF;
END;
/
```

---

## 15. Student Grade Calculator

**Topics:** `IF/ELSIF/ELSE` chain, substitution variable

**Grading Scale:**

| Marks  | Grade |
|--------|-------|
| >= 90  | A     |
| 80–89  | B     | 
| 70–79  | C     |
| 60–69  | D     | 
| <= 59  | E     |

```sql
DECLARE
    v_marks NUMBER;      -- marks entered by the user; assigned in BEGIN
    v_grade VARCHAR2(1); -- single-letter grade computed from the marks
BEGIN
    v_marks := &Enter_Student_Marks; -- user supplies the marks at runtime

    -- evaluate marks from highest bracket downward
    IF v_marks >= 90 THEN
        v_grade := 'A'; -- distinction: 90 and above
    ELSIF v_marks >= 80 THEN
        v_grade := 'B'; -- merit: 80 to 89
    ELSIF v_marks >= 70 THEN
        v_grade := 'C'; -- credit: 70 to 79
    ELSIF v_marks >= 60 THEN
        v_grade := 'D'; -- pass: 60 to 69
    ELSE
        v_grade := 'E'; -- fail: 59 and below
    END IF;

    DBMS_OUTPUT.PUT_LINE('Marks Entered : ' || v_marks);
    DBMS_OUTPUT.PUT_LINE('Grade Awarded : ' || v_grade);
END;
/
```

---

## 16. Grade Description Lookup

**Topics:** `CASE` statement, `UPPER()`, substitution variable

**Grade Mapping:**

| Grade | Description |
|-------|-------------|
| A     | Excellent   |
| B     | Very Good   |
| C     | Good        |
| D     | Fair        |
| F     | Poor        |

```sql
DECLARE
    v_grade       VARCHAR2(1);  -- grade entered by the user; assigned in BEGIN
    v_description VARCHAR2(20); -- human-readable description of the grade
BEGIN
    -- UPPER() ensures the comparison works whether the user types 'a' or 'A'
    v_grade := UPPER('&Enter_Grade');

    /* CASE is cleaner than a long IF/ELSIF chain when testing a single variable */
    CASE v_grade
        WHEN 'A' THEN v_description := 'Excellent';
        WHEN 'B' THEN v_description := 'Very Good';
        WHEN 'C' THEN v_description := 'Good';
        WHEN 'D' THEN v_description := 'Fair';
        WHEN 'F' THEN v_description := 'Poor';
        ELSE           v_description := 'Invalid grade — please enter A, B, C, D, or F.';
    END CASE;

    DBMS_OUTPUT.PUT_LINE('Grade       : ' || v_grade);
    DBMS_OUTPUT.PUT_LINE('Description : ' || v_description);
END;
/
```
