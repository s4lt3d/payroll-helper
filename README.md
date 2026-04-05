# Payroll Helper

Variant of the payroll calendar adapted for Alberta statutory holidays.

## Features

- Same bi-weekly payroll calendar functionality as `payroll-calendar`
- **Alberta holidays:** Defaults to Alberta statutory holiday dates (note: dates need verification)
- All other features identical to the base payroll calendar tool

## Requirements

- Python 3.6+ (standard library only)

## Installation

No external dependencies needed.

## Usage

**Basic usage:**
```bash
python payroll.py
```

**With CLI arguments:**
```bash
python payroll.py --start 2025-06-15 --periods 26 --holidays ab_holidays_2025.csv
```

### CLI Arguments

- `--start DATE` — Start date for the first period (format: `YYYY-MM-DD`)
- `--periods N` — Number of pay periods to generate (default: 26)
- `--holidays FILE` — CSV/TSV file with statutory holidays

## Output

Printed to console: table showing each period's end date and corresponding pay date

## Configuration

Edit these constants at the top of the file:

- Fallback Alberta holiday set

## Notes

- ⚠️ **Alberta holiday dates need verification** — Check against official AB government holiday calendar before use
- For Ontario holidays, use the `payroll-calendar` tool instead
