# 🏗️ How I Designed EnrollNow LMS Billing

When I was designing **EnrollNow LMS Billing**, I faced a problem most LMS systems have — they mix up **pricing** and **billing**.
This creates messy discount handling, broken tax calculations, and terrible audit trails.

I didn’t want that.
I wanted something clean, auditable, and future-proof.
Here’s why I built it the way I did 👇

---

## 🎯 1. Enrollment = Commitment Snapshot

For me, **enrollment is a commitment**.
It represents the *financial agreement* at the moment a student registers — and that needs to stay stable.

That’s why I designed my `enrollments` table to **lock in the financial terms**:

```sql
CREATE TABLE enrollments (
  id INT PRIMARY KEY AUTO_INCREMENT,
  student_id INT NOT NULL,
  course_id INT NOT NULL,
  semester_id INT NOT NULL,
  enrollment_date DATE DEFAULT CURRENT_DATE,
  status VARCHAR(20) DEFAULT 'Active',
  -- Financial Snapshot
  base_price DECIMAL(10,2) NOT NULL,
  discount_amount DECIMAL(10,2) DEFAULT 0.00,
  charged_price DECIMAL(10,2) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

This is my **source of truth**.
I commit the price once, and that becomes my pricing reference forever — even years later.

---

## 🧾 2. Invoice Detail = Flexible Billing Engine

I wanted **billing** to be completely independent.
That’s why my `invoice_details` table is all about **financial movements**, not commitments:

```sql
CREATE TABLE invoice_details (
  id INT PRIMARY KEY AUTO_INCREMENT,
  doc_id INT NOT NULL,
  enrollment_id INT NOT NULL,
  load_doc_id INT NULL,
  line_type ENUM('course_fee','lab_fee','material_fee','penalty','adjustment','other') DEFAULT 'course_fee',
  description VARCHAR(255),
  unit_price DECIMAL(10,2) NOT NULL,
  discount_amount DECIMAL(10,2) DEFAULT 0.00,
  tax_type VARCHAR(20) NOT NULL DEFAULT 'SST',
  tax_rate DECIMAL(5,2) NOT NULL DEFAULT 6.00,
  tax_amount DECIMAL(10,2) NOT NULL,
  subtotal DECIMAL(10,2),
  line_total DECIMAL(10,2) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Why this is powerful:

* I can have **multiple invoice lines** per enrollment
* I can mix **different line types** — course fees, lab fees, penalties, adjustments
* I can handle **credit notes (CN)** and **debit notes (DN)** by referencing `load_doc_id`
* I capture **tax per line** — fully e-Invoice/LHDN ready

---

## 💸 3. Partial & Multiple Invoices = Simple

I didn’t want a “partial flag.”
If a student pays in installments, I just issue **multiple invoices**.

Example:

* Enrollment charged price = **RM 1000**
* Invoice 1 = RM 500
* Invoice 2 = RM 500

And I always calculate the outstanding balance dynamically:

```sql
SELECT 
  e.charged_price - IFNULL(SUM(i.line_total), 0) AS outstanding_balance
FROM enrollments e
LEFT JOIN invoice_details i ON e.id = i.enrollment_id
WHERE e.id = ?;
```

No data duplication. No manual reconciliation.
The database always tells me what’s left to pay.

---

## 🧠 4. Balance = Derived, Not Stored

I made a rule:

> **Never store running balances in the enrollment table.**

Why?
Because stored balances drift over time.
Instead, I derive them on the fly — so my numbers always add up, even years later.

---

## 🛡️ 5. Preventing Over-Invoicing

Of course, I worried:
“What if someone tries to create another invoice after the course is fully paid?”

Instead of adding hard constraints in the DB (which would block legitimate adjustments),
I handle it in the **backend logic**:

* Before adding a new invoice line, I sum up all previous `line_total` for the enrollment
* If it equals or exceeds the `charged_price`, I block it (unless it’s CN/DN)

This keeps my database flexible but still enforces business rules.

---

## 🎁 6. Promotions & Discounts

Promotions live at **enrollment level** — because that’s where the price is committed.
When I generate invoices, I just copy the discount into `invoice_details.discount_amount`.
This way, discounts stay consistent across partial invoices.

---

## 🔑 Key Lessons I Learned

✅ **Enrollment = Pricing Snapshot** (stable, contractual)
✅ **Invoice = Billing Execution** (flexible, auditable)
✅ **Partial Payments = Multiple Invoices** (no special flags)
✅ **Balance = Calculated, Not Stored** (always accurate)
✅ **Promos Applied Once** → copied at billing time

---

This approach made my billing engine **clean, auditable, and future-proof**.
No more broken reconciliations, no more tax miscalculations.
Everything just works — and stays correct even years down the line.

---