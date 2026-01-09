# Security Scan Report

## Environment
- OS:
- Python:
- Project: E-OLM-VV (Django)

## Tools Used
- Bandit
- pip-audit
- (Optional) Django `manage.py check --deploy`

## Commands
```bash
bandit -r . -x .venv,venv,migrations,static,media -f txt -o evidence/security/bandit.txt
pip-audit -r requirements.txt -f text > evidence/security/pip-audit.txt
python manage.py check --deploy > evidence/security/django-check-deploy.txt
