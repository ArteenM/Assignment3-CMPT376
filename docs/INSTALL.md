# Installing & Running LogLens

This guide walks you through downloading LogLens, checking your Python installation, and running the program. For an overview of what LogLens does, and CSV requirements, see the [README](../README.md).

## Before you start

You need:

- **Python 3.10 or newer.** LogLens uses only the standard library, no need to install pip.
- **A terminal** to type commands.
- **A CSV log file** to analyze. A sample file is provided in the repository for testing the program.

### Check your Python version

Open a terminal and run: 
```bash
python --version
```

If the command is not found, or reports a version older than 3.10, try:
```bash
python3 --version
```
Or: 
```bash
py --version
```

Use whichever command identifies Python 3.10 or newer. If none of these commmands works, install Python from [python.org](https://www.python.org/downloads/).

## Step 1: Download the files

1. Open the [LogLens GitHub repository](https://github.com/ArteenM/Assignment3-CMPT376).
2. Select the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to a folder on your computer.

## Step 2: Open the repository root

The repository root is the main folder containing `loglens.py`. It also contains the `data` and `docs` folders. You must run LogLens from this folder. 

1. Open a terminal.
2. Navigate to the extracted repository folder using the `cd` command.
3. List the contents of the current directory using `ls` (macOS and Linux) or `dir` (Windows).
4. Confirm that `loglens.py` appears in the listed output.

If `loglens.py` is not listed, check that you are in the correct folder. 

## Step 3: Test LogLens on the sample file provided

From the repository root, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

You should see an output of:

```text
Records matching ERROR: 2
```

To count all records instead of filtering by log level, leave out the `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

You should see an output of:

```text
Records matching ALL: 6
```

If your output matches these examples, LogLens is working.

## Troubleshooting

### Python version command not found

Try using python3 or py instead of python. Verify the reported version is Python 3.10 or newer.

### File not found 
-Confirm that your terminal is in the repository root folder.
-Make sure `loglens.py` and the `data` folder are there.
-Verify that the CSV file path is spelled correctly.

### CSV input problems 
-Confirm that your file is a CSV
