# QR Code Generator (Flask)

A simple web-based QR Code Generator built with Flask.  
Users can enter text or a URL and download a QR code instantly.

---

## Features

- Generate QR codes from text or URLs
- Download QR code as a PNG file
- Clean and simple web interface
- No files stored on server (uses in-memory processing)

---

## Tech Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS
- **Library:** `qrcode` with Pillow

---

## Project Structure

    qr-code-generator/
    ├── app.py
    ├── requirements.txt
    ├── README.md
    ├── .gitignore
    │
    ├── static/
    │   └── style.css
    │
    └── templates/
        └── index.html

---

## Installation & Setup

### 1. Clone the repository

    git clone https://github.com/yourusername/qr-code-generator.git
    cd qr-code-generator

### 2. Create a virtual environment

    python -m venv .venv

### 3. Activate the virtual environment

Windows PowerShell:

    .venv\Scripts\Activate.ps1

Windows Command Prompt:

    .venv\Scripts\activate

### 4. Install dependencies

    pip install -r requirements.txt

### 5. Run the application

    python app.py

### 6. Open in your browser

    http://127.0.0.1:5000/

---

## How It Works

- User enters text or a URL in the form
- Flask receives the request
- A QR code is generated using the `qrcode` library
- The image is stored in memory using `BytesIO`
- Flask sends the file to the browser for download

---

## Routes

| Route | Method | Description                   |
| ----- | ------ | ----------------------------- |
| `/`   | GET    | Display QR generator page     |
| `/`   | POST   | Generate and download QR code |

---

## Requirements

- Python 3.x
- pip

---

## Future Improvements

- Preview QR code before download
- Customize colors (foreground/background)
- Download with custom filename
- Add logo inside the QR code
- Deploy online (Render / Railway)

---

## Notes

This project demonstrates:

- Flask routing and request handling
- Working with in-memory files using `BytesIO`
- Generating dynamic content in a web application
