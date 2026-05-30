# Leben in Deutschland PDF Parser

## Overview

This project extracts and structures questions from the “Leben in Deutschland” PDF question catalog using Python and Jupyter Notebook.

The workflow includes:

* PDF text extraction
* Question parsing and structuring
* Question ID validation
* Answer matching
* Review PDF generation

The project is designed as a modular notebook-based pipeline for PDF processing and study material generation.

---

## Important Note

This uploaded version of the project only processes **text-based questions** automatically.

Questions containing important image-based content were handled separately during later manual PDF post-processing and are therefore **not fully covered by the uploaded code pipeline**.

The generated review PDF may include additional manually adjusted image-related questions that are outside the scope of the current automated notebooks.

---

## Features

* PDF text extraction using `pdfplumber`
* Structured question parsing
* Missing / duplicate question ID validation
* Answer matching
* Review PDF generation using `reportlab`
* Modular Jupyter Notebook workflow

---

## Project Structure

```text
leben-in-deutschland-parser/
│
├── data/
│   ├── raw_pdf/
│   ├── processed/
│   └── output/
│
├── notebooks/
│   ├── 01_extract_text.ipynb
│   ├── 02_parse_questions.ipynb
│   ├── 03_match_answers.ipynb
│   └── 04_generate_pdf.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Workflow

The notebook pipeline is organized into four stages:

1. Extract raw text from PDF pages
2. Parse and structure question blocks
3. Match answers to question IDs
4. Generate the final review PDF

---

## Technologies Used

* Python
* Jupyter Notebook
* pdfplumber
* pandas
* reportlab

---

## Installation

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## Usage

Run notebooks in the following order:

1. `01_extract_text.ipynb`
2. `02_parse_questions.ipynb`
3. `03_match_answers.ipynb`
4. `04_generate_pdf.ipynb`

---

## Output

The generated review PDF is saved in:

```text
data/output/
```
