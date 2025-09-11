
This wiki documents the **invoice header structure** for the EnrollNow project, aligned with **LHDN compliance**. The same table design supports **Invoice, CN, DN, and Payment**.

---

## 🎯 Purpose

* Maintain a **single source of truth** for all financial documents.
* Ensure **LHDN-compliant** audit trail.
* Link related documents (CN/DN) using `reference_doc_id`.
* Allow multi-currency and traceable user actions.

---

## 📑 Table Definition

```sql
CREATE TABLE invoice_header (
    id INT IDENTITY(1,1) PRIMARY KEY,                      -- 🔑 Primary Key
    doc_no NVARCHAR(50) NOT NULL UNIQUE,                  -- 📄 Unique Document Number
    doc_type NVARCHAR(20) NOT NULL                        -- 🏷️ 'INV','CN','DN','PAY'
        CHECK (doc_type IN ('INV','CN','DN','PAY')),
    doc_date DATE NOT NULL,                               -- 📅 Official Issue Date

    customer_id INT NOT NULL,                             -- 👤 FK to Customer/Student

    currency_code NVARCHAR(10) NOT NULL,                  -- 💱 MYR, USD, etc.
    exchange_rate DECIMAL(18,6) NULL,                     -- 🔄 FX Rate to Base Currency
    payment_terms NVARCHAR(50) NULL,                      -- 💳 NET 30, CASH, etc.

    due_date DATE NULL,                                   -- 📆 Optional: Aging Tracking
    posting_date DATE NULL,                               -- 📌 When Document is Posted

    status NVARCHAR(20) NOT NULL DEFAULT 'DRAFT'          -- 🚦 Draft/Posted/Paid/Cancelled
        CHECK (status IN ('DRAFT','POSTED','PAID','CANCELLED')),
    remark NVARCHAR(255) NULL,                            -- 📝 Free Notes

    reference_doc_id INT NULL,                            -- 🔗 FK for CN/DN Linking

    create_date DATETIME NOT NULL DEFAULT GETDATE(),       -- 🕒 Created Timestamp
    create_by NVARCHAR(50) NOT NULL,                      -- 👨‍💻 Created By
    update_date DATETIME NULL,                            -- 🔄 Last Update Timestamp
    update_by NVARCHAR(50) NULL,                          -- 👨‍💻 Last Updated By

    CONSTRAINT FK_invoice_header_customer FOREIGN KEY (customer_id)
        REFERENCES customer(id),

    CONSTRAINT FK_invoice_header_reference FOREIGN KEY (reference_doc_id)
        REFERENCES invoice_header(id)
);
```

---

## 🏗️ Design Decisions

* **Single Table** handles Invoice, CN, DN, and Payment.
* **No amount fields** in header → amounts come from details for consistency.
* **Enum-like constraints** for `doc_type` and `status` to enforce data integrity.
* **Reference linking** allows proper CN/DN relationships.
* **Audit fields** (`create_by`, `update_by`, dates) for traceability.

---

## 🧪 Sample Inserts

```sql
-- Sample Invoice
INSERT INTO invoice_header (doc_no, doc_type, doc_date, customer_id, currency_code, payment_terms, create_by)
VALUES ('INV-2025-0001', 'INV', GETDATE(), 101, 'MYR', 'NET 30', 'system');

-- Sample Credit Note referencing Invoice
INSERT INTO invoice_header (doc_no, doc_type, doc_date, customer_id, currency_code, reference_doc_id, create_by)
VALUES ('CN-2025-0001', 'CN', GETDATE(), 101, 'MYR', 1, 'system');

-- Sample Debit Note referencing Invoice
INSERT INTO invoice_header (doc_no, doc_type, doc_date, customer_id, currency_code, reference_doc_id, create_by)
VALUES ('DN-2025-0001', 'DN', GETDATE(), 101, 'MYR', 1, 'system');
```

---

## ✅ Key Benefits

* **LHDN-compliant** (doc\_no, doc\_date, customer details, traceability)
* **Scalable** (supports CN/DN/Payment without separate tables)
* **Clean & Consistent** — header stores metadata, details store amounts.

---

💡 **Tip:** Keep `customer` table updated with student's name, address, and TIN — this keeps your header table lean and normalized.
