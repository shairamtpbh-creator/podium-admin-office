# Podium Admin Office

Internal admin app for The Podium Boutique Hotel, covering HR, accounting and operations.

## Who uses it

- **Front desk computer** (one shared login): staff and team leaders file everything here by picking their name.
- **Management** (own logins, Editor access): Dashboard, final approvals, memo status, billing payments, staff directory and reports.
- **Team leaders** approve with a personal PIN that management sets: on the front desk computer, or from the link in the email they receive if they have a login.

## What it does

**Leave requests** — staff pick their name, fill in type, dates, schedule, reason and notes, and choose the team leader who should approve it. The front desk sends the team leader a prepared email with a link to the request. The team leader approves or declines with their PIN and can leave a note for management. Management sees "approved by team leader" requests on the Dashboard and gives final approval. Management doesn't file leave requests.

**Incident reports** — anyone (staff, team leaders, management) files a report with date, employees involved and description. Management is notified; details are visible to management only.

**Memos** — team leaders (with their PIN) or management request a notice to explain, suspension, final warning or termination. Management updates the status (Requested → Being drafted → Draft ready → Issued) and pastes the Google Doc link. The requesting team leader opens the request with their PIN to check status and get the link.

**Billings** — staff or management log billings: payee, invoice and SOA numbers, amount, billing and received dates, terms, due date, check-by date, who filed it, and whether goods were received and verified in Loyverse (with reference). Management records payment: check (number, bank, status through to collected by supplier), GCash, bank deposit or transfer (reference number), date paid and OR number. The Dashboard shows billings due within 7 days, overdue, filed this week, and checks not yet collected.

**Generate report** (management) — every tab exports to Excel (.xlsx with summary sheets), CSV, or copy for Google Sheets, with a date range. The Dashboard has one full workbook. The staff report includes date hired, length of service and employment status (Probationary for the first 6 months after the hire date, then Regular).

## How it runs

The app is a single page, `podium-admin/index.html`, hosted as a Claude artifact. It stores records in the artifact's shared database and checks whether the viewer is management through their Claude sign-in. Those only exist when the page is opened on claude.ai, so opening this file elsewhere shows the page without data. Emails are prepared by the app and sent from the computer's own email program.

This repository is a backup of the code. No staff or billing records are stored here.
