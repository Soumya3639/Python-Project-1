# Personal Finance Tracker

A simple Python command-line application that helps users track their monthly income and expenses and generates a basic financial analysis report.

## Features

- Collects personal information such as name, age, savings account status, and financial goal.
- Records different sources of monthly income:
  - Main job salary
  - Side hustle/part-time income
  - Other income
- Records common monthly expenses:
  - Rent/Mortgage
  - Food & Groceries
  - Transportation
  - Entertainment
  - Utilities
  - Miscellaneous expenses
- Calculates:
  - Total monthly income
  - Projected annual income
  - Total monthly expenses
  - Monthly savings
  - Projected annual savings
  - Savings rate
  - Expense ratio
  - Expense percentages
  - Financial ratios
- Performs a basic financial health check.
- Displays a final financial analysis report and project summary.

## Technologies Used

- Python 3
- Python built-in `input()` function
- Basic arithmetic operations
- Variables and conditional expressions
- Formatted strings (f-strings)

## How It Works

The program follows these main steps:

1. Collects personal information.
2. Collects monthly income details.
3. Collects monthly expense details.
4. Calculates total income and expenses.
5. Calculates savings and financial ratios.
6. Performs a financial health check.
7. Prints a detailed financial analysis report.

## Calculations

### Total Monthly Income

```text
Total Income = Main Salary + Side Income + Other Income
```

### Monthly Savings

```text
Monthly Savings = Total Income - Total Expenses
```

### Savings Rate

```text
Savings Rate = (Monthly Savings / Total Income) × 100
```

### Expense Ratio

```text
Expense Ratio = (Total Expenses / Total Income) × 100
```

The program also calculates the percentage contribution of each expense category to total expenses.

## Financial Health Checks

The application evaluates several conditions:

- **Saving Money:** Whether monthly savings are greater than zero.
- **Overspending:** Whether total expenses are greater than total income.
- **Emergency Buffer:** Whether monthly savings are at least three times total monthly expenses.
- **High Income Earner:** Whether total monthly income is at least $20,000.
- **High Entertainment Spending:** Whether entertainment accounts for more than 20% of total expenses.

## Project Structure

```text
Personal-Finance-Tracker/
│
├── finance tracker.py
└── README.md
```

## How to Run

Make sure Python 3 is installed on your system.

Run the program from the project directory:

```bash
python "finance tracker.py"
```

The program will ask you to enter your financial information interactively in the terminal.

## Example Inputs

```text
Enter your full name: Soumya
Enter your age: 23
Enter your monthly salary ($): 3000
Do you have a savings account? (yes/no): yes
What's your main financial goal? Build an emergency fund
```

You will then be asked to enter income and expense details.

## Output

The program generates a report containing:

- User profile
- Income breakdown
- Expense breakdown
- Monthly and annual savings
- Savings rate
- Expense ratio
- Financial health checks
- Financial ratios
- A short project summary

## Purpose

This project demonstrates the use of Python fundamentals to build a practical command-line application. It is suitable as a beginner Python project for practicing user input, variables, calculations, formatted output, and basic financial analysis.

## Future Improvements

Possible improvements include:

- Add input validation for negative or invalid values.
- Store financial records in a file or database.
- Track finances for multiple months.
- Add charts and visualizations.
- Add a graphical user interface (GUI).
- Export the financial report to CSV or Excel.
- Add budgeting recommendations based on spending patterns.

## Author

**Soumya S Patil**
