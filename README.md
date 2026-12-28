# CDG-HYD-DA-026

## SQL Exercises — CREATE TABLE and INSERT

This pack contains 10 standalone-table exercises. Each table uses only the following MySQL data types:

- `INT`
- `VARCHAR`
- `DECIMAL`
- `DATE`

No SQL constraints are used.

Learners will practise:

- creating tables using different data types;
- choosing appropriate column sizes;
- understanding the purpose of `INT`, `VARCHAR`, `DECIMAL`, and `DATE`;
- inserting single rows;
- inserting multiple rows using a single statement;
- inserting values into selected columns;
- inserting `NULL` values where appropriate; and
- inserting decimal and date values correctly.

## Environment and Safety Rules

- Use only `INT`, `VARCHAR`, `DECIMAL`, and `DATE` for column definitions.
- Do not define any constraints.
- Do not use `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT`, or `AUTO_INCREMENT`.
- All columns must be nullable.
- Supply values explicitly when inserting sample records.
- Use the date format `'YYYY-MM-DD'`.
- Use decimal values for monetary amounts, percentages, and measurements where appropriate.
- Do not use any additional data types.

## Recommended Order for Every Use Case

1. Read the scenario and column requirements.
2. Write and execute the `CREATE TABLE` statement.
3. Inspect the table structure using `DESCRIBE`.
4. Use `SHOW CREATE TABLE` and verify the table definition.
5. Complete the single-row INSERT exercises.
6. Complete the multi-row INSERT exercises.
7. Retrieve the inserted records using `SELECT *`.
8. Verify the number of records inserted.

---

# 1. Product Catalogue

**Table:** `products`

## Scenario

An online shopping application needs a table to maintain information about the products available for sale.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `product_id` | `INT` | Numeric product identifier |
| `product_name` | `VARCHAR(100)` | Name of the product |
| `category` | `VARCHAR(50)` | Product category |
| `sub_category` | `VARCHAR(50)` | Product sub-category |
| `brand` | `VARCHAR(60)` | Brand name |
| `unit_price` | `DECIMAL(10,2)` | Selling price of one unit |
| `discount_percentage` | `DECIMAL(5,2)` | Discount percentage |
| `stock_quantity` | `INT` | Available quantity |
| `manufacturing_date` | `DATE` | Manufacturing date |
| `expiry_date` | `DATE` | Expiry date, if applicable |

## A. CREATE Exercises

1. **PRD-C1:** Create a table named `products` using the column requirements provided above.
2. Make sure that all columns use the specified data types.
3. Do not define any constraints.
4. Inspect the table structure using `DESCRIBE`.
5. Use `SHOW CREATE TABLE` to verify the table definition.

## B. INSERT Exercises

Use the following sample data:

| Product ID | Product name | Category | Sub-category | Brand | Unit price | Discount % | Stock | Manufacturing date | Expiry date |
|---:|---|---|---|---|---:|---:|---:|---|---|
| 101 | Laptop | Electronics | Computers | Dell | 55000.00 | 5.00 | 25 | 2026-01-10 | NULL |
| 102 | Wireless Mouse | Electronics | Accessories | Logitech | 1200.00 | 10.00 | 150 | 2026-02-15 | NULL |
| 103 | Office Chair | Furniture | Chairs | GreenSoul | 8500.00 | 8.50 | 40 | 2026-03-05 | NULL |
| 104 | Notebook | Stationery | Paper Products | Classmate | 75.50 | 0.00 | 500 | 2026-04-01 | NULL |
| 105 | Printer | Electronics | Printers | HP | 14500.00 | 7.25 | 18 | 2026-05-20 | NULL |

1. **PRD-I1:** Insert the laptop record using an explicit column list.
2. **PRD-I2:** Insert the wireless mouse and office chair using one multi-row INSERT statement.
3. **PRD-I3:** Insert the notebook record.
4. **PRD-I4:** Insert the printer record.
5. Insert one additional product of your choice.
6. Retrieve all records using `SELECT * FROM products`.

---

# 2. Employee Information

**Table:** `employees`

## Scenario

