# Software portfolio and 15 case studies

**Nitish Kumar Singh** · [GitHub profile](https://github.com/nitish1112)

Explore mobile and web workflows through short product walkthroughs and fictional examples. Several studies cover different roles, versions or screens of the same product. The examples illustrate what to test and do not report production results.

| Area | Case studies |
| --- | --- |
| HR and recruitment | [Workforce management](#workforce-management) · [Employee leave and attendance review](#employee-leave-and-attendance-review) · [Recruitment workflow tracker](https://github.com/nitish1112/recruitment-showcase) |
| Finance | [Invoice and payment management](https://github.com/nitish1112/invoicing-showcase) |
| Food ordering | [Guest browsing](https://github.com/nitish1112/guest-browsing-showcase) · [Cart review](https://github.com/nitish1112/customer-cart-showcase) · [Order tracking](https://github.com/nitish1112/order-progress-showcase) |
| Merchant and delivery | [Merchant catalogue and order management](#merchant-catalogue-and-order-management) · [Delivery partner app](https://github.com/nitish1112/rider-app-showcase) |
| Restaurant operations | [Restaurant operations ERP](https://github.com/nitish1112/operations-erp-showcase) · [Restaurant POS and kitchen handoff](#restaurant-pos-and-kitchen-handoff) |
| Retail | [Quick sales and receipts on mobile](#quick-sales-and-receipts-on-mobile) · [Retail billing and customer credit on the web](#retail-billing-and-customer-credit-on-the-web) |
| Websites | [Interactive café menu](https://github.com/nitish1112/cafe-menu-showcase) · [Artist portfolio and booking](https://github.com/nitish1112/artist-portfolio-showcase) |

## Workforce management

**Next.js · NestJS · PostgreSQL**

Attendance, leave and payroll often describe the same working day from different perspectives. A shared system gives HR staff a place to review each record.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Attendance | Review a working day on the attendance calendar. |
| 02 | Leave | Check whether time away has a corresponding leave record. |
| 03 | Reporting | Review the period before preparing payroll. |

### Example scenario

A fictional employee has no clock-in on Monday or Tuesday. Monday has approved leave. Tuesday has no matching record and needs review.

### Engineering discussion

A missing clock-in alone cannot explain an absence. Comparing both days tests whether a payroll reviewer can distinguish approved leave from an unresolved attendance gap.

---

## Merchant catalogue and order management

**Flutter · Dart**

Restaurant staff use a mobile app to maintain the menu and handle incoming orders. The key distinction is between changing the menu for future purchases and reviewing an order already placed.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Catalogue | Choose a product and review its price and availability. |
| 02 | Availability | Mark an item unavailable when it sells out. |
| 03 | Orders | Review orders received before the change. |

### Fictional test scenario

A café sells its last sandwich just after accepting an order. New customers should see the item as unavailable while the accepted order still lists it.

### Engineering considerations

Check the menu and the older order separately. The current state of a product should not rewrite what an earlier customer ordered.

---

## Restaurant POS and kitchen handoff

**Flutter · Dart · Workflow study**

A restaurant order moves from the front counter to the kitchen. This study uses the menu, orders and kitchen areas to explore what the two teams need to see.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Menu | Identify the ordered dishes. |
| 02 | Order | Review quantities before sending the ticket. |
| 03 | Kitchen | Compare preparation details with the counter order. |

### Fictional test scenario

A table requests two soups and one salad. Before preparation starts, the table changes the request to one soup. The kitchen should see the revised quantity without receiving a second ticket.

### Engineering considerations

This is a proposed test scenario. The important checks are whether the order stays identifiable and whether staff can spot the changed quantity.

---

## Quick sales and receipts on mobile

**Flutter · Dart**

A small shop can use the mobile POS to record a quick sale, review the receipt and check the effect on daily sales.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Quick sale | Enter the sale amount on the phone. |
| 02 | Receipt | Check the amount recorded for the transaction. |
| 03 | Dashboard | Compare the sale with the day’s total. |

### Fictional test scenario

A shop starts with 900 in recorded sales and makes a sale of 125. After the phone reconnects, the expected total is 1,025.

### Engineering considerations

A reconnect is a useful moment to check for duplicate sales. Compare the receipt count and the daily total before and after synchronization.

---

## Retail billing and customer credit on the web

**TypeScript · Web POS**

A shop that sells on credit must track the value of goods sold separately from cash collected. The web workspace brings billing, customer balances and reporting together.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Bill | Review the itemized sale. |
| 02 | Credit | Check the unpaid amount in the customer ledger. |
| 03 | Repayment | Compare a later repayment with the remaining balance. |

### Fictional test scenario

A customer buys 800 worth of goods on credit and pays 300 the next day. The remaining balance is 500. The repayment should not count as a second sale.

### Engineering considerations

Compare the sales report and the credit ledger across both days. The transaction dates differ because the sale and the cash collection happened at different times.

---

## Employee leave and attendance review

**Next.js · NestJS · Related HR case study**

This companion to the workforce overview looks at leave from an employee’s perspective. Requested dates and approved dates can differ, which matters when reviewing attendance.

### Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Request | Check the dates on a leave request. |
| 02 | Decision | Review which dates were approved. |
| 03 | Calendar | Compare the decision with the attendance period. |

### Fictional test scenario

An employee requests Monday and Tuesday off. Only Monday is approved. A reviewer should be able to tell the difference between the two days before closing the period.

### Engineering considerations

A useful check is whether a change to one day affects the other. The original request and the final decision answer different questions.

---

[Back to case studies](#software-portfolio-and-15-case-studies)

Documentation only. No application source, customer records or credentials are included.
