# Check Stock Excel Automation

A **Streamlit web application** that converts Excel spreadsheets into professional, printable PDF checks with payment stubs. Perfect for printing on blank check stock or bank check paper.

![Badge](https://img.shields.io/badge/Python-3.9%2B-blue) ![Badge](https://img.shields.io/badge/Streamlit-1.0%2B-red)

## Features

✅ **Excel to PDF Pipeline** — Upload an Excel file, generate multi-page check PDFs instantly  
✅ **Professional Check Layout** — Proper formatting with date, payee, amount (numbers + words), memo  
✅ **Payment Stubs** — Dual stubs per check for record-keeping  
✅ **Live Preview** — See generated checks in real-time before downloading  
✅ **Batch Processing** — Generate 50+ checks in one click  
✅ **Amount-to-Words Conversion** — Automatically converts dollar amounts to spelled-out format  

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the App

```bash
streamlit run main.py
```

The app opens at `http://localhost:8501`

### 3. Generate Checks

1. **Download the template** — Click "Download template" to get a pre-formatted Excel file
2. **Fill in your data:**
   - `Date` — Check date (e.g., 01/15/2026)
   - `Name` — Payee name
   - `Amount` — Dollar amount
   - `Memo` — Check memo/description
3. **Upload your file** — Use the file uploader in the app
4. **Generate PDF** — Click "Generate PDF" to create the multi-page check document
5. **Download & Print** — Download the PDF and print on your check stock

## Example Excel Format

| Date | Name | Amount | Memo |
|------|------|--------|------|
| 01/15/2026 | Jane Doe | 1500.00 | January Rent |
| 01/20/2026 | Electric Co. | 125.50 | Utilities |
| 02/01/2026 | Insurance Inc. | 300.00 | Monthly Insurance |

## Technical Details

### Architecture

- **Frontend:** Streamlit (interactive web UI)
- **Data Processing:** Pandas (Excel parsing, validation)
- **PDF Generation:** ReportLab (professional PDF rendering)
- **Number Formatting:** num2words (amount-to-words conversion)

### Key Components

| File | Purpose |
|------|---------|
| `main.py` | Streamlit app with file upload, preview, PDF generation |
| `check.py` | Check rendering logic (layout, positioning, fields) |
| `stub.py` | Payment stub drawing (two stubs per check) |
| `basics.py` | Utilities for PDF creation |

### PDF Layout

Each page contains:
- **Check section** — Standard check fields (date, payee, amount)
- **Amount in words** — Automatic conversion for legal compliance
- **Payment stub (x2)** — Duplicate stubs for record-keeping and filing

Check dimensions are optimized for standard US letter-size check stock.

## Requirements

```
openpyxl>=3.0.0       # Excel file handling
pandas>=1.5.0         # Data manipulation
streamlit>=1.0.0      # Web app framework
reportlab>=4.0.0      # PDF generation
num2words>=0.5.10     # Number-to-words conversion
```

## Use Cases

- **Small business accounting** — Generate checks for vendors, employees, contractors
- **Nonprofit organizations** — Batch check printing for grants and payments
- **Property management** — Automated tenant refund checks
- **Accounting departments** — Bulk check stock generation
- **Personal finance** — Printing checks from a personal checking account

## Printing Instructions

1. **Paper:** Use standard check stock (perforated, three-per-page or single-check sheets)
2. **Printer:** Laser printer recommended for best results
3. **Settings:**
   - Scale: 100% (no scaling)
   - Margins: None or minimal
   - Orientation: Portrait
4. **Alignment:** Test print on regular paper first to verify alignment
5. **Sign:** Sign each check before distribution

## Limitations & Notes

- **Decimal precision:** Amounts are rounded to nearest cent
- **Text length:** Long payee names may truncate (adjust positioning in `check.py` if needed)
- **Date format:** Excel date cells are parsed automatically; ensure dates are in MM/DD/YYYY format
- **Signature:** Checks are unsigned; add signatures manually after printing
- **Security:** Use only for authorized check printing; do not distribute generated PDFs

## Future Enhancements

- [ ] Custom check template support (field positioning)
- [ ] Bank name/account number printing
- [ ] Check number auto-increment
- [ ] CSV import support
- [ ] MICR encoding (magnetic ink character recognition)
- [ ] Dark mode for UI

## Troubleshooting

**Checks don't align on paper:**
- Verify printer is set to 100% scale
- Test on plain paper first
- Adjust `x` and `y` values in `check.py` for fine-tuning

**Excel file won't upload:**
- Use `.xlsx` or `.xls` format
- Ensure first row contains headers: Date, Name, Amount, Memo
- Check for empty cells in required fields

**PDF preview is blank:**
- Refresh the browser
- Re-upload the Excel file
- Check that all required columns are present

## License

MIT License — See [LICENSE](LICENSE) for details.

## Contact

Questions or feature requests? Open an issue or reach out.

---

**Built with:** Python • Streamlit • ReportLab • Pandas