An organisation needs a table to maintain basic employee information, including salary and joining date.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `employee_id` | `INT` | Numeric employee identifier |
| `first_name` | `VARCHAR(50)` | Employee's first name |
| `last_name` | `VARCHAR(50)` | Employee's last name |
| `email` | `VARCHAR(120)` | Email address |
| `phone` | `VARCHAR(15)` | Contact number |
| `department` | `VARCHAR(50)` | Department name |
| `designation` | `VARCHAR(60)` | Job designation |
| `salary` | `DECIMAL(10,2)` | Monthly salary |
| `bonus_percentage` | `DECIMAL(5,2)` | Bonus percentage |
| `joining_date` | `DATE` | Date of joining |
| `date_of_birth` | `DATE` | Employee's date of birth |

## A. CREATE Exercises

1. **EMP-C1:** Create a table named `employees` using the column requirements.
2. Use appropriate data types and sizes as specified.
3. Do not define any constraints.
4. Inspect the table structure using `DESCRIBE`.
5. Verify the table definition using `SHOW CREATE TABLE`.

## B. INSERT Exercises

Use the following sample data:

| Employee ID | First name | Last name | Email | Phone | Department | Designation | Salary | Bonus % | Joining date | Date of birth |
|---:|---|---|---|---|---|---|---:|---:|---|---|
| 1001 | Arjun | Reddy | arjun@example.test | 9876501001 | IT | Java Developer | 45000.00 | 10.00 | 2022-06-15 | 1998-04-12 |
| 1002 | Priya | Sharma | priya@example.test | 9876501002 | HR | HR Executive | 35000.00 | 5.00 | 2023-01-10 | 1999-08-20 |
| 1003 | Kiran | Kumar | kiran@example.test | 9876501003 | Finance | Accountant | 40000.00 | 7.50 | 2021-09-05 | 1997-11-18 |
| 1004 | Sneha | Rao | sneha@example.test | 9876501004 | IT | QA Engineer | 42000.00 | 8.00 | 2024-03-12 | 2000-02-25 |
| 1005 | Rahul | Verma | rahul@example.test | 9876501005 | Sales | Sales Executive | 30000.00 | 12.50 | 2025-07-01 | 2001-06-30 |

1. **EMP-I1:** Insert the first employee using an explicit column list.
2. **EMP-I2:** Insert the second and third employees using a single multi-row INSERT statement.
3. **EMP-I3:** Insert the fourth employee.
4. **EMP-I4:** Insert the fifth employee.
5. Insert one additional employee with a salary containing decimal values.
6. Retrieve all employee records.

---

# 3. Student Marks Register

**Table:** `student_marks`

## Scenario

A college needs a table to maintain student information and marks obtained in different subjects.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `student_id` | `INT` | Numeric student identifier |
| `student_name` | `VARCHAR(100)` | Student name |
| `course_name` | `VARCHAR(100)` | Course name |
| `subject_name` | `VARCHAR(60)` | Subject name |
| `semester` | `INT` | Semester number |
| `internal_marks` | `DECIMAL(5,2)` | Internal assessment marks |
| `external_marks` | `DECIMAL(5,2)` | External examination marks |
| `total_marks` | `DECIMAL(6,2)` | Total marks |
| `percentage` | `DECIMAL(5,2)` | Percentage obtained |
| `exam_date` | `DATE` | Examination date |

## A. CREATE Exercises

1. **STM-C1:** Create a table named `student_marks`.
2. Use `INT` for identifiers and semester number.
3. Use `DECIMAL` for all marks and percentage columns.
4. Use `DATE` for the examination date.
5. Do not define any constraints.
6. Inspect the table structure using `DESCRIBE`.

## B. INSERT Exercises

Use the following sample data:

| Student ID | Student name | Course | Subject | Semester | Internal marks | External marks | Total marks | Percentage | Exam date |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 201 | Ananya | BCA | Java | 3 | 24.50 | 65.00 | 89.50 | 89.50 | 2026-04-10 |
| 202 | Varun | BCA | MySQL | 3 | 22.00 | 68.50 | 90.50 | 90.50 | 2026-04-12 |
| 203 | Divya | BSc Computer Science | Python | 4 | 20.50 | 60.00 | 80.50 | 80.50 | 2026-04-15 |
| 204 | Naveen | BCA | Web Technology | 3 | 18.00 | 55.50 | 73.50 | 73.50 | 2026-04-18 |
| 205 | Pooja | BSc Computer Science | Database Systems | 4 | 25.00 | 70.00 | 95.00 | 95.00 | 2026-04-20 |

