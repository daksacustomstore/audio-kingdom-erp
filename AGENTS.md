
# AUDIO KINGDOM ERP - Repository Guidelines

## 1. Project Identity
- Product: AUDIO KINGDOM ERP
- Business owner: PT AVINDO CITRA
- Business unit: Audio Kingdom
- GitHub: daksacustomstore/audio-kingdom-erp
- This project starts from zero. Do not assume previous code or database schemas exist.

## 2. Business Context
Marketplace accounts:
- Tokopedia: Audio Kingdom
- Tokopedia: Audio Empire
- Shopee: Audio Kingdom

Business configuration:
- One warehouse.
- One owner/admin user initially.
- Data input through manual entry, Excel/CSV import, and gradual marketplace API integration.

## 3. Technology Direction
- Frontend: Next.js.
- Database: Supabase PostgreSQL.
- Authentication: Supabase Auth.
- Hosting: Vercel.
- Codex is the primary coding agent.
- Review architecture and dependencies before implementation.
- Never expose database passwords, API keys, or service role keys.

## 4. Core Business Rules

### Inventory
- Deduct stock only when an order is shipped.
- Paid and processing orders do not deduct stock.
- Completed orders must not cause another deduction.
- Partial shipment deducts only actual shipped quantities.
- Cancellation before shipment causes no stock deduction.
- Track available, damaged, and return-inspection stock separately.
- Returned items require physical receipt and inspection before becoming available.
- Log every stock movement.
- Minimum stock warning: 5 units per SKU.
- No stock reservation. Warn about overselling risks.

### Sales and HPP
- Recognize sales revenue when an order is shipped.
- Recognize HPP when an order is shipped.
- HPP is manually maintained per product.
- Preserve HPP history.
- Save HPP snapshots on shipped order items.
- Historical profit must not change when current HPP changes.

### Marketplace
- Support multiple marketplace platforms and store accounts.
- Order identity: platform + store + order number.
- Re-importing orders must never duplicate revenue or stock deductions.
- Status updates must update existing orders.
- Separate seller-funded discounts from platform-funded subsidies.
- Reconcile order-level fees with actual marketplace settlements.
- Marketplace payout is not new revenue.

### Purchases and Suppliers
- Purchases are mandatory for normal stock receipts.
- Opening stock and stocktake adjustments are exceptions.
- Increase stock only for physically received quantities.
- Track supplier invoices, due dates, partial payments, and outstanding balances.

### Returns
- Track return requests, approvals, receipts, inspections, refunds, and item condition.
- Never increase available stock before physical receipt and inspection.
- Damaged returned items remain separate from available stock.

### Finance
- Cash accounts: Bank and Petty Cash only.
- Do not create e-wallet accounts.
- Marketplace balances and pending payouts are tracked separately.
- Internal transfers between Bank and Petty Cash are not income or expenses.
- Distinguish revenue, expenses, and cash movements.

### Import and Export
- Support Excel and CSV imports.
- Preview and validate data before confirmation.
- Detect duplicates.
- Provide downloadable import error reports.
- Support Excel and PDF exports.
- Maintain import history.

## 5. Security and Data Integrity
- Use Supabase Row Level Security (RLS).
- Never expose service role credentials to the browser.
- Validate important transactions server-side.
- Use database transactions for operations involving multiple records.
- Prevent duplicate stock movements and financial postings.
- Log important create, update, delete, and correction activities.
- Never silently delete financial or inventory history.
- Require explicit approval before destructive migrations or production data changes.

## 6. UI Requirements
- Light Mode only.
- Left sidebar navigation.
- Compact, readable data tables.
- Responsive desktop and mobile layouts.
- Balanced dashboard with KPIs and operational alerts.

## 7. Development Rules
- Work in small, reviewable stages.
- Inspect existing files before modifying them.
- Do not invent business rules when requirements are unclear.
- Explain important architectural decisions.
- Write maintainable, modular code.
- Add tests for critical business logic.
- Run relevant tests after changes.
- Never claim a feature is complete without verification.
- Do not build the entire ERP in one task.
- Design and review the database schema before creating tables.
- Do not overwrite this instruction file without reviewing its current contents.
