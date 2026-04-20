# 🧾 SAP MM Procure-to-Pay (P2P) Simulation in Python

This project is a **complete, end-to-end simulation of the SAP Materials Management (MM) Procure-to-Pay cycle**, built entirely in Python.

Instead of just explaining theory, this code *acts like a mini SAP system* — showing how procurement, inventory, finance, and accounting are all connected in a real business.

---

## 💡 What This Project Does

It simulates the full purchasing lifecycle step-by-step:

```
PR → RFQ → PO → GR → Invoice (MIRO) → Payment (F-53) → Ledger Close
```

Each step behaves like actual SAP transactions (T-Codes), including:

* Document creation
* Approval workflows
* Stock updates
* 3-way matching
* Financial postings
* Ledger balancing

---

## 🏢 Business Context

* Company: **KIIT Industries Ltd.**
* Domain: Manufacturing (Raw Material Procurement)
* Example Material: Steel Rods
* Vendor: XYZ Traders

The system mimics how a real company buys materials, verifies invoices, and makes payments — while automatically updating accounting records.

---

## ⚙️ Key Features

### 🔹 1. SAP-like Structure

The code models real SAP master data:

* Company Code
* Plant
* Storage Location
* Vendor
* Material
* Purchasing Org & Group

---

### 🔹 2. Full Procurement Flow

#### 🟢 Purchase Requisition (ME51N)

* Internal demand is created
* No financial impact yet

#### 🟡 RFQ & Vendor Selection (ME41 / ME47 / ME49)

* Multiple vendor quotes simulated
* Best vendor selected based on price

#### 🔵 Purchase Order (ME21N)

* Auto pricing from info record
* Approval workflow:

  * ₹1L+ → Purchase Manager
  * ₹5L+ → CFO

---

### 📦 3. Goods Receipt (MIGO)

* Updates warehouse stock
* Automatically posts accounting entries:

  * Stock Account (Dr)
  * GR/IR Clearing (Cr)

---

### 🧾 4. Invoice Verification (MIRO)

* Performs **3-way match**:

  * PO ↔ GR ↔ Invoice
* Checks:

  * Price tolerance (±2%)
  * Quantity match

👉 If mismatch:

* Invoice is **BLOCKED**

👉 If matched:

* Liability is created in Finance

---

### 💰 5. Vendor Payment (F-53)

* Clears vendor dues
* Updates:

  * Bank Account
  * Vendor Ledger

---

### 📊 6. General Ledger (FBL1N / FBL3N)

* Complete audit trail
* Tracks all financial postings
* Ensures:

```
Total Debit = Total Credit ✅
```

---

## 🧠 Why This Project Is Useful

This is not just code — it helps you **understand SAP practically**:

* How departments interact (MM + FI)
* How transactions affect accounting
* What happens behind each SAP T-Code
* How real business processes flow end-to-end

Perfect for:

* 📚 Students (ERP / SAP / Supply Chain)
* 💼 Interview preparation
* 🧪 Concept visualization

---

## 🚀 How to Run

```bash
python p2p_system.py
```

That’s it.

The program will automatically execute the full cycle and print:

* All steps
* Documents
* Ledger entries
* Final audit result

---

## 📁 Project Structure (Conceptual)

* `Master Data` → Company, Vendor, Material
* `Documents` → PR, RFQ, PO, GR, Invoice, Payment
* `Engine` → Controls full workflow
* `Ledger` → Tracks all accounting entries

---

## 🔍 Example Flow Output

You’ll see structured logs like:

* Vendor comparison table
* PO approval messages
* Stock updates
* 3-way match results
* Ledger summary

Everything is printed clearly to mimic SAP screens.

---

## 🧩 Core Concepts Implemented

* Object-Oriented Design (Dataclasses)
* Business Process Simulation
* Financial Accounting Logic
* Approval Workflows
* Exception Handling (Invoice blocking)
* Audit Trail Generation

---

## 📌 Final Note

This project is a **learning-oriented SAP simulator**, not a replacement for SAP itself.

But if you understand this code, you’ll understand:

> *how SAP actually works behind the scenes.*

---

## 👤 Author

**Somali Paul**
B.Tech CSE

---
