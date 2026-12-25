# Personal Expense Tracker

A command-line Python app for recording expenses and saving them to a CSV file.

## Features

- Add expenses with a date, category, amount and description
- View all recorded expenses
- Save expenses to `expenses.csv`
- Load saved expenses automatically at startup
- Save automatically when you exit through the menu
- Reject negative or non-numeric amounts

## Requirements

- Python 3.6 or later
- No third-party packages (uses only `os` and `csv`)

## Usage

Clone or download this repository, then run this from the project folder:

```bash
python personal_expense_tracker.py
```

Choose an option from the menu:

| Option | Action |
|--------|--------|
| 1 | Add a new expense |
| 2 | View all expenses |
| 3 | Track budget progress (see Known Issues) |
| 4 | Save expenses to file |
| 5 | Save and exit |

## Data Storage

Expenses are stored in `expenses.csv` in the folder you run the program from, with these columns:

```
date,category,amount,description
```

## Known Issues

- The menu has no option to set a monthly budget, so budget tracking cannot be used yet.
- Dates are not validated.
- Budget tracking is written to total all expenses, not only those from the current month.
- The budget is not saved between sessions.

## Background

Originally written in Google Colab.
