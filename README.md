# Payroll Management System

A group project to develop a payroll management application using Python and Flask.

> **Project status:** Initial setup and planning. Features are not implemented yet.

## Project goals

The system is intended to manage employee information and payroll processing, including salary calculations, allowances, deductions, bonuses, and monthly payslips.

The final implementation will be guided by the group's approved project requirements and documented decisions.

## Technology

- Python 3.10+
- Flask
- SQLite
- HTML, CSS and JavaScript
- pytest for automated tests
- ReportLab for PDF payslips (if retained in the approved design)

## Repository layout

```text
app/                 Application package and backend modules
templates/           HTML templates
static/css/          Stylesheets
static/js/           Browser-side JavaScript
tests/               Automated tests
docs/                Project decisions and documentation
exports/             Local generated exports (not employee data for Git)
requirements.txt     Python dependencies
```

## Getting started

1. Install Python 3.10 or newer.
2. Clone this repository.
3. Create and activate a virtual environment.
4. Install dependencies with `pip install -r requirements.txt`.
5. Follow the setup and contribution instructions in [docs/DEVELOPMENT_WORKFLOW.md](docs/DEVELOPMENT_WORKFLOW.md).

The application entry point and run instructions will be added when the application structure is agreed and implemented.

## Contribution rules

- Do not push directly to `main`.
- Start team work from the latest `dev` branch.
- Work on the branch assigned to your team.
- Submit a Pull Request from your team branch into `dev`.
- Test your changes and request review before merging.
- Do not commit passwords, API keys, real employee records, or local database files.

## Project documentation

- [Development workflow](docs/DEVELOPMENT_WORKFLOW.md)
- [Project decisions](docs/PROJECT_DECISIONS.md)

## Project deadline

**31 January 2027**
