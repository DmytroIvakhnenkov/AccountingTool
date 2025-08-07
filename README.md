# Simple Web-Based Accounting App for US Students

## Overview

This is a minimal HTML+JavaScript single-page application (SPA) designed for US accounting students to:

- Enter and manage their **Chart of Accounts** (account name + type)
- Enter **General Journal entries** with standard debit/credit input
- Automatically persist data in browser **local storage** as CSV-like data
- Load stored data on app startup so users can continue their work seamlessly
- Dynamically produce standard accounting reports:
  - General Journal Ledger (chronological list of transactions)
  - T-Account display for a selected account
  - Trial Balance summarizing all accounts by type

---

## Key Data Structures

### Chart of Accounts

| Field       | Type   | Notes                                                 |
| ----------- | ------ | ----------------------------------------------------- |
| AccountName | string | e.g., "Cash", "Accounts Payable"                      |
| AccountType | string | One of: Assets, Liabilities, Equity, Income, Expenses |

### General Journal

| Field             | Type    | Notes                     |
| ----------------- | ------- | ------------------------- |
| TransactionNumber | integer | Sequential transaction ID |
| TransactionDate   | string  | Date, format YYYY-MM-DD   |
| DebitAccount      | string  | Account name debited      |
| DebitAmount       | number  | Amount debited            |
| CreditAccount     | string  | Account name credited     |
| CreditAmount      | number  | Amount credited           |

## Browser Storage Model (Simulated CSV files)

- Use `localStorage` keys:

  - `"chartOfAccountsCSV"` — stores CSV string for Chart of Accounts
  - `"generalJournalCSV"` — stores CSV string for General Journal

- On app startup:

  - Check for stored CSV strings in `localStorage`.
  - If missing, initialize with empty CSV headers.
  - Parse CSV strings into JavaScript arrays for in-memory use.

- On every data entry (account or journal):
  - Update in-memory data arrays.
  - Convert entire data arrays back to CSV strings.
  - Save CSV strings to `localStorage` to simulate file updates.

## UI Design

### Account Entry Window

- Inputs:
  - Text input: Account Name
  - Dropdown/select: Account Type (Assets, Liabilities, Equity, Income, Expenses)
- Button: Add Account
- Validation: No duplicate account names, required fields.

### General Journal Entry Window

- Inputs:
  - Transaction Number (auto-increment but allow override)
  - Transaction Date (date picker)
  - Debit Account (dropdown from Chart of Accounts)
  - Debit Amount (numeric)
  - Credit Account (dropdown from Chart of Accounts)
  - Credit Amount (numeric)
- Button: Add Transaction
- Validation:
  - Debit and credit amounts must be positive and equal
  - Accounts must exist in Chart of Accounts

### Output Forms (Standard Views)

- Tab or button selector to switch among views:

#### General Journal Ledger

- Table listing all transactions ordered by date and transaction number
- Columns: Transaction #, Date, Debit Account & Amount, Credit Account & Amount

#### T-Account

- Dropdown to select an account (filtered by account type if needed)
- Shows all debit and credit entries related to this account
- Calculates running balance based on debits and credits

#### Trial Balance

- Lists all accounts grouped by type
- Shows total debit and credit balances per account
- Checks that total debits = total credits

---

## Technical Implementation Plan

| Phase | Tasks                                                                | Notes                                           |
| ----- | -------------------------------------------------------------------- | ----------------------------------------------- |
| 1     | Setup basic HTML structure with input windows and output container   | Use vanilla JS or light framework (e.g., React) |
| 2     | Implement CSV parsing and serialization utility functions            | To convert CSV string <-> JS arrays/objects     |
| 3     | Implement localStorage loading & saving for both CSV files           | Initialize empty files if none found            |
| 4     | Implement Chart of Accounts input and validation                     | Update localStorage after adding accounts       |
| 5     | Implement General Journal entry input and validation                 | Auto-increment transaction numbers              |
| 6     | Implement display of General Journal Ledger                          | Sort by date & transaction number               |
| 7     | Implement T-Account display with dynamic calculation                 | Filter entries by selected account              |
| 8     | Implement Trial Balance generation                                   | Summarize debits & credits                      |
| 9     | Add error handling, input sanitization, and UX improvements          | Confirm data integrity before saving            |
| 10    | Test across browsers, ensure localStorage persistence works reliably |                                                 |

---

## Libraries & Tools

- Plain JavaScript, optionally:
  - [PapaParse](https://www.papaparse.com/) for CSV parsing/serialization
  - Date picker library (optional)
  - Lightweight UI framework (React, Vue, or vanilla JS + HTML)

## Security and Limitations

- Data stored **locally in the browser** — no syncing or sharing
- No user authentication needed
- Data can be lost if browser storage is cleared
- CSV files simulated via strings — no real file system access
