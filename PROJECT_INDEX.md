# Genesis Django Project Index

## Project Root

Main project path:

`C:\Users\User\pycharmprojects\genesis\genesisweb`

This is the Django project with the richest structure and the existing SQLite database.

## Django Apps

- `genesisweb`: project settings, root URLs, WSGI.
- `website`: main website pages, application/disbursement models, forms, and views.
- `accounts`: signup/login-related forms and views.

## Database

- `db.sqlite3`: existing SQLite database in the project root.

## Templates

Templates are stored in:

`templates/`

Important templates include:

- `home.html`
- `base.html`
- `baseAccounts.html`
- `baseAuxilliar.html`
- `Applicant.html`
- `Disbursement.html`
- `viewApplicants.html`
- `viewDisbursements.html`
- `signup.html`
- `login.html`
- `logout.html`
- `my_account.html`
- `aboutus.html`
- `gallery.html`
- service/content pages such as `alcoholtreatment.html`, `aftercare.html`, `admission.html`, `familytherapy.html`, and others.

## Static Files

Static files are stored in:

`static/`

Main folders:

- `static/css/`
- `static/images/`
- `static/images/icons/`
- `static/images/logo/`
- `static/javascript/`

Main CSS files:

- `static/css/bootstrap.min.css`
- `static/css/genesis.css`
- `static/css/genesisofficial.css`
- `static/css/accounts.css`

Main JavaScript files:

- `static/javascript/bootstrap.min.js`
- `static/javascript/css3-animate-it.js`
- `static/javascript/genesisjavascript.js`

## Media

The settings define:

- `MEDIA_ROOT = BASE_DIR / media`
- `MEDIA_URL = /media/`

No populated `media/` folder was found during the first inspection.

## Requirements

The original requirements are:

- Django 2.2.7
- django-bootstrap4 1.0.1
- django-crispy-forms 1.8.0
- beautifulsoup4 4.8.1
- pytz 2019.3
- soupsieve 1.9.5
- sqlparse 0.3.0

## Notes

- The old `venv` folder is not usable on this machine anymore.
- Python is not currently available through `python` or `py` on PATH.
- The project has been adjusted to run from the command line once Python is installed and a fresh virtual environment is created.