1. **STM-I1:** Insert the first student record.
2. **STM-I2:** Insert the second and third student records using one multi-row INSERT statement.
3. **STM-I3:** Insert the fourth student record.
4. **STM-I4:** Insert the fifth student record.
5. Insert one additional student record with marks containing decimal values.
6. Retrieve all student marks using `SELECT *`.

---

# 4. Bank Account Register

**Table:** `bank_accounts`

## Scenario

A bank needs a table to maintain basic customer account information, including account balance and account opening date.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `account_id` | `INT` | Numeric account identifier |
| `account_number` | `VARCHAR(20)` | Account number |
| `customer_name` | `VARCHAR(100)` | Customer name |
| `account_type` | `VARCHAR(30)` | Type of account |
| `branch_name` | `VARCHAR(100)` | Branch name |
| `ifsc_code` | `VARCHAR(15)` | IFSC code |
| `initial_deposit` | `DECIMAL(12,2)` | Initial deposit amount |
| `current_balance` | `DECIMAL(12,2)` | Current account balance |
| `interest_rate` | `DECIMAL(5,2)` | Annual interest rate |
| `opening_date` | `DATE` | Account opening date |

## A. CREATE Exercises

1. **BNK-C1:** Create a table named `bank_accounts`.
2. Use `VARCHAR` for account numbers and IFSC codes.
3. Use `DECIMAL` for all monetary and percentage values.
4. Use `DATE` for the account opening date.
5. Do not define any constraints.
6. Inspect the table structure.

## B. INSERT Exercises

Use the following sample data:

| Account ID | Account number | Customer name | Account type | Branch | IFSC code | Initial deposit | Current balance | Interest rate | Opening date |
|---:|---|---|---|---|---|---:|---:|---:|---|
| 301 | 100000123456 | Ramesh Kumar | SAVINGS | Kukatpally | BANK0001001 | 10000.00 | 25000.50 | 3.50 | 2022-01-15 |
| 302 | 100000123457 | Sita Rao | CURRENT | Ameerpet | BANK0001002 | 50000.00 | 75000.00 | 0.00 | 2021-06-20 |
| 303 | 100000123458 | Mohan Das | SAVINGS | Madhapur | BANK0001003 | 15000.00 | 18500.75 | 3.50 | 2023-03-10 |
| 304 | 100000123459 | Lakshmi Devi | FIXED_DEPOSIT | Gachibowli | BANK0001004 | 100000.00 | 108500.00 | 6.75 | 2024-02-01 |
| 305 | 100000123460 | Ajay Singh | SAVINGS | Miyapur | BANK0001005 | 20000.00 | 22500.25 | 3.50 | 2025-08-12 |

1. **BNK-I1:** Insert the first bank account.
2. **BNK-I2:** Insert the second and third accounts using one multi-row INSERT statement.
3. **BNK-I3:** Insert the fourth account.
4. **BNK-I4:** Insert the fifth account.
5. Insert one additional account with an initial deposit containing decimal values.
6. Retrieve all account records.

---

# 5. Real Estate Property Register

**Table:** `properties`

## Scenario

A real estate agency needs a table to maintain details of residential and commercial properties available for sale or rent.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `property_id` | `INT` | Numeric property identifier |
| `property_name` | `VARCHAR(100)` | Property name |
| `property_type` | `VARCHAR(40)` | Residential or commercial |
| `location` | `VARCHAR(100)` | Property location |
| `city` | `VARCHAR(60)` | City name |
| `area_sqft` | `DECIMAL(10,2)` | Property area in square feet |
| `price` | `DECIMAL(14,2)` | Property price |
| `monthly_rent` | `DECIMAL(10,2)` | Monthly rent |
| `bedrooms` | `INT` | Number of bedrooms |
| `available_from` | `DATE` | Date from which property is available |

## A. CREATE Exercises

1. **PRP-C1:** Create a table named `properties`.
2. Use `DECIMAL` for property area, price, and monthly rent.
3. Use `INT` for property ID and number of bedrooms.
4. Use `DATE` for the availability date.
5. Do not define any constraints.
6. Inspect the table structure using `DESCRIBE`.

