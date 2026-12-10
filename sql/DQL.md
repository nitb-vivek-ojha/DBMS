### A. BASIC CONCEPTS

```SQL
-- 1. Coding Order: SELECT, DISTINCT, FROM, JOIN, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT & OFFSET

-- 2. Execution Order: FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT + DISTINCT, ORDER BY, LIMIT & OFFSET

-- ====================== EXAMPLE 1  ============================
SELECT DISTINCT train_id AS id, number -- unique row (id, number)
FROM trains
WHERE train_id < 5 -- aggregate functions are not used with WHERE clause
ORDER BY number ASC
LIMIT 2 OFFSET 1; -- skip 1 record and give next 2 records

SELECT 123 AS temp_values; -- static values

-- ====================== EXAMPLE 2 (GROUP BY) =================================
-- THE COLUMNS IN SELECT COMMAND MUST OBEY ANY OF THE TWO CONDITIONS
--      a. Be included exactly as-is in the GROUP BY clause
--      b. Be wrapped inside an aggregate function (like COUNT(), SUM(), etc.)
-- =============================================================================
SELECT travel_class, COUNT(travel_class) as passenger_count
FROM bookings
GROUP BY travel_class
ORDER BY passenger_count ASC;

SELECT travel_class
FROM bookings
GROUP BY travel_class
HAVING COUNT(travel_class) < 10
ORDER BY COUNT(travel_class) DESC
LIMIT 1;
```

### B. JOINS
> To apply join the two table should typically share a logical relationship (Primary key - Foreign key) though it is not mandatory. The data types of the columns being compared should be compatible and if the names of both the columns are same then alias must be used.

> ON vs WHERE
```sql
SELECT * -- Keeps all employees; only HR matches get a dept_name
FROM employees AS e
LEFT JOIN department AS d
ON e.dept_id = d.dept_id AND d.dept_name = "HR"


SELECT * -- Keeps only HR employees (behaves like an INNER JOIN)
FROM employees AS e
LEFT JOIN department AS d
ON e.dept_id = d.dept_id
WHERE d.dept_name = "HR"
```


```sql
CREATE TABLE passenger (
  passenger_id int PRIMARY KEY,
  name         text NOT NULL,
  city         text NOT NULL
);
 
INSERT INTO passenger (passenger_id, name, city) VALUES
  (1, 'Aarav', 'Delhi'),
  (2, 'Diya',  'Mumbai'),
  (3, 'Kabir', 'Delhi'),
  (4, 'Meera', 'Jaipur'),  
  (5, 'Rohan', 'Pune');  


CREATE TABLE booking (
    pnr          text PRIMARY KEY,
    passenger_id int  NOT NULL,
    train_no     text NOT NULL,
    from_stn     text NOT NULL,
    to_stn       text NOT NULL,
    fare         numeric(8,2) NOT NULL
);
 
INSERT INTO booking (pnr, passenger_id, train_no, from_stn, to_stn, fare) VALUES
  ('PNR1001', 1, '12951', 'BCT',  'NDLS', 3200.00),
  ('PNR1002', 1, '12953', 'ST',   'NZM',  2900.00),  
  ('PNR1003', 2, '12909', 'BDTS', 'NZM',  1800.00),
  ('PNR1004', 3, '12951', 'BRC',  'NDLS', 2600.00),
  ('PNR1005', 9, '12953', 'BCT',  'KOTA', 2100.00); 

-- passenger

 passenger_id | name  |  city  
--------------+-------+--------
            1 | Aarav | Delhi
            2 | Diya  | Mumbai
            3 | Kabir | Delhi
            4 | Meera | Jaipur
            5 | Rohan | Pune

-- booking

   pnr   | passenger_id | train_no | from_stn | to_stn |  fare   
---------+--------------+----------+----------+--------+---------
 PNR1001 |            1 | 12951    | BCT      | NDLS   | 3200.00
 PNR1002 |            1 | 12953    | ST       | NZM    | 2900.00
 PNR1003 |            2 | 12909    | BDTS     | NZM    | 1800.00
 PNR1004 |            3 | 12951    | BRC      | NDLS   | 2600.00
 PNR1005 |            9 | 12953    | BCT      | KOTA   | 2100.00
```

#### B.1 INNER JOIN

```sql
-- The records common to both tables

SELECT p.passenger_id AS pid, b.train_no, b.pnr, p.name, b.fare
FROM passesnger AS p
INNER JOIN booking AS b
ON p.passenger_id = b.passenger_id

 pid | train_no |   pnr   | name  |  fare   
-----+----------+---------+-------+---------
   1 | 12951    | PNR1001 | Aarav | 3200.00
   1 | 12953    | PNR1002 | Aarav | 2900.00
   2 | 12909    | PNR1003 | Diya  | 1800.00
   3 | 12951    | PNR1004 | Kabir | 2600.00
```

