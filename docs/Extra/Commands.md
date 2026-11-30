# Quick Commands Reference

## Environments

```bash
# Create virtual environment (recommended name: .venv)
python -m venv .venv
# Activate
# Windows (PowerShell)
. .\.venv\Scripts\Activate.ps1
# macOS/Linux (bash/zsh)
source .venv/bin/activate
# Deactivate
deactivate
```

## Pip Commands

```bash
python.exe -m pip install --upgrade pip
python.exe -m pip install fastapi
python.exe -m pip install -r requirements.txt
python.exe -m pip install -r .\requirements-dev.txt
python.exe -m pip freeze > requirements.txt
python.exe -m pip check
python.exe -m pip show <package_name>
python.exe -m pip list
```


## Clean Up

```bash
# macOS/Linux
find . -type d -name "__pycache__" -exec rm -r {} +
find . -path "*/migrations/*.py" -not -name "__init__.py" -delete
```

```powershell
# Windows (PowerShell)
Get-ChildItem -Recurse -Directory -Filter __pycache__ | Remove-Item -Recurse -Force
Get-ChildItem -Recurse -Path *\migrations\*.py | Where-Object { $_.Name -ne "__init__.py" } | Remove-Item -Force
```