## B. INSERT Exercises

Use the following sample data:

| Property ID | Property name | Type | Location | City | Area (sq.ft.) | Price | Monthly rent | Bedrooms | Available from |
|---:|---|---|---|---|---:|---:|---:|---:|---|
| 401 | Green Residency | APARTMENT | Kukatpally | Hyderabad | 1250.50 | 6500000.00 | 22000.00 | 2 | 2026-01-15 |
| 402 | Sunrise Villa | VILLA | Kondapur | Hyderabad | 2400.00 | 12500000.00 | 45000.00 | 4 | 2026-02-01 |
| 403 | City Heights | APARTMENT | HSR Layout | Bengaluru | 1450.75 | 8500000.00 | 28000.00 | 3 | 2026-03-10 |
| 404 | Business Square | COMMERCIAL | Banjara Hills | Hyderabad | 3200.00 | 18000000.00 | 75000.00 | 0 | 2026-04-01 |
| 405 | Lake View Homes | APARTMENT | Whitefield | Bengaluru | 1100.00 | 5800000.00 | 18000.00 | 2 | 2026-05-15 |

1. **PRP-I1:** Insert the first property.
2. **PRP-I2:** Insert the second and third properties using one multi-row INSERT statement.
3. **PRP-I3:** Insert the fourth property.
4. **PRP-I4:** Insert the fifth property.
5. Insert one additional property with an area containing decimal values.
6. Retrieve all property records.

---

# 6. Hotel Reservation Register

**Table:** `hotel_reservations`

## Scenario

A hotel needs a table to maintain guest reservation information, including room details, booking amount, and check-in and check-out dates.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `reservation_id` | `INT` | Numeric reservation identifier |
| `guest_name` | `VARCHAR(100)` | Guest name |
| `guest_email` | `VARCHAR(120)` | Email address |
| `phone_number` | `VARCHAR(15)` | Contact number |
| `room_type` | `VARCHAR(40)` | Type of room |
| `room_number` | `INT` | Room number |
| `number_of_guests` | `INT` | Number of guests |
| `price_per_night` | `DECIMAL(10,2)` | Price per night |
| `total_amount` | `DECIMAL(12,2)` | Total reservation amount |
| `check_in_date` | `DATE` | Check-in date |
| `check_out_date` | `DATE` | Check-out date |

## A. CREATE Exercises

1. **HTL-C1:** Create a table named `hotel_reservations`.
2. Use `INT` for reservation ID, room number, and number of guests.
3. Use `DECIMAL` for room price and total amount.
4. Use `DATE` for check-in and check-out dates.
5. Do not define any constraints.
6. Inspect the table structure.

## B. INSERT Exercises

Use the following sample data:

| Reservation ID | Guest name | Email | Phone | Room type | Room number | Guests | Price per night | Total amount | Check-in | Check-out |
|---:|---|---|---|---|---:|---:|---:|---:|---|---|
| 501 | Anil Kumar | anil@example.test | 9876502001 | DELUXE | 101 | 2 | 3500.00 | 7000.00 | 2026-10-01 | 2026-10-03 |
| 502 | Neha Sharma | neha@example.test | 9876502002 | STANDARD | 102 | 1 | 2200.00 | 4400.00 | 2026-10-05 | 2026-10-07 |
| 503 | Rahul Reddy | rahul@example.test | 9876502003 | SUITE | 201 | 3 | 6500.00 | 19500.00 | 2026-10-10 | 2026-10-13 |
| 504 | Meera Nair | meera@example.test | 9876502004 | DELUXE | 103 | 2 | 3500.00 | 10500.00 | 2026-10-15 | 2026-10-18 |
| 505 | Karthik Rao | karthik@example.test | 9876502005 | STANDARD | 104 | 2 | 2200.00 | 6600.00 | 2026-10-20 | 2026-10-23 |

1. **HTL-I1:** Insert the first reservation.
2. **HTL-I2:** Insert the second and third reservations using one multi-row INSERT statement.
3. **HTL-I3:** Insert the fourth reservation.
4. **HTL-I4:** Insert the fifth reservation.
5. Insert one additional reservation with a different room type.
6. Retrieve all reservation records.

