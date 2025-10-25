
# Python Assignment — Grocery

This repository contains the **Python 3.11.9** Grocery assignment as a Jupyter notebook.

## 📁 Contents
```
python-assignment-grocery/
├─ notebooks/
│  └─ Python_Assignment___Grocery.ipynb
├─ requirements.txt
├─ .gitignore
├─ .gitattributes
├─ LICENSE
└─ README.md
```

## 🚀 How to Run (Windows PowerShell)

```powershell
# 1) create and activate a virtual environment (optional but recommended)
python -m venv .venv
.\.venv\Scriptsctivate

# 2) install dependencies
pip install -r requirements.txt

# 3) launch Jupyter
jupyter notebook
```
Then open: `notebooks/Python_Assignment___Grocery.ipynb`

> Tip: If you prefer VS Code, install the **Python** and **Jupyter** extensions, then open the notebook directly.

## 🧰 Python Version
- Tested with **Python 3.11.9**

## 📝 Notes
- If you add new packages while working, also add them to `requirements.txt`:
  ```bash
  pip freeze > requirements.txt
  ```

---

## 📤 Push to GitHub (example)

```powershell
git init
git add .
git commit -m "init: add Grocery assignment notebook"
git branch -M main
# use SSH or HTTPS (replace <username> if needed)
git remote add origin https://github.com/Asmita222/python-assignment-grocery.git
git push -u origin main
```
