### BASIC CONCEPTS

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

### JOINS

```sql
-- Passenger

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