---

# 7. Vehicle Sales Register

**Table:** `vehicle_sales`

## Scenario

An automobile dealership needs a table to maintain details of vehicles sold to customers.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `sale_id` | `INT` | Numeric sale identifier |
| `vehicle_number` | `VARCHAR(20)` | Vehicle registration number |
| `manufacturer` | `VARCHAR(60)` | Vehicle manufacturer |
| `model_name` | `VARCHAR(80)` | Vehicle model |
| `vehicle_type` | `VARCHAR(40)` | Type of vehicle |
| `customer_name` | `VARCHAR(100)` | Customer name |
| `ex_showroom_price` | `DECIMAL(12,2)` | Ex-showroom price |
| `discount_amount` | `DECIMAL(10,2)` | Discount amount |
| `final_price` | `DECIMAL(12,2)` | Final selling price |
| `manufacturing_year` | `INT` | Manufacturing year |
| `sale_date` | `DATE` | Date of sale |

## A. CREATE Exercises

1. **VEH-C1:** Create a table named `vehicle_sales`.
2. Use `VARCHAR` for vehicle registration numbers.
3. Use `DECIMAL` for all price-related columns.
4. Use `INT` for sale ID and manufacturing year.
5. Use `DATE` for the sale date.
6. Do not define any constraints.
7. Inspect the table structure.

## B. INSERT Exercises

Use the following sample data:

| Sale ID | Vehicle number | Manufacturer | Model | Type | Customer | Ex-showroom price | Discount | Final price | Manufacturing year | Sale date |
|---:|---|---|---|---|---|---:|---:|---:|---:|---|
| 601 | TS09AB1234 | Hyundai | Creta | SUV | Suresh Kumar | 1500000.00 | 50000.00 | 1450000.00 | 2026 | 2026-06-10 |
| 602 | TS09CD5678 | Maruti | Baleno | HATCHBACK | Priya Rao | 850000.00 | 25000.00 | 825000.00 | 2026 | 2026-06-15 |
| 603 | TS10EF9012 | Tata | Nexon | SUV | Arjun Reddy | 1200000.00 | 40000.00 | 1160000.00 | 2025 | 2026-07-01 |
| 604 | KA03GH3456 | Honda | City | SEDAN | Neha Sharma | 1400000.00 | 60000.00 | 1340000.00 | 2026 | 2026-07-12 |
| 605 | AP09JK7890 | Royal Enfield | Classic 350 | MOTORCYCLE | Rahul Das | 220000.00 | 5000.00 | 215000.00 | 2025 | 2026-08-05 |

1. **VEH-I1:** Insert the first vehicle sale.
2. **VEH-I2:** Insert the second and third vehicle sales using one multi-row INSERT statement.
3. **VEH-I3:** Insert the fourth vehicle sale.
4. **VEH-I4:** Insert the fifth vehicle sale.
5. Insert one additional vehicle sale with decimal values for the selling price.
6. Retrieve all vehicle sales.

---

# 8. Medical Appointment Register

**Table:** `medical_appointments`

## Scenario

A clinic needs a table to maintain patient appointment details, including consultation charges and appointment dates.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `appointment_id` | `INT` | Numeric appointment identifier |
| `patient_name` | `VARCHAR(100)` | Patient name |
| `patient_age` | `INT` | Patient age |
| `gender` | `VARCHAR(15)` | Gender |
| `doctor_name` | `VARCHAR(100)` | Doctor name |
| `specialization` | `VARCHAR(80)` | Medical specialization |
| `appointment_type` | `VARCHAR(40)` | Type of appointment |
| `consultation_fee` | `DECIMAL(8,2)` | Consultation fee |
| `medicine_charges` | `DECIMAL(8,2)` | Medicine charges |
| `appointment_date` | `DATE` | Appointment date |
| `next_visit_date` | `DATE` | Next visit date, if applicable |

## A. CREATE Exercises

1. **MED-C1:** Create a table named `medical_appointments`.
2. Use `INT` for appointment ID and patient age.
3. Use `DECIMAL` for consultation and medicine charges.
4. Use `DATE` for appointment and next visit dates.
5. Do not define any constraints.
6. Inspect the table structure using `DESCRIBE`.

