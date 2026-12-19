# Invoice Processing Automation

## 1. Project Overview

An automated invoice processing solution developed using **UiPath Studio**. The workflow reads PDF invoices, extracts important invoice details, validates the extracted information, identifies duplicate invoices, and generates an Excel report.

The automation also includes configurable folder paths, detailed execution logging, timestamps, exception handling, and processing summaries.

## 2. Technologies Used

- UiPath Studio
- C#
- PDF Activities
- Excel Activities
- Regular Expressions (Regex)
- .NET System.IO
- DataTable

## 3. Project Structure

```text
Invoice Processing/
│
├── Main.xaml
├── project.json
├── Config.txt
│
├── Input/
│   └── PDF invoices
│
├── Output/
│   └── InvoiceReport.xlsx
│
├── Processed/
│   └── Successfully processed invoices
│
├── Failed/
│   └── Invalid or failed invoices
│
└── Logs/
    └── Execution log files
```

## 4. Workflow

1. Read configuration values from `Config.txt`.
2. Retrieve PDF invoices from the Input folder.
3. Validate PDF file signatures.
4. Extract invoice information using PDF text extraction and Regex.
5. Check for missing or invalid fields.
6. Validate invoice amounts and GST calculations.
7. Identify duplicate invoice numbers.
8. Move invoices into Processed or Failed folders.
9. Record processing results in an Excel report.
10. Generate detailed logs and an execution summary.

## 5. Extracted Invoice Fields

| Field | Description |
|---|---|
| InvoiceNumber | Unique invoice identifier |
| VendorName | Vendor or supplier name |
| InvoiceDate | Invoice issue date |
| DueDate | Payment due date |
| Subtotal | Amount before GST |
| GST | Goods and Services Tax |
| TotalAmount | Final invoice amount |
| ValidationStatus | Invoice processing result |
| ProcessingTimestamp | Processing date and time |
| ExceptionDetails | Validation or processing error details |

## 6. Validation Rules

The automation performs the following checks:

- PDF signature validation.
- Required invoice field validation.
- Amount format validation.
- Subtotal + GST = TotalAmount validation.
- Duplicate invoice number detection.
- PDF reading and extraction error handling.

The amount validation uses a configurable tolerance value.

## 7. Processing Statuses

| Status | Meaning |
|---|---|
| Valid invoice | Invoice passed all validation checks |
| Missing required fields | One or more mandatory fields are missing |
| Invalid amount format | An amount contains an invalid format |
| Amount mismatch | Invoice total does not match subtotal + GST |
| Duplicate invoice | Invoice number has already been processed |
| PDF reading failed | PDF is corrupted, unreadable, or could not be processed |

## 8. Configuration

The automation uses `Config.txt` to manage folder paths and processing settings.

Example:

```ini
InputFolder=Input
OutputFolder=Output
ProcessedFolder=Processed
FailedFolder=Failed
LogFolder=Logs

ExcelFileName=InvoiceReport.xlsx
LogFilePrefix=InvoiceProcessing
AmountTolerance=0.01
```

This allows folder locations, report names, log naming, and amount tolerance to be changed without modifying the workflow.

## 9. Exception Handling and Logging

The project includes:

- Exception handling for PDF reading.
- Validation failure descriptions.
- File movement exception handling.
- Detailed per-invoice logging.
- Execution start and end timestamps.
- Execution duration tracking.
- Processing summary with valid, failed, and duplicate counts.

Each execution generates a separate log file in the Logs folder.

## 10. Test Scenarios

The workflow was tested using 14 sample PDF files covering:

- Valid invoices.
- Decimal amounts.
- Comma-separated amounts.
- Missing required fields.
- Invalid amount formats.
- Amount mismatches.
- Duplicate invoice numbers.
- Corrupted PDF files.
- Blank or unreadable PDFs.

### Latest Test Results

| Metric | Result |
|---|---:|
| Total invoices processed | 14 |
| Valid invoices | 7 |
| Failed invoices | 5 |
| Duplicate invoices | 2 |
| Execution duration | 14.78 seconds |

All expected results were achieved in the latest test run.

## 11. How to Run

1. Install UiPath Studio.
2. Clone or download this repository.
3. Open the project using `project.json`.
4. Place PDF invoices in the Input folder.
5. Verify the settings in `Config.txt`.
6. Run `Main.xaml`.
7. Check the generated Excel report in Output.
8. Review processed and failed files in their respective folders.
9. Review execution logs in Logs.

## 12. Future Improvements

Potential extensions include:

- Email-based invoice intake.
- OCR-based extraction for scanned invoices.
- Integration with databases.
- Automated email notifications.
- UiPath Orchestrator integration.

## 13. Author

**Charan M L**

BCA Graduate | Aspiring RPA Developer

**Project:** Invoice Processing Automation  
**Platform:** UiPath Studio
