# Regex & CSV Parser

A Python project implementing regular expressions for number detection and CSV file parsing utilities.

## Overview

This project explores:
- Regular expression patterns for detecting various number formats
- Handling standard numbers, scientific notation, and comma-separated numbers
- CSV file parsing and validation
- Web scraping and text extraction from debate transcripts

## Features

- Regex patterns for number detection (standard, scientific notation, thousands separators)
- CSV parser implementation
- Web scraping utilities for extracting debate transcripts
- Text processing and pattern matching

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

## Usage

The main parsing utilities are in `ps3prob3.py`:

```python
from ps3prob3 import parse_number, parse_csv_line

# Parse a number string
result = parse_number("1.6e-8")
result = parse_number("12,345.72")

# Parse CSV line
parsed = parse_csv_line("field1,field2,field3")
```

## Files

- `ps3prob3.py` - Main parsing utilities and web scraping code
- `ps3.qmd` - Complete analysis document with regex explanations

## Key Concepts

- Regular expression patterns for numeric detection
- Handling edge cases in number formats
- CSV parsing with proper field separation
- Web scraping with BeautifulSoup

## Author

AtuOlivia

## License

This project was created for STAT243 Statistical Computing course.

