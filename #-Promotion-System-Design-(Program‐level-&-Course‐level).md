## Overview

This design supports **both program-level and course-level promotions** without duplication.
It uses **two tables**:

* `promotion` – defines the promotion itself
* `promotion_setup` – links promotions to courses or programs

This structure allows:

* One promotion to apply to **multiple courses or programs**
* Course-level and program-level discounts to coexist cleanly
* Easy future extension (stacking rules, priorities, etc.)

---

## 1. Promotion Schema

Stores the **core details** of each promotion.

### Table: `promotion`

```sql
CREATE TABLE promotion (
    promotion_id INT AUTO_INCREMENT PRIMARY KEY,
    promotion_name VARCHAR(255) NOT NULL,
    description TEXT,
    promotion_scope ENUM('Course', 'Program') NOT NULL,
    discount_type ENUM('Percentage', 'Flat') NOT NULL,
    discount_value DECIMAL(10,2) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);
```
---

## 2. Promotion Setup Schema

Links promotions to **specific courses or programs**.

### Table: `promotion_setup`

```sql
CREATE TABLE programcourse_promotion (
    setup_id INT AUTO_INCREMENT PRIMARY KEY,
    promotion_id INT NOT NULL,
    course_or_program_id INT NOT NULL,
    type ENUM('Course', 'Program') NOT NULL,
    additional_notes TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_promotion
        FOREIGN KEY (promotion_id)
        REFERENCES promotion(promotion_id)
        ON DELETE CASCADE,
    UNIQUE (promotion_id, course_or_program_id, type)
);
```

---

## How It Works

### Program-level Promotion

* `type = 'Program'`
* Promotion is linked to a **program**
* Discount applies automatically to **all courses under that program**

### Course-level Promotion

* `type = 'Course'`
* Promotion is linked to **specific courses only**
* No impact on other courses in the same program

---

## Example Data

### `promotion`

```sql
INSERT INTO promotion
(promotion_name, promotion_scope, discount_type, discount_value, start_date, end_date, active)
VALUES
('Early Bird 10%', 'Program', 'Percentage', 10.00, '2025-01-01', '2025-03-01', 1),
('Elective Discount', 'Course', 'Flat', 50.00, '2025-01-01', '2025-02-15', 1);
```

---

### `promotion_setup`

```sql
INSERT INTO promotion_setup
(promotion_id, course_or_program_id, type, additional_notes)
VALUES
(1, 101, 'Program', 'Full diploma program'),
(2, 501, 'Course', 'Under-enrolled elective');
```

---

## Benefits of This Design

* Clean separation of **promotion definition** and **application**
* No data duplication
* Flexible and scalable
* Easy to query and maintain
* Supports future rules (priority, stacking, exclusions)
