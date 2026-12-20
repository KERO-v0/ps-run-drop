DropHub & WinRun Utility

A lightweight toolkit featuring a customizable web-based file delivery landing page (`index.html`) and a PowerShell-powered Windows Run dialog automation script (`open_run.py` / compiled `.exe`).

---

## 📁 Components

### 1. DropHub Landing Page (`index.html`)
* A clean, modern, responsive file download landing page.
* Fully customizable layout for sharing project files, archives, or applications.
* Easy configuration via an inline JavaScript object at the bottom of the file (name, description, size, type, and download URL).

### 2. Windows Run Automation (`open_run.py` / `open_run.exe`)
* Opens the Windows Run dialog (`Win + R`) programmatically using PowerShell and COM automation (`Shell.Application`).
* Automatically places custom text/commands onto the clipboard and simulates pasting (`^v`) with optional automatic execution (`Enter`).
* Can be run directly via Python or as a standalone compiled executable (`dist/open_run.exe`).

---

## 🚀 Usage

### Web Page (`index.html`)
1. Open `index.html` in any web browser to preview.
2. Edit the `DOWNLOAD` configuration block in the script section to point to your target file details and URL.

### Automation Utility (`open_run.py`)
Run the script using Python or use the compiled executable in `dist/`:
```bash
python open_run.py
```
Or pass custom arguments/commands directly:
```bash
python open_run.py "your_command_here"
```

---

## ⚙️ Building the Executable

To compile the Python script into a standalone `.exe` using PyInstaller:
```bash
pyinstaller --onefile --noconsole open_run.py
```
The resulting executable will be placed in the `dist/` directory.
HTML and PowerShell.
