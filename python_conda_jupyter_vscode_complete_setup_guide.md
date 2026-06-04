# Complete Python + Conda + Jupyter + VS Code Setup Process (Windows)

This guide explains the complete process to:

- Create a Python 3.11 environment using Conda
- Fix broken pip/venv issues
- Install Jupyter and ipykernel
- Configure VS Code correctly
- Select the Jupyter kernel successfully

---

# 1. Open Command Prompt

Press:

```text
Win + R
```

Type:

```text
cmd
```

---

# 2. Go to Project Folder

```bat
cd /d D:\tutedude-GenAI\python
```

---

# 3. Delete Broken Environment (if exists)

Close VS Code first.

Then run:

```bat
taskkill /F /IM python.exe
```

Delete old environment:

```bat
rmdir /s /q venv
```

---

# 4. Create New Conda Environment

```bat
conda create -p .\venv python=3.11 -y
```

This creates:

```text
D:\tutedude-GenAI\python\venv
```

---

# 5. Initialize Conda (One Time Only)

If activation fails:

```bat
conda init cmd.exe
```

Then:

- CLOSE CMD completely
- Open NEW CMD

---

# 6. Go Back to Project Folder

```bat
cd /d D:\tutedude-GenAI\python
```

---

# 7. Activate Environment

```bat
conda activate D:\tutedude-GenAI\python\venv
```

Successful activation looks like:

```text
(D:\tutedude-GenAI\python\venv) D:\tutedude-GenAI\python>
```

---

# 8. Verify Python Path

```bat
where python
```

First path should be:

```text
D:\tutedude-GenAI\python\venv\python.exe
```

---

# 9. Verify Python Version

```bat
python --version
```

Example:

```text
Python 3.11.x
```

---

# 10. Verify Pip

```bat
pip --version
```

Example:

```text
pip 26.x from D:\tutedude-GenAI\python\venv\Lib\site-packages\pip
```

---

# 11. Install Jupyter + IPyKernel

```bat
pip install ipykernel jupyter
```

---

# 12. Register Jupyter Kernel

```bat
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

Successful output:

```text
Installed kernelspec venv in ...
```

---

# 13. Open VS Code

Open project folder:

```text
D:\tutedude-GenAI\python
```

---

# 14. Select Python Interpreter

Press:

```text
Ctrl + Shift + P
```

Search:

```text
Python: Select Interpreter
```

Choose:

```text
Python (venv)
```

or:

```text
D:\tutedude-GenAI\python\venv\python.exe
```

---

# 15. Select Jupyter Kernel

Open notebook (`.ipynb`).

Top-right → Select Kernel

Choose:

```text
Python (venv)
```

---

# 16. Verify Everything Works

Run in terminal:

```bat
jupyter kernelspec list
```

You should see:

```text
venv
```

---

# Common Errors + Fixes

## Error

```text
ModuleNotFoundError: No module named 'pip'
```

### Fix

Broken environment → delete `venv` and recreate.

---

## Error

```text
CondaError: Run 'conda init' before 'conda activate'
```

### Fix

Run:

```bat
conda init cmd.exe
```

Then close and reopen CMD.

---

## Error

```text
Access is denied
```

### Fix

Close:

- VS Code
- Jupyter
- Python terminals

Then:

```bat
taskkill /F /IM python.exe
```

---

# Final Working Commands (Quick Version)

```bat
cd /d D:\tutedude-GenAI\python

rmdir /s /q venv

conda create -p .\venv python=3.11 -y

conda init cmd.exe
```

Close CMD → reopen CMD →

```bat
cd /d D:\tutedude-GenAI\python

conda activate D:\tutedude-GenAI\python\venv

pip install ipykernel jupyter

python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

Now VS Code kernel selection will work correctly.

