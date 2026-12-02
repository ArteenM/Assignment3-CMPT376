# LogLens: count records in a CSV log file by level

LogLens is a local, command-line Python script that counts the records in a CSV log file. You can count every record or only those with a specific log level (`INFO`, `WARN`, or `ERROR`).

## What LogLens does and does not do

| LogLens does | LogLens does not |
|---|---|
| Read a CSV log file and count records by log level | Repair, rewrite, or otherwise modify your CSV file |
| Run entirely on your own computer | Transmit, upload, or store your data anywhere else |
| Report a count | Diagnose system failures or explain what went wrong |

## Requirements

- **Python 3.10 or newer.** LogLens uses only the Python standard library, so there is nothing else to install (no `pip install` and no third-party packages).
- **A terminal** where you can run commands.
- **A CSV log file** in the format described in [Input format](#input-format).

## Quick start

1. **Get the files.** On the repository's GitHub page, select the green **Code** button, then **Download ZIP**, and extract the ZIP file. (If you already use Git, you can clone the repository instead.)
2. **Open a terminal in the repository root**, the folder that contains `loglens.py`. See [docs/INSTALL.md](docs/INSTALL.md) for how to find it.
3. **Run LogLens on the included sample file:**

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

On some computers the Python command is `python3` or `py` instead of `python`. Use whichever one works on yours.

## Usage

Run LogLens from the repository root:

```bash
python loglens.py --file <path-to-your-csv> [--level <LEVEL>]
```

| Option | Required? | Description |
|---|---|---|
| `--file` | Yes | Path to the CSV log file to read. |
| `--level` | No | Count only records with this level: `INFO`, `WARN`, or `ERROR` (uppercase). If omitted, all records are counted. |

For example, to count all records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To list the valid options, run:

```bash
python loglens.py --help
```

## Input format

Your file must be a CSV file whose header row has these column names, spelled exactly as shown and in lowercase:

| Column | Contents |
|---|---|
| `timestamp` | When the event happened |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | A description of the event |

Here is the included sample file, `data/sample_logs.csv`, which has six records:

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
2026-01-03T09:12:00Z,INFO,Retry started
2026-01-03T09:15:00Z,ERROR,Connection lost again
2026-01-03T09:20:00Z,WARN,Disk capacity low
```

It is safe to experiment with. Two of its records have the level `ERROR`, which is why the quick start reports a count of 2.

## Getting help

- **Installation and running problems:** see [Troubleshooting in docs/INSTALL.md](docs/INSTALL.md#troubleshooting).
- **Bugs or questions:** open an issue in this repository. Describe what you ran, what you expected, and what happened.
- **Privacy:** logs can contain private or sensitive information. Do not post your real log data in a public issue. Describe the problem in words and, if an example helps, include a small, sanitized sample with the sensitive details removed or replaced.