#### B.2 LEFT JOIN

```sql
-- All the records from left table (used with FROM) are included. If any record matches in the right table it is included otherwise null is recorded. A record in the left table may match with multiple entries in right table.

SELECT p.passenger_id AS id, p.name, b.pnr, b.train_no, b.from_stn, b.to_stn
FROM passenger AS p
LEFT JOIN booking AS b
ON p.passenger_id = b.passenger_id

/*
 id | name  |   pnr   | train_no | from_stn | to_stn 
----+-------+---------+----------+----------+--------
  1 | Aarav | PNR1001 | 12951    | BCT      | NDLS
  1 | Aarav | PNR1002 | 12953    | ST       | NZM
  2 | Diya  | PNR1003 | 12909    | BDTS     | NZM
  3 | Kabir | PNR1004 | 12951    | BRC      | NDLS
  5 | Rohan |         |          |          | 
  4 | Meera |         |          |          | 

*/
```

#### B.3 RIGHT JOIN

```sql
-- Same as LEFT JOIN. Order of the table is important for both left & right joins.

SELECT b.passenger_id AS id, p.name, b.train_no, b.pnr, b.from_stn, b.to_stn
FROM passenger AS p
RIGHT JOIN booking AS b
ON p.passenger_id = b.passenger_id

/*
 id | name  | train_no |   pnr   | from_stn | to_stn 
----+-------+----------+---------+----------+--------
  1 | Aarav | 12951    | PNR1001 | BCT      | NDLS
  1 | Aarav | 12953    | PNR1002 | ST       | NZM
  2 | Diya  | 12909    | PNR1003 | BDTS     | NZM
  3 | Kabir | 12951    | PNR1004 | BRC      | NDLS
  9 |       | 12953    | PNR1005 | BCT      | KOTA

*/
```

#### B.4 FULL OUTER JOIN

```sql
-- Records from both tables are included. If the record matches on the join condition they are combined into one row. Where a row has no match in the other table, it still appears, and the missing side is filled with NULL.

SELECT p.passenger_id, p.name, b.train_no, b.pnr, b.from_stn, b.to_stn
FROM passenger AS p
FULL OUTER JOIN booking AS b
ON p.passenger_id = b.passenger_id

/*
 passenger_id | name  | train_no |   pnr   | from_stn | to_stn 
--------------+-------+----------+---------+----------+--------
            1 | Aarav | 12951    | PNR1001 | BCT      | NDLS
            1 | Aarav | 12953    | PNR1002 | ST       | NZM
            2 | Diya  | 12909    | PNR1003 | BDTS     | NZM
            3 | Kabir | 12951    | PNR1004 | BRC      | NDLS
              |       | 12953    | PNR1005 | BCT      | KOTA
            5 | Rohan |          |         |          | 
            4 | Meera |          |         |          | 

*/
```

#### B.5 SELF JOIN

```sql
-- You use this join when rows in a table point to other rows in the same table. This is an inner join.

/*
CREATE TABLE Employees (
    emp_id     INT PRIMARY KEY,
    name       VARCHAR(50) NOT NULL,
    manager_id INT NULL,
    FOREIGN KEY (manager_id) REFERENCES Employees(emp_id)
);

INSERT INTO Employees (emp_id, name, manager_id) VALUES
(1, 'Asha',  NULL),
(2, 'Ravi',  1),
(3, 'Meena', 1),
(4, 'Kiran', 2);

 emp_id | name  | manager_id 
--------+-------+------------
      1 | Asha  |           
      2 | Ravi  |          1
      3 | Meena |          1
      4 | Kiran |          2
*/

SELECT e.name AS employee, m.name AS manager
FROM Employees e
JOIN Employees m
  ON e.manager_id = m.emp_id;

/*
 employee | manager 
----------+---------
 Ravi     | Asha
 Meena    | Asha
 Kiran    | Ravi

*/
```

#### B.6 CROSS JOIN

```SQL
-- Combines every record with every other record (cartesian product)

SELECT *
FROM Employees AS e
CROSS JOIN Employees AS d
LIMIT 6;

 emp_id | name | manager_id | emp_id | name  | manager_id 
--------+------+------------+--------+-------+------------
      1 | Asha |            |      1 | Asha  |           
      1 | Asha |            |      2 | Ravi  |          1
      1 | Asha |            |      3 | Meena |          1
      1 | Asha |            |      4 | Kiran |          2
      2 | Ravi |          1 |      1 | Asha  |           
      2 | Ravi |          1 |      2 | Ravi  |          1
```