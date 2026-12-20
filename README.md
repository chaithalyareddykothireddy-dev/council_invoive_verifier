# Council Invoice Verifier

### Automated Invoice Processing and Verification System

## Project Description

Council Invoice Verifier is a Python-based web application designed to help a city council accounts team automate invoice processing and verification.

The system extracts important information from uploaded invoices, validates invoice details, detects duplicate invoices, identifies mathematical mismatches, and flags suspicious invoices for manual review before payment processing.

It combines automated data extraction, rule-based validation, and optional Large Language Model (LLM) integration to make invoice verification more efficient and reliable.

## Key Features

- Invoice document upload and processing.
- Automatic extraction of invoice information.
- Vendor name and invoice number identification.
- Invoice date and due date extraction.
- Subtotal, tax and total validation.
- Duplicate invoice detection.
- Mathematical mismatch identification.
- Missing mandatory field detection.
- Human review for suspicious invoices.
- CSV export of invoice records.
- Optional LLM-based invoice extraction.

## Technologies Used

- **Programming Language:** Python
- **Backend Framework:** FastAPI
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Template Engine:** Jinja2
- **PDF Processing:** PyPDF
- **Data Validation:** Pydantic
- **Testing:** Pytest
- **AI Integration:** OpenAI-compatible LLM API (optional)

## Project Workflow

1. User uploads an invoice document.
2. The application extracts invoice information.
3. Extracted information is validated using predefined rules.
4. The system checks for duplicate invoices.
5. Mathematical calculations are verified.
6. Any missing or incorrect information is flagged.
7. The invoice receives a verification decision.
8. Invoices requiring attention are sent for human review.
9. Invoice information can be exported as a CSV file.

## Verification Decisions

**SAFE_TO_APPROVE:** No validation issues were detected by the implemented checks.

**NEEDS_REVIEW:** The invoice contains missing information, duplicate indicators, mathematical mismatches, or other validation issues requiring human attention.

Note: SAFE_TO_APPROVE is an automated verification result, not a substitute for final human approval.

## Project Structure

```text
council-invoice-verifier/
│
├── app/
│   ├── main.py
│   ├── db.py
│   ├── extractor.py
│   ├── static/
│   │   ├── app.js
│   │   └── styles.css
│   └── templates/
│       └── index.html
│
├── sample_invoices/
├── tests/
│   └── test_app.py
│
├── .env.example
├── .gitignore
├── requirements.txt
├── Procfile
├── render.yaml
├── README.md
├── QUESTIONS_AND_ASSUMPTIONS.md
└── VERIFICATION_LOG.md
```

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd council-invoice-verifier
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Environment

Windows:

```bash
.venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment

Create a `.env` file using `.env.example` as a reference.

LLM integration is optional. The application can run using its default extraction method without an API key.

### Step 7: Start the Application

```bash
uvicorn app.main:app --reload
```

### Step 8: Open in Browser

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

## Testing

Run the test suite:

```bash
pytest -v
```

The project includes six sample invoice scenarios:

- Clean invoice.
- Duplicate invoice.
- Mathematical mismatch.
- Missing invoice fields.
- Zero-total invoice.
- Euro currency invoice.

Refer to `VERIFICATION_LOG.md` for the expected and actual results.

 Future Improvements

- OCR integration for scanned invoices.
- Purchase Order (PO) matching.
- Goods Receipt matching.
- Role-based authentication.
- Advanced approval workflows.
- PostgreSQL database integration.
- Accounting and ERP system integration.

## Author

Chaithalya Reddy

Project Domain: Python Development | AI Automation | Invoice Processing

