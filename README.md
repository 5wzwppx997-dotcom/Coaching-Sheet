[README.md](https://github.com/user-attachments/files/36771798/README.md)

# Peerless Coach Sheet

A Google Apps Script that automates weekly program planning and athlete reviews for my strength coaching business, Peerless Performance Systems.

**Problem:** Each athlete has a training spreadsheet. Building the next week and reviewing the last one by hand meant repeating the same steps for every athlete.

## What it does

It adds a "Peerless" menu to Google Sheets with four actions:

| Action | Result |
| --- | --- |
| Set up this athlete | Clears the sample data and lays out week 1 |
| Start next week | Copies the latest program forward with logged numbers left blank |
| Review latest week | Builds a one-page report: check-ins, main lifts, targets, and a six-week trend |
| Fix formulas | Reapplies the calculated columns to every row |

## Details worth a look

- Setup refuses to run on a file that already belongs to an athlete, so it cannot erase real data.
- Columns are found by header name, so reordering them does not break the script.
- Formulas live in one hidden template tab instead of being repeated in the code.

## Use

The script needs the matching spreadsheet template (Athlete, Weeks, Sessions, Sets, Competitions, Targets, Tests, and `_Templates` tabs), which is not included. In Google Sheets, open Extensions > Apps Script, paste in `Code.gs`, save, and reload.

No client data is in this repository.
