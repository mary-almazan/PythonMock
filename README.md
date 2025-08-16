# PythonMock
# SWEN-352-PYTHON-MOCK

A Python library management system demonstrating unit testing with mocking techniques.

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run tests:
```bash
python -m unittest test_library_db_interface.py
```

## Project Structure

- `library/` - Main library system modules
- `patron.py` - Patron class with validation
- `library_db_interface.py` - Database operations (TinyDB)
- `ext_api_interface.py` - OpenLibrary API client
- `library.py` - Main Library class
- `test_library_db_interface.py` - Unit tests with mocking

## Features

- Patron registration and management
- Book borrowing/returning system
- OpenLibrary API integration for book data
- E-book availability checking
- Local JSON database storage

## Testing

This project focuses on proper unit testing practices:
- Mocking external dependencies (API calls, database operations)
- Testing edge cases and error conditions
- Achieving comprehensive test coverage

## Usage

```python
from library.library import Library

lib = Library()
patron_id = lib.register_patron("John", "Doe", 25, "12345")
is_ebook = lib.is_ebook("Learning Python")
```