## B. INSERT Exercises

Use the following fictional sample data:

| Appointment ID | Patient name | Age | Gender | Doctor | Specialization | Appointment type | Consultation fee | Medicine charges | Appointment date | Next visit |
|---:|---|---:|---|---|---|---|---:|---:|---|---|
| 701 | Ramesh | 35 | Male | Dr. Anil | General Medicine | REGULAR | 500.00 | 250.50 | 2026-09-01 | 2026-09-15 |
| 702 | Sita | 28 | Female | Dr. Priya | Dermatology | FOLLOW_UP | 700.00 | 450.00 | 2026-09-02 | NULL |
| 703 | Kiran | 42 | Male | Dr. Rajesh | Cardiology | REGULAR | 1200.00 | 850.75 | 2026-09-03 | 2026-09-20 |
| 704 | Meena | 55 | Female | Dr. Lakshmi | Orthopaedics | REGULAR | 900.00 | 600.00 | 2026-09-05 | 2026-09-19 |
| 705 | Arjun | 19 | Male | Dr. Anil | General Medicine | FOLLOW_UP | 500.00 | 100.00 | 2026-09-06 | NULL |

1. **MED-I1:** Insert the first patient appointment.
2. **MED-I2:** Insert the second and third appointments using one multi-row INSERT statement.
3. **MED-I3:** Insert the fourth appointment.
4. **MED-I4:** Insert the fifth appointment.
5. Insert one additional appointment with a consultation fee containing decimal values.
6. Retrieve all appointment records.

---

# 9. Training Course Fee Register

**Table:** `training_courses`

## Scenario

A training institute needs a table to maintain the details of training courses, their fees, duration, and scheduled dates.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `course_id` | `INT` | Numeric course identifier |
| `course_name` | `VARCHAR(100)` | Course name |
| `course_category` | `VARCHAR(60)` | Course category |
| `trainer_name` | `VARCHAR(100)` | Trainer name |
| `training_mode` | `VARCHAR(30)` | Classroom or online |
| `duration_days` | `INT` | Course duration in days |
| `course_fee` | `DECIMAL(10,2)` | Course fee |
| `registration_fee` | `DECIMAL(8,2)` | Registration fee |
| `discount_percentage` | `DECIMAL(5,2)` | Discount percentage |
| `start_date` | `DATE` | Course start date |
| `end_date` | `DATE` | Course end date |

## A. CREATE Exercises

1. **TRN-C1:** Create a table named `training_courses`.
2. Use `INT` for course ID and duration.
3. Use `DECIMAL` for course fee, registration fee, and discount percentage.
4. Use `DATE` for start and end dates.
5. Do not define any constraints.
6. Inspect the table structure.

## B. INSERT Exercises

Use the following sample data:

| Course ID | Course name | Category | Trainer | Mode | Duration | Course fee | Registration fee | Discount % | Start date | End date |
|---:|---|---|---|---|---:|---:|---:|---:|---|---|
| 801 | Core Java | Programming | Ravi Kumar | CLASSROOM | 30 | 12000.00 | 1000.00 | 5.00 | 2026-10-01 | 2026-10-30 |
| 802 | Advanced Java | Programming | Suresh Rao | CLASSROOM | 25 | 15000.00 | 1500.00 | 10.00 | 2026-11-01 | 2026-11-25 |
| 803 | MySQL | Database | Priya Sharma | ONLINE | 15 | 7500.00 | 500.00 | 0.00 | 2026-10-05 | 2026-10-19 |
| 804 | Manual Testing | Testing | Neha Reddy | ONLINE | 20 | 9000.00 | 750.00 | 7.50 | 2026-11-10 | 2026-11-29 |
| 805 | Spring Boot | Framework | Arjun Das | CLASSROOM | 20 | 14000.00 | 1200.00 | 8.00 | 2026-12-01 | 2026-12-20 |

1. **TRN-I1:** Insert the Core Java course.
2. **TRN-I2:** Insert the Advanced Java and MySQL courses using one multi-row INSERT statement.
3. **TRN-I3:** Insert the Manual Testing course.
4. **TRN-I4:** Insert the Spring Boot course.
5. Insert one additional course with a different training mode.
6. Retrieve all course records.

