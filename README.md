# School Fees Billing and Receipts: n8n automation

A self hosted n8n workflow that takes a secondary school bursary from student list to reconciled fee payments. It bills students each term, matches bank statement credits to students, asks the bursar for one approval, issues numbered receipts with an ERP posting file, then reconciles and ages what is still owed.

Built as my capstone project for the CareerEx AI Automation course. The full proposal sits alongside this project.

## The problem

A school of over 500 students handled fees by typing the same facts several times. Bills were typed per class and printed, then entered again in the ERP. Parents paid by transfer or at the bank with narrations that carried a name, an ID or nothing. Statements were read by eye, receipts were handwritten in a numbered booklet, postings were keyed in, and reconciliation happened late. Some students also had more than one ID.

## What the workflow does

One workflow runs weekly on its own. Each stage hands over to the next.

1. **Duplicates:** lists probable duplicate student IDs for the bursar to decide. Nothing is merged automatically.
2. **Bills:** bills every active student by term and class, applies discounts, and writes printable bills, an ERP billing file, a bill register, an exceptions list and control totals.
3. **Match:** reads bank statements dropped in a folder and matches each credit to a student in four tiers, from an ID plus exact balance (pre filled as approve) down to nothing credible (kept in suspense).
4. **Approval:** emails the bursar group once, with an Issue receipts button. This is the only step that needs a person.
5. **Receipts:** issues receipts only for lines that are approved and signed, numbered in one series with the bank code, and writes the ERP posting file.
6. **Reconcile:** lists every difference between bank, receipts and the ERP ledger export, and produces an ageing report.

## Safeguards

- A person approves every receipt batch. Receipts need both a decision and the approver's name.
- Lines already imported are never added twice, and receipt issuing skips lines already receipted, so a repeated click cannot duplicate receipts.
- The run stops with an error if an existing bill amount would change, or if the receipt number series has a gap or a duplicate.
- Statement files must be named `bank_startdate_to_enddate.csv` or `.xlsx`. Wrongly named files are rejected once with an alert email.
- A separate error workflow emails the bursar when a scheduled run fails.
- Matching uses fixed rules and name similarity. There is no AI in this version. AI is a later option for messy narrations, and it would only suggest.

## Built with

n8n (self hosted, Docker Compose starter kit), Excel and CSV files for data, Gmail for the approval and alert emails. Nodes used: Schedule Trigger, Manual Trigger, Read/Write Files from Disk, Extract From File, Convert to File, Code, If, Switch, Split In Batches and Gmail (Send and Wait for Approval).

## Files

- `workflows/School_fees_automation_offline.json`: the main workflow
- `workflows/School_fees_error_alert.json`: the error alert workflow

Credentials and personal details are removed. Placeholder addresses are used.

## Setup

1. Run n8n self hosted and allow file access to your shared folder (`N8N_RESTRICT_FILE_ACCESS_TO`).
2. Create a school folder with a `data` folder and `data/statements`. Put `students.xlsx` and `fees.xlsx` in `data` (`discounts.xlsx` and `erp_ledger.xlsx` are optional).
3. Import both workflow files into n8n.
4. Create a Gmail OAuth2 credential and pick it on the Gmail nodes.
5. Fill in the Settings node: base folder, school name, student ID pattern, one approver group address and the alert addresses.
6. In the error alert workflow, add your email address and publish it. Then pick it as the Error workflow in the main workflow's settings.
7. Run the main workflow by hand once, review the matches file, approve in the email, then switch the workflow on.

## Testing

I tested the workflow on a local n8n 2.35.7 run with sample data, and live on a self hosted n8n, where the run created its work and output files and sent the approval email.

