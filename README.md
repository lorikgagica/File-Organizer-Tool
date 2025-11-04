# 🗂️ File Organizer Tool (Python)

A simple command-line utility to organize your messy folders! Automatically sort files into Documents, Images, Videos, Audio, or Others in seconds—no manual dragging required.

---

## ✨ Features

- **Sorts all files** in a folder into subfolders by type
    - Documents (`.pdf`, `.docx`, `.txt`, `.xlsx`)
    - Images (`.jpg`, `.png`, `.gif`, `.bmp`)
    - Videos (`.mp4`, `.mov`, `.avi`, `.mkv`)
    - Audio (`.mp3`, `.wav`, `.flac`)
    - Others (any non-matching file)
- **Creates folders automatically** if missing
- Uses file extensions to determine type
- **Moves files** (not copies) to save disk space
- Super easy CLI workflow — just enter the folder path and go!

---

## 🚀 How to Run

1. **Install Python 3** (if not already installed)
2. **Save the code as `file.py`**
3. **Run in terminal:**
    ```
    python file.py
    ```
4. **Enter the path** to the folder you want to organize

---

## 🧑‍💻 Usage

- Enter any folder path (e.g., `C:\Users\YourName\Downloads`)
- The tool will create subfolders for each category (if they don't exist)
- All recognized files are moved into their respective folders
- Files with unrecognized extensions go to “Others”

---

## 🗂️ How It Works

- **File type mapping:** Uses file extensions to sort into standard categories
- **Batch organizes:** All files, all at once
- Relies on `os` and `shutil` libraries (default with Python)

---

## 📄 License

MIT License — free for learning, teaching, and tinkering.

---

A clean Python starter for keeping your folders neat without effort!
