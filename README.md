# Podium Admin Office

Internal admin app for The Podium Boutique Hotel, covering HR, accounting and operations.

## What it does

**HR**
- **Leave requests:** staff apply in advance with type, dates, schedule, reason and notes. The team leader approves first and can leave a note for management. Management gives final approval.
- **Incident reports:** anyone can report an incident with date, employees involved and description. The employees are tagged, and management is notified.
- **Memos:** team leaders and management request a notice to explain, notice of suspension, final warning or notice of termination. Management drafts it (Claude can write the first draft), then reviews and issues it.

**Accounting**
- Log every billing received: payee, invoice no., statement of account no., amount, dates, payment terms, due date, and when management should prepare the check.
- Track check no., date paid and official receipt no., with totals for outstanding, overdue and due-soon amounts, plus a CSV copy for cross-checking.

**Who sees what**
- **Management:** Summary page, all tabs, Staff & settings.
- **Team leaders:** Leave requests (own and team), Incident reports, Memos they requested.
- **Staff:** Leave requests (own), Incident reports they filed or are involved in, Memos issued to them.
- **Accounting:** Billings.

**Reports**
Every tab has a Report button with a date range: download Excel (.xlsx, with summary sheets), download CSV, or copy for Google Sheets. Management can also download one workbook covering every tab. The staff report includes date hired and length of service.

## How it runs

The app is a single page, `podium-admin/index.html`, hosted as a Claude artifact. It saves records in the artifact's shared database and identifies staff through their Claude sign-in (`window.claude` capabilities `db`, `user` and `sample`). Those only exist when the page is opened on claude.ai, so opening this file directly or from another host shows the page without any data.

The live app is shared from its page on claude.ai:
- Management: **Editor** access (Editors are always treated as management).
- All other staff: **Contributor** access.
- Management assigns team leader and accounting roles under **Staff & settings**.

This repository is a backup of the code. No staff or billing records are stored here.
