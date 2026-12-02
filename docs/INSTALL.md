# Installing & Running Loglens

This guide walks you through downloading LogLens, configuring python, and your first usage. For an overview of what LogLens does, see the [README](../README.md).

## Before you start

You need:

- **Python 3.10 or newer.** LogLens uses only the standard library, no need to install pip.
- **A terminal**
- **A CSV log file** to analyze. A sample file is provided in the repository for testing the program.

## Check your Python version

Run: 
```bash
python --version
```

If the command is not found, or reports a version older than 3.10, try `python3 --version` or `py --version`. Use whichever reports a version of 3.10 or newer. If none reports a version, install a version of Python from [python.org](https://www.python.org/downloads/) first.

Run this command:

pip install loglens

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
