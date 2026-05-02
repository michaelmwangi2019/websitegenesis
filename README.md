# Genesis Django Revival

This project is an older Django learning project revived for use outside PyCharm. You can edit it with Sublime Text and run it from PowerShell.

## Project Path

`C:\Users\User\pycharmprojects\genesis\genesisweb`

## Important Files

- `manage.py`
- `genesisweb/settings.py`
- `genesisweb/urls.py`
- `website/models.py`
- `website/forms.py`
- `website/views.py`
- `accounts/forms.py`
- `accounts/views.py`
- `templates/`
- `static/`
- `db.sqlite3`

## Fresh Setup

The old virtual environment is broken, so create a new one after Python is installed.

From PowerShell:

```powershell
cd C:\Users\User\pycharmprojects\genesis\genesisweb
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

Then open:

`http://127.0.0.1:8000/`

## Sublime Text Workflow

Open this folder in Sublime:

`C:\Users\User\pycharmprojects\genesis\genesisweb`

Use PowerShell for Django commands. Sublime is only the editor; Django does not require PyCharm.

## Current Revival Notes

- `ALLOWED_HOSTS` now supports `127.0.0.1` and `localhost`.
- `STATIC_ROOT` was added for command-line static collection support.
- Contact form wiring was restored.
- Applicant and disbursement edit/delete URLs were separated.
- Disbursement delete now targets the disbursement model.
- Form submission views now handle GET and POST more safely.

## If `python` Is Not Recognized

Install Python for Windows and enable the option:

`Add python.exe to PATH`

Then reopen PowerShell and run:

```powershell
python --version
```
