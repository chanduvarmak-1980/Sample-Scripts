# KCARE Bill Payment Creator — Code Explanation

## Overview

This is a **NetSuite Scheduled Script** (SuiteScript 2.1) that automates vendor bill payments in bulk by reading a CSV file and creating payment records in NetSuite.

---

## Architecture

```
CSV File (File Cabinet)
       │
       ▼
┌─────────────────┐
│   parseCSV()    │  → Array of row objects
└────────┬────────┘
         ▼
┌──────────────────────┐
│ groupByPaymentEvent()│  → Groups by (Vendor + Payment Date)
└────────┬─────────────┘
         ▼
┌──────────────────────┐
│ createBillPayment()  │  → For each group:
│  ├─ resolveVendorId()│    1. Find vendor (4 fallback strategies)
│  ├─ resolveBillId()  │    2. Find each bill
│  └─ record.create()  │    3. Create & save payment
└────────┬─────────────┘
         ▼
┌──────────────────────┐
│   reschedule()       │  → Schedule next batch (if rows remain)
└──────────────────────┘
```

---

## Modules Used

| Module     | Purpose                                           |
|------------|---------------------------------------------------|
| `N/file`   | Read CSV from NetSuite File Cabinet               |
| `N/record` | Create vendor payment records                     |
| `N/search` | Search for vendors and bills                      |
| `N/runtime`| Access script deployment parameters                |
| `N/task`   | Reschedule the script for the next batch           |
| `N/log`    | Write audit and error log entries                  |

---

## Script Parameters

| Parameter ID                    | Type           | Description                            |
|---------------------------------|----------------|----------------------------------------|
| `custscript_kcare_file_id`      | Integer        | Internal ID of the CSV in File Cabinet |
| `custscript_kcare_start_row`    | Integer        | 1-based row to start processing from   |
| `custscript_kcare_bank_account` | List/Record    | Bank account ID for the payment        |

---

## Functions Explained

### `execute(context)` — Entry Point

The main function called by NetSuite. It:
1. Reads script parameters (file ID, start row, bank account)
2. Validates required parameters
3. Parses the CSV file
4. Slices the current batch (100 rows)
5. Groups rows by vendor + payment date
6. Processes each group, tracking successes/skips/errors
7. Logs a consolidated summary
8. Reschedules itself if more rows remain

### `parseCSV(fileId)` — CSV Reader

Loads a file from the File Cabinet and converts it to an array of objects. Uses the first row as column headers. Each subsequent row becomes an object like:
```js
{ "Name": "Acme Corp", "Amount": "500.00", "Payment Date": "15/01/25" }
```

### `splitCSVLine(line)` — CSV Line Parser

A character-by-character CSV parser that handles:
- Commas inside quoted fields (`"Smith, John"` stays as one value)
- Escaped double quotes (`""` → `"`)
- Regular unquoted values

### `groupByPaymentEvent(rows)` — Row Grouper

Groups CSV rows by `"VendorName|||PaymentDate"`. All rows sharing the same vendor and payment date become one payment group containing multiple bills.

### `resolveVendorId(vendorName)` — Vendor Lookup

Tries 4 strategies to find a vendor, stopping at the first match:
1. `entityid` exact match
2. `altname` exact match
3. `entityid` contains
4. `altname` contains

Always filters out inactive vendors.

### `resolveBillId(docNumber, txnNumber)` — Bill Lookup

Finds a vendor bill by trying:
1. Document Number against `tranid`
2. Document Number against `otherrefnum`
3. Transaction Number against `tranid`
4. Transaction Number against `otherrefnum`

Uses `mainline = true` to match only header records.

### `parseDate(dateStr)` — Date Parser

Parses `d/M/yy` or `dd/MM/yyyy` format dates. Two-digit years are treated as 2000+. Validates that JavaScript didn't silently roll over invalid dates (e.g., Feb 31 becoming Mar 3).

### `createBillPayment(group, bankAcctId)` — Payment Creator

For each payment group:
1. Resolves the vendor → skips if not found
2. Parses the payment date → skips if invalid
3. Resolves each bill → logs unresolved references
4. Creates a `VENDOR_PAYMENT` record with vendor, bank account, date, and memo
5. Loops through the auto-populated apply sublist to check matching bills
6. Saves the record and returns the payment ID

### `reschedule(nextRow, fileId, bankAcctId)` — Self-Rescheduler

Creates a new scheduled task pointing to the same script with an updated `startRow` parameter. This is the standard NetSuite pattern for chain-processing large datasets.

---

## Key Design Patterns

- **Batch + Reschedule**: Processes 100 rows per run to stay within NetSuite governance limits
- **Cascading Search**: 4-strategy vendor lookup handles real-world data inconsistencies
- **Consolidated Logging**: Batches skip/error messages into single log entries to avoid log limits
- **Fail-safe Date Parsing**: Guards against JavaScript's silent date rollover
- **Graceful Degradation**: Skips unresolvable vendors/bills instead of crashing

---

## CSV Expected Columns

| Column                              | Used For                       |
|-------------------------------------|--------------------------------|
| Name                                | Vendor lookup                  |
| Document Number                     | Primary bill reference         |
| Transaction Number                  | Fallback bill reference        |
| Payment Date                        | Transaction date + grouping key|
| Date, Amount, Status, Memo, etc.    | Informational / not directly used |
