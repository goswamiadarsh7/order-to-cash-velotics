# Project 4 — Order-to-Cash Cycle Execution: Velotics Inc.

## SAP Supply Chain Portfolio | Project 4 of 5

---

## 📋 Overview

Executed an end-to-end Order-to-Cash (O2C) cycle in a live SAP S/4HANA Cloud environment for customer Silverstar Corp. ($45,000 USD), spanning Sales & Distribution (SD), Materials Management (MM), and Financial Accounting (FI) on Company Code 1710. The cycle produced a fully traceable chain across eight SAP documents and included handling a real-world billing correction.

---

## 🎯 Objectives

- Execute a complete O2C cycle from sales order to customer payment clearing
- Demonstrate SD–MM–FI cross-module integration in SAP S/4HANA
- Handle a real-world exception (billing correction with automatic FI reversal)
- Verify the complete document flow using SAP Process Flow view

---

## 📄 Document Chain

| Step | Process | SAP Module |
|------|---------|------------|
| 1 | Sales Order Creation | SD |
| 2 | Outbound Delivery | SD / MM |
| 3 | Picking & Packing | MM |
| 4 | Goods Issue (auto-booking COGS, relieving inventory) | MM / FI |
| 5 | Billing Document | SD / FI |
| 6 | Billing Correction (cancel & reissue with FI reversal) | SD / FI |
| 7 | Customer Receivable Posting | FI |
| 8 | Incoming Payment — Balance cleared to **$0.00 USD** | FI |

**Total Documents:** 8 linked SAP documents in a fully traceable chain

---

## 💡 Exception Handling

During the cycle, a billing correction was required. This involved:
- Cancelling the original billing document
- Automatic FI reversal of the cancelled invoice
- Reissuing a corrected billing document
- Verifying the complete document flow in SAP Process Flow view

This demonstrates practical competency in handling real-world exceptions, not just textbook processes.

---

## 📂 Deliverables

| File | Description |
|------|-------------|
| `O2C_Cycle_Documentation.pptx` | Full O2C documentation with SAP screenshots and document flow |
| `screenshots/` | SAP screenshots for each step including Process Flow view |

---

## 🔧 Tools & Environment

- **System:** SAP S/4HANA Cloud Public Edition 2602
- **Company Code:** 1710 — Velotics Inc.
- **Plant:** 1710 — Plant 1 US
- **Customer:** Silverstar Corp.
- **Order Value:** $45,000 USD
- **SAP Modules:** SD, MM, FI
- **SAP Apps:** Create Sales Orders, Create Outbound Deliveries, Post Goods Issue, Create Billing Documents, Post Incoming Payments

---

## 👤 Author

**Adarsh Puri Goswami**
MBA in Supply Chain Management — University of East London
[LinkedIn](https://www.linkedin.com/in/adarsh-goswami-0a1801201/) | goswamiadarsh7@gmail.com
