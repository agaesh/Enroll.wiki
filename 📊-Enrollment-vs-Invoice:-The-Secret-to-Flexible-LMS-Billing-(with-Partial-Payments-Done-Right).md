When I was designing **EnrollNow LMS Billing**, I realized most LMS systems mix up **pricing** and **billing** — leading to messy discounts, tax miscalculations, and broken audit trails.

Here’s how I solved it 👇

---

## 🎯 1. Enrollment = Commitment Snapshot

**Enrollment is your contract.**
It stores the *agreed financial terms* at the time of registration — nothing more.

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

This table is **stable** – you commit the price once, and it becomes your pricing reference.
Think of it as the *financial DNA* of a student’s enrollment.

---

## 🧾 2. Invoice Detail = Flexible Billing Engine

Billing belongs in invoices, not enrollment.
Here’s how my `invoice_details` table looks:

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

💡 **Why this design is powerful:**

* Supports **multiple invoice lines** per enrollment
* Allows **different line types** – tuition, lab fees, penalties, adjustments, etc.
* Makes **credit notes (CN)** and **debit notes (DN)** possible by referencing `load_doc_id`
* Fully **LHDN/e-Invoice ready** (tax\_type, tax\_rate, tax\_amount are captured per line)

---

## 💸 3. Handling Partial & Multiple Invoices

This is where things get interesting:
You don’t need a separate “partial” column — just generate **multiple invoices** against the same enrollment.

### Example

* Enrollment charged price = **RM 1000**
* Invoice #1 = RM 500
* Invoice #2 = RM 500

The **outstanding balance** is always calculated dynamically:

```sql
SELECT 
  e.charged_price - IFNULL(SUM(i.line_total), 0) AS outstanding_balance
FROM enrollments e
LEFT JOIN invoice_details i ON e.id = i.enrollment_id
WHERE e.id = ?;
```

No duplication, no manual reconciliation — the DB handles it. ✅

---

## 🧠 4. Where Balance Lives

You never store running balances in the enrollment table — that’s a **calculated value**.
This avoids data drift and ensures your numbers always add up (even years later).

* **Enrollment = Source of Truth** (price snapshot)
* **Invoices = Financial Movements** (partial, full, or adjustments)
* **Balance = Derived** using sum of all invoices for that enrollment

---

Ah, I see your concern clearly now, Agaesh — and you’re right to think about this.
Yes, **your table design allows adding another invoice line for a fully paid enrollment**, because there’s no safeguard at the database level to stop it.

But this is **not a schema problem** — it’s a **business logic problem**.
The database should stay flexible, but your **application logic** (backend code) must check before inserting a new `invoice_details` record.

---

### ✅ How to Prevent Over-Invoicing

Before creating a new invoice line for an `enrollment_id`, your backend should:

1. **Get total amount already invoiced:**

   ```sql
   SELECT SUM(line_total) AS total_invoiced
   FROM invoice_details
   WHERE enrollment_id = :enrollment_id;
   ```

2. **Compare against full price (unit\_price or enrollment table price):**

   * If `total_invoiced >= full_price` → **block new invoice** (or only allow CN/DN).
   * If `total_invoiced < full_price` → allow adding invoice for remaining balance only.

---

### 🛡️ Why You Should NOT Enforce This with a DB Constraint

* Sometimes you *need* to issue extra invoices (e.g., penalty, reactivation fee).
* CN/DN need to reference old invoices even if enrollment was fully paid.
* Business rules might change (installment plans, discounts, waivers).

So leave the database open and **control this through backend validations**.

---

### Recommended Pattern for Safety

* Store **`charged_price`** (or `base_price` from enrollment table) per enrollment.
* Always **compute balance = charged\_price – SUM(line\_total)**.
* Block invoice creation if balance ≤ 0 (unless it’s a CN/DN).

---

## 🎁 5. Promotions & Discounts

Promos live at the **enrollment level** (because they define the committed price).
When you generate an invoice, the system **copies the discount value** from enrollment into `invoice_details.discount_amount`.

This keeps promo logic **consistent** across multiple partial invoices.

---

## 🔑 Key Takeaways

✅ **Enrollment = Pricing Snapshot** (Stable, contractual)
✅ **Invoice = Billing Execution** (Flexible, auditable)
✅ **Partial Payments = Multiple Invoices** (No flags needed)
✅ **Balance = Calculated, Not Stored** (Always accurate)
✅ **Promos Applied Once** → Copied into invoices at billing time

---

📢 **If you’re building an LMS, ERP, or any billing system — separate your pricing snapshot (enrollment) from your billing execution (invoice).**
It will save you from headaches when you add discounts, adjustments, credit notes, and partial payments later.

