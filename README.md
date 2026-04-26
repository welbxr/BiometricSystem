# BiometricSys

BiometricSys is a **Python-based biometric access control system** built as an academic project.  
It uses fingerprint images to validate a user, compares the extracted biometric template against records stored in a SQLite database, and then displays access-controlled links according to the user’s permission level.

## What the project does

The application follows this flow:

1. The user enters their name in a Tkinter interface.
2. The system asks the user to select a fingerprint image in `.bmp` format.
3. The fingerprint image is processed to extract minutiae points.
4. A biometric template is generated from those minutiae.
5. The template is compared with the fingerprints stored in the database.
6. If the match is accepted, the system opens a second window with links allowed for that user’s access level.

This makes the project a practical example of **biometric authentication**, **data-driven access control**, and **image processing** in Python.

## Main features

- Fingerprint validation based on minutiae extraction
- Template generation and similarity comparison
- User lookup and fingerprint retrieval from SQLite
- Access-level filtering for protected information links
- Desktop interface built with Tkinter
- Sample biometric dataset organized by user and difficulty level
- Modular code separated into authentication, persistence, and UI layers

## Technologies used

- **Python**
- **Tkinter** for the graphical interface
- **SQLite** for local data storage
- **OpenCV** for image loading and preprocessing
- **NumPy** for template representation and numerical operations
- **scikit-image** for thresholding and skeletonization
- **Matplotlib** for optional minutiae visualization

## Core concepts applied

- **Biometric authentication**
- **Image preprocessing**
- **Minutiae extraction**
- **Template-based matching**
- **Similarity scoring**
- **Access control by permission level**
- **SQL database queries**
- **Modular software design**
- **GUI event handling**
- **Object-oriented programming**

## Project structure

```text
BiometricSys/
├── main.py
├── config.py
├── biometria.db
├── biometrias/
├── sistema_biometrico/
│   ├── biometric_sys.py
│   ├── user_manager.py
│   └── acessos.py
├── requirements.txt
└── README.md
```

## How it works internally

### `main.py`
Starts the first Tkinter window, receives the username, and triggers fingerprint validation.

### `sistema_biometrico/biometric_sys.py`
Contains the biometric pipeline:
- image loading
- grayscale preprocessing
- Gaussian blur
- Otsu thresholding
- skeletonization
- minutiae detection
- template generation
- template comparison

### `sistema_biometrico/user_manager.py`
Handles persistence with SQLite:
- user lookup
- access level retrieval
- fingerprint template loading
- access link filtering

### `sistema_biometrico/acessos.py`
Displays the second window with the links allowed for the authenticated user.

### `biometrias/`
Contains example fingerprint images used for testing and validation.

## Running the project

### Requirements
- Python 3.8 or newer
- pip

### Install dependencies

```bash
pip install -r requirements.txt
```

### Start the application

```bash
python main.py
```

## Notes

- The application expects fingerprint images in `.bmp` format.
- A match is considered valid when the template similarity is above the configured threshold used by the application.
- The project is designed for educational and demonstrative purposes, showing how biometric systems can be implemented at a small scale.

## Why this project is relevant

This repository demonstrates practical knowledge in:
- Python application development
- biometric data processing
- GUI-based workflow design
- database integration
- signal/image preprocessing
- rule-based authorization logic

That combination is useful for roles involving **software engineering**, **data processing**, **automation**, and **security-oriented applications**.
