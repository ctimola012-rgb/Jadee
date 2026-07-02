# Print Image Resizer (desktop)

This is a simple Python/Tkinter desktop application to batch-resize images into standard print sizes using pre-made templates.

Features
- Choose individual files or a folder of images
- Select from common print templates (4x6, 5x7, 8x10, A4, etc.)
- Choose DPI (default 300)
- Fit (pad) or Fill (crop) modes
- Batch process and save to an output folder

Getting started
1. Create and activate a Python virtual environment (optional but recommended):

   python -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   .\.venv\Scripts\activate  # Windows

2. Install dependencies:

   pip install -r requirements.txt

3. Run the app:

   python main.py

Packaging
- For Windows/Mac/Linux packaging look into PyInstaller or briefcase. Example with PyInstaller:

   pip install pyinstaller
   pyinstaller --onefile main.py

Notes
- The app uses 300 DPI by default for print-quality output. Adjust DPI for different printers.
- Output filenames are appended with the template name.
