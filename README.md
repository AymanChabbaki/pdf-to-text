# PDF to Text Converter

This project provides a simple Python script (`scan.py`) to extract text from PDF files. It is designed for quick conversion of PDF documents to plain text.

## Features
- Extracts text from PDF files
- Easy to use: just run the script and specify your PDF file

## Requirements
See `requirements.txt` for required Python packages.

### Tesseract Installation
To use `pytesseract`, you must install the Tesseract OCR engine separately:

1. Download the Tesseract installer from the official website: https://github.com/tesseract-ocr/tesseract
2. Install Tesseract following the instructions for your operating system.
3. Add the Tesseract installation directory (e.g., `C:\Program Files\Tesseract-OCR`) to your system PATH environment variable.
   - On Windows, search for "Edit the system environment variables" > Environment Variables > Edit PATH > Add the Tesseract folder path.
4. Verify installation by running `tesseract --version` in your terminal.

`pytesseract` will use the Tesseract executable from your PATH.

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the script:
   ```bash
   python scan.py test.pdf
   ```
   Replace `test.pdf` with your PDF file name.

## Files
- `scan.py`: Main script for PDF to text conversion
- `test.pdf`: Example PDF file

## License
MIT License
