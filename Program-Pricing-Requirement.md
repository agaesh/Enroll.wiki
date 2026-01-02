# Program Pricing Requirement & History Management

## Purpose
The Program Pricing system defines how course and resource fees are managed, tracked, and versioned. The system must handle:

- Flat course fees
- Resource-based fees (labs, exams, materials)
- Price changes over time
- Full historical tracking

This ensures **billing accuracy**, **auditability**, and **immutability of past charges**.

---

## Problem Statement
Pricing is not static. Over time:

- Course flat fees may increase or decrease
- Lab fees may change
- Resource fees may be added, removed, or updated

Overwriting pricing records leads to:

- Incorrect student billing
- Broken financial reports
- Loss of audit trail

**Solution:** Preserve pricing history via versioned records.

---

## Design Principles
1. Prices are **time-based facts**
2. **Historical prices are never overwritten**
3. Every price change creates a **new record**
4. Historical prices must always be queryable
5. **Pricing setup is separate from enrollment records**

---

## Pricing Scope
The system supports:

- Flat course fees
- Lab fees
- Resource/material fees
- Exam fees
- Any additional chargeable items

All fees follow the **same versioning rules**.

---

## ProgramPricing Table
The **ProgramPricing** table stores all pricing types and maintains a complete history.

```sql
CREATE TABLE ProgramPricing (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    ProgramID INT NOT NULL,                 -- Reference to the program the price belongs to
    PricingScope VARCHAR(20) NOT NULL,      -- Indicates what the price applies to: COURSE or RESOURCE
    ScopeReferenceID INT NOT NULL,          -- References ProgramCourse or ProgramResource
    PricingType VARCHAR(20) NOT NULL,       -- Type of fee: FLAT, LAB, EXAM, MATERIAL, etc.
    Price DECIMAL(10,2) NOT NULL,           -- Monetary value of the charge
    IsMandatory BOOLEAN DEFAULT TRUE,       -- Indicates if the fee is compulsory
    EffectiveFrom DATE NOT NULL,            -- Date the price becomes valid
    EffectiveTo DATE DEFAULT NULL,          -- Date the price expires (NULL = active/current)
    CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP -- Timestamp of record creation
);
