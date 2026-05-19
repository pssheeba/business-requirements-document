# Business Requirements Document (BRD)
## Inventory Management System Modernization
### LinenPro Services — Internal Operations

---

| Field | Details |
|---|---|
| **Document Title** | Inventory Management System Modernization |
| **Project Name** | LinenPro IMS Upgrade |
| **Version** | 1.0 |
| **Status** | Draft |
| **Prepared By** | Pauline Sheeba, Business Analyst |
| **Date** | May 2026 |
| **Department** | Operations & Supply Chain |

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Business Objectives](#2-business-objectives)
3. [Scope](#3-scope)
4. [Stakeholders](#4-stakeholders)
5. [Current State — As-Is Process](#5-current-state--as-is-process)
6. [Future State — To-Be Process](#6-future-state--to-be-process)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Assumptions & Constraints](#9-assumptions--constraints)
10. [Risks & Mitigation](#10-risks--mitigation)
11. [Success Metrics & KPIs](#11-success-metrics--kpis)
12. [Approval Sign-Off](#12-approval-sign-off)

---

## 1. Executive Summary

LinenPro Services is a regional linen supply and laundry services company serving hotels, hospitals, and restaurants across Pennsylvania. The company currently manages inventory — including bed linens, towels, uniforms, and table linens — using a combination of paper-based logs and disconnected Excel spreadsheets maintained by individual warehouse staff.

This manual process results in frequent stock discrepancies, delayed order fulfillment, and an inability to generate real-time inventory reports for leadership decision-making.

This Business Requirements Document outlines the requirements for modernizing LinenPro's inventory management system by implementing a centralized, digital Inventory Management System (IMS). The new system will provide real-time stock visibility, automated reorder triggers, and integrated reporting to support operational efficiency and cost reduction.

---

## 2. Business Objectives

The following business objectives have been identified by senior leadership and operations management:

| # | Objective | Priority |
|---|---|---|
| BO-01 | Eliminate manual paper-based inventory tracking | High |
| BO-02 | Achieve real-time visibility into stock levels across all warehouse locations | High |
| BO-03 | Reduce inventory discrepancy rate by at least 40% within 6 months of go-live | High |
| BO-04 | Automate low-stock alerts and reorder triggers to reduce stockouts | Medium |
| BO-05 | Enable leadership to access inventory performance dashboards without manual reporting | Medium |
| BO-06 | Reduce time spent on monthly inventory reconciliation from 3 days to less than 4 hours | High |
| BO-07 | Ensure system compliance with data retention and audit trail requirements | Medium |

---

## 3. Scope

### 3.1 In-Scope
- Digital inventory tracking for all linen product categories (bed, bath, table, uniforms)
- Real-time stock level monitoring across 2 warehouse locations
- Automated low-stock alerts and reorder notifications via email
- Barcode/QR code scanning integration for stock check-in and check-out
- Role-based user access (Admin, Warehouse Staff, Manager, Read-Only)
- Reporting and dashboard module (daily, weekly, monthly inventory reports)
- Integration with existing customer order management system
- Staff training and change management support (4 weeks)
- Data migration from existing Excel files into the new system

### 3.2 Out-of-Scope
- Payroll or HR system integration
- Customer-facing portal or client login access
- Delivery route management or logistics tracking
- Laundry processing workflow automation
- Mobile application development (Phase 2 consideration)

---

## 4. Stakeholders

| Role | Name / Title | Responsibility | Involvement |
|---|---|---|---|
| **Project Sponsor** | VP of Operations | Final approval, funding authorization | Low — milestone reviews |
| **Business Owner** | Director of Warehouse Operations | Subject matter expert, process owner | High — weekly meetings |
| **Business Analyst** | Pauline Sheeba | Requirements gathering, documentation, UAT coordination | High — daily |
| **IT Lead** | Systems Administrator | Technical architecture, system configuration | High — daily |
| **Warehouse Manager** | Floor Operations Manager | Process validation, staff coordination | High — weekly |
| **Finance Analyst** | Finance Department | Budget tracking, ROI analysis | Medium — bi-weekly |
| **End Users** | Warehouse Staff (12 employees) | System users, UAT participants | Medium — training & UAT |
| **Vendor** | IMS Software Provider (TBD) | System implementation and support | High — implementation phase |

---

## 5. Current State — As-Is Process

### 5.1 Process Description

The current inventory management process at LinenPro is entirely manual and fragmented across three systems: paper log sheets, individual Excel workbooks maintained per warehouse employee, and a shared network drive folder with no version control.

**Key Pain Points Identified:**

| Pain Point | Impact | Frequency |
|---|---|---|
| Stock counts done manually twice per week | 6–8 hours of staff labor per week | Ongoing |
| No central system — each staff maintains their own log | Data inconsistencies and duplication | Daily |
| Inventory discrepancies discovered only during monthly reconciliation | Delayed corrective action, customer order delays | Monthly |
| No automated reorder alerts — purchasing triggered by memory or observation | Stockouts averaging 3–4 times per month | Monthly |
| Leadership reports compiled manually from multiple Excel files | 3 full days of analyst time per month | Monthly |
| No audit trail for stock movement | Unable to investigate loss or discrepancy root cause | As needed |

### 5.2 As-Is Process Flow

```
[Linen Arrives at Warehouse]
        ↓
[Staff manually counts and records in paper log]
        ↓
[Staff transfers paper data into personal Excel sheet]
        ↓
[Manager collects Excel files from all staff (email)]
        ↓
[Manager manually consolidates into master spreadsheet]
        ↓
[Discrepancies identified — no audit trail to resolve]
        ↓
[Monthly report manually created and emailed to leadership]
        ↓
[Leadership makes decisions based on 2–4 week old data]
```

> 📌 *See `/diagrams/as-is-process-flow.png` for the visual process map.*

---

## 6. Future State — To-Be Process

### 6.1 Process Description

The modernized IMS will provide a single, centralized digital platform where all inventory movement is tracked in real time using barcode scanning. Stock levels will update automatically, reorder alerts will trigger without manual intervention, and leadership will access live dashboards at any time without analyst compilation effort.

### 6.2 To-Be Process Flow

```
[Linen Arrives at Warehouse]
        ↓
[Staff scans barcode using handheld scanner or tablet]
        ↓
[IMS automatically updates stock count in real time]
        ↓
[System checks against minimum threshold levels]
        ↓
[If below threshold → automated reorder alert sent to Purchasing]
        ↓
[Manager reviews live dashboard — no manual consolidation needed]
        ↓
[Leadership accesses real-time reports anytime via dashboard]
        ↓
[Monthly audit report auto-generated by system]
```

> 📌 *See `/diagrams/to-be-process-flow.png` for the visual process map.*

### 6.3 Key Improvements Summary

| Area | As-Is | To-Be | Improvement |
|---|---|---|---|
| Stock count method | Manual / paper | Barcode scan | 80% time reduction |
| Data visibility | Weekly at best | Real-time | Immediate |
| Reorder process | Manual / memory | Automated alerts | Eliminates stockouts |
| Leadership reporting | 3 days/month | On-demand dashboard | 3 days → 0 days |
| Discrepancy detection | Monthly | Real-time | 30-day gap eliminated |
| Audit trail | None | Full system log | Complete traceability |

---

## 7. Functional Requirements

### 7.1 Inventory Tracking

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-01 | The system shall allow warehouse staff to check-in received linen inventory using barcode or QR code scanning | Must Have | Warehouse Manager |
| FR-02 | The system shall allow warehouse staff to check-out inventory assigned to customer orders | Must Have | Warehouse Manager |
| FR-03 | The system shall display current stock levels for all product categories in real time | Must Have | Director of Operations |
| FR-04 | The system shall maintain a complete audit log of all stock movements, including user, timestamp, and quantity | Must Have | Finance / Compliance |
| FR-05 | The system shall support multiple warehouse locations with location-specific stock views | Must Have | IT Lead |
| FR-06 | The system shall allow manual stock adjustment with mandatory reason code entry | Should Have | Warehouse Manager |

### 7.2 Alerts & Notifications

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-07 | The system shall automatically trigger a low-stock email alert when any item falls below a configurable minimum threshold | Must Have | Director of Operations |
| FR-08 | The system shall send a daily inventory summary email to managers at 7:00 AM | Should Have | Operations Manager |
| FR-09 | The system shall notify the Purchasing team when a reorder point is reached for any SKU | Must Have | Finance Analyst |

### 7.3 Reporting & Dashboard

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-10 | The system shall provide a real-time dashboard showing total inventory value, stock by category, and low-stock items | Must Have | VP of Operations |
| FR-11 | The system shall generate daily, weekly, and monthly inventory reports in PDF and Excel format | Must Have | Finance Analyst |
| FR-12 | The system shall provide a variance report comparing physical counts to system counts | Must Have | Business Analyst |
| FR-13 | The system shall allow users to filter reports by date range, product category, and warehouse location | Should Have | Operations Manager |

### 7.4 User Management

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-14 | The system shall support role-based access control with at least 4 roles: Admin, Manager, Warehouse Staff, Read-Only | Must Have | IT Lead |
| FR-15 | The system shall require unique login credentials for every user | Must Have | IT / Security |
| FR-16 | The system shall lock accounts after 5 consecutive failed login attempts | Should Have | IT / Security |

---

## 8. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | **Performance** | System shall load any dashboard or report within 5 seconds under normal operating conditions |
| NFR-02 | **Availability** | System shall maintain 99.5% uptime during business hours (6:00 AM – 10:00 PM EST) |
| NFR-03 | **Scalability** | System shall support up to 50 concurrent users without performance degradation |
| NFR-04 | **Security** | All data transmissions shall be encrypted using TLS 1.2 or higher |
| NFR-05 | **Data Retention** | System shall retain all inventory transaction records for a minimum of 7 years |
| NFR-06 | **Usability** | New warehouse staff shall be able to perform core functions (scan, check-in, check-out) after 2 hours of training |
| NFR-07 | **Compatibility** | System shall be accessible via standard web browser (Chrome, Edge, Firefox) and compatible with Windows 10+ |
| NFR-08 | **Integration** | System shall integrate with the existing customer order management system via REST API |
| NFR-09 | **Backup** | System data shall be backed up automatically every 24 hours with recovery point objective (RPO) of 24 hours |

---

## 9. Assumptions & Constraints

### 9.1 Assumptions

- All warehouse locations have reliable internet connectivity (minimum 25 Mbps)
- Barcode/QR scanners or tablets will be procured as part of this project budget
- Existing Excel inventory data from the past 2 years will be migrated into the new system
- Key stakeholders will be available for requirements validation and UAT sessions
- The vendor will provide system training materials and go-live support
- Staff are willing and able to adopt the new system with appropriate training

### 9.2 Constraints

| Constraint | Description |
|---|---|
| **Budget** | Total implementation budget not to exceed $85,000 including software licensing, hardware, and training |
| **Timeline** | System must be live within 6 months of project kick-off |
| **Resources** | IT team capacity is limited to 20 hours/week during implementation |
| **Compliance** | System must comply with Pennsylvania data retention laws for financial records |
| **Vendor** | Vendor must provide a cloud-hosted (SaaS) solution — no on-premise servers |

---

## 10. Risks & Mitigation

| ID | Risk | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|---|
| R-01 | Staff resistance to adopting new system | Medium | High | Change management plan, hands-on training, champion program |
| R-02 | Data migration errors from Excel to IMS | High | High | Run parallel systems for 30 days post go-live; validate all records |
| R-03 | Vendor delays in implementation | Medium | High | Define milestone-based contract with penalties for delays |
| R-04 | Budget overrun | Low | Medium | Weekly budget tracking; define change control process for scope additions |
| R-05 | Integration failures with existing order system | Medium | High | Conduct API integration testing in UAT environment before go-live |
| R-06 | Internet connectivity issues at warehouse | Low | High | Identify offline/backup scanning mode as contingency |

---

## 11. Success Metrics & KPIs

The following KPIs will be used to measure the success of the IMS implementation 6 months after go-live:

| KPI | Baseline (Current) | Target | Measurement Method |
|---|---|---|---|
| Inventory discrepancy rate | ~15% monthly | ≤ 9% (40% reduction) | Monthly variance report |
| Time to generate monthly inventory report | 3 days | ≤ 4 hours | Time tracking log |
| Stockout incidents per month | 3–4 | 0–1 | Operations incident log |
| Manual data entry hours per week | 6–8 hours | ≤ 1 hour | Staff time log |
| Leadership dashboard access | Once/month (manual) | On-demand, real-time | System access logs |
| User adoption rate | N/A | ≥ 90% of staff actively using system | System login analytics |

---

## 12. Approval Sign-Off

By signing below, stakeholders confirm they have reviewed and approved this Business Requirements Document.

| Role | Name | Signature | Date |
|---|---|---|---|
| Project Sponsor (VP Operations) | | | |
| Business Owner (Director, Warehouse Ops) | | | |
| Business Analyst | Pauline Sheeba | | May 2026 |
| IT Lead | | | |
| Finance Analyst | | | |

---

*This document is version-controlled. Any changes after sign-off must go through the formal Change Request process.*

---

**Document History**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | April 2026 | Pauline Sheeba | Initial draft |
| 1.0 | May 2026 | Pauline Sheeba | Incorporated stakeholder feedback; finalized for review |