---

# 10. Online Order Register

**Table:** `orders`

## Scenario

An e-commerce application needs a table to maintain customer orders, including order amounts, discounts, taxes, and order dates.

## Column Requirements

| Column | Data type | Description |
|---|---|---|
| `order_id` | `INT` | Numeric order identifier |
| `order_number` | `VARCHAR(20)` | Business order number |
| `customer_name` | `VARCHAR(100)` | Customer name |
| `customer_email` | `VARCHAR(120)` | Customer email |
| `product_name` | `VARCHAR(100)` | Ordered product |
| `quantity` | `INT` | Quantity ordered |
| `unit_price` | `DECIMAL(10,2)` | Price per unit |
| `total_amount` | `DECIMAL(12,2)` | Total amount before discount |
| `discount_amount` | `DECIMAL(10,2)` | Discount amount |
| `tax_amount` | `DECIMAL(10,2)` | Tax amount |
| `final_amount` | `DECIMAL(12,2)` | Final amount payable |
| `order_date` | `DATE` | Date on which order was placed |

## A. CREATE Exercises

1. **ORD-C1:** Create a table named `orders`.
2. Use `INT` for order ID and quantity.
3. Use `VARCHAR` for order number, customer details, and product name.
4. Use `DECIMAL` for all monetary amounts.
5. Use `DATE` for the order date.
6. Do not define any constraints.
7. Inspect the table structure using `DESCRIBE`.

## B. INSERT Exercises

Use the following sample data:

| Order ID | Order number | Customer | Email | Product | Quantity | Unit price | Total amount | Discount | Tax | Final amount | Order date |
|---:|---|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 901 | ORD-2026-001 | Arun Kumar | arun@example.test | Laptop | 1 | 55000.00 | 55000.00 | 2000.00 | 9540.00 | 62540.00 | 2026-09-01 |
| 902 | ORD-2026-002 | Priya Rao | priya@example.test | Wireless Mouse | 2 | 1200.00 | 2400.00 | 100.00 | 414.00 | 2714.00 | 2026-09-02 |
| 903 | ORD-2026-003 | Kiran Das | kiran@example.test | Office Chair | 1 | 8500.00 | 8500.00 | 500.00 | 1440.00 | 9440.00 | 2026-09-03 |
| 904 | ORD-2026-004 | Meena Sharma | meena@example.test | Printer | 2 | 14500.00 | 29000.00 | 1000.00 | 5040.00 | 33040.00 | 2026-09-05 |
| 905 | ORD-2026-005 | Rahul Verma | rahul@example.test | Notebook | 10 | 75.50 | 755.00 | 25.00 | 131.40 | 861.40 | 2026-09-06 |

1. **ORD-I1:** Insert the first order using an explicit column list.
2. **ORD-I2:** Insert the second and third orders using one multi-row INSERT statement.
3. **ORD-I3:** Insert the fourth order.
4. **ORD-I4:** Insert the fifth order.
5. Insert one additional order with decimal values in the unit price and final amount.
6. Retrieve all order records.

---

# Submission Checklist

[ ] All 10 tables were created successfully.
[ ] Only `INT`, `VARCHAR`, `DECIMAL`, and `DATE` data types were used.
[ ] No constraints were defined.
[ ] Appropriate `VARCHAR` lengths were selected.
[ ] Appropriate `DECIMAL` precision and scale were selected.
[ ] Date values were supplied in `YYYY-MM-DD` format.
[ ] Single-row INSERT statements were completed.
[ ] Multi-row INSERT statements were completed.
[ ] Explicit column lists were used in INSERT statements.
[ ] Decimal values were inserted correctly.
[ ] NULL values were inserted where appropriate.
[ ] All inserted records were verified using SELECT statements.

---

## Submission
1. Create a file and save all the SQL commands in it:
`your-name-sql-app-01-solution.sql`

2. Upload the file to the sql-app-01-solutions folder in the shared Google Drive:
`CDG-HYD-DA-026 -> Classroom Assignments -> sql-app-01-solutions`

---

## Prerequisites
1. MySQL Database Server 9.7.0
2. MySQL Workbench 8.0.47
