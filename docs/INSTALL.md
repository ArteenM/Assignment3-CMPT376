# Installing & Running Loglens

This guide walks you through downloading LogLens, configuring python, and your first usage. For an overview of what LogLens does, see the [README](../README.md).

## Before you start

You need:

- **Python 3.10 or newer.** LogLens uses only the standard library, no need to install pip.
- **A terminal** to type commands.
- **A CSV log file** to analyze. A sample file is provided in the repository for testing the program.

### Check your Python version

Run: 
```bash
python --version
```

If the command is not found, or reports a version older than 3.10, try `python3 --version` or `py --version`. Use whichever reports a version of 3.10 or newer. If none reports a version, install a version of Python from [python.org](https://www.python.org/downloads/) first.

## Step 1: Get the files

1. Open the repository's main page on Github.
2. Select the green **Code** button, then click **Download ZIP**.
3. Extract the ZIP file to a folder.

If you already use GIT, you can clone the repository instead.

## Step 2: Go to the repository root

The repository root is the folder that contains `loglens.py`. It also contains the `data` and `docs` folders. You must run LogLens from this folder. 

1. In your terminal, navigate to the folder you extracted the ZIP file into using `cd`.
2. List the folders contents to confirm `loglens.py` is installed by using either `ls` (MacOS and Linux) or `dir` (Windows).

If `loglens.py` is not listed, then you are either in the wrong folder or failed the installation. 

## Step 3: Test LogLens on the sample file provided

From the repository root, run:

```bash
python loglens.py --file /data/sample_logs.csv --level ERROR
```

You should see an output of:

```text
Records matching ERROR: 2
```

To count all records, leave out `--level`:

```bash
python loglens.py --file /data/sample_logs.csv
```

You should see an output of:

```text
Records matching ALL: 6
```

If your output matches, LogLens is working.
## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
