# RMM/PSA Detector
## V1.0
### Dr. Robert Li

Detect RMM, PSA, and Helpdesk software platforms from a list of URLs.

## Overview

This tool scans company websites to identify what IT service management software they use.

## Installation

Clone down this repo then navigate to the folder in your terminal.

Recommend that you spin up a Python `venv` for this: 

```bash
virtualenv env; # creating virutal environment, you only need to do this the first time
source env/bin/activate; # activate it, do this everytime
```

Before installing dependencies:

```bash
pip install -r requirements.txt
```

## Usage

```bash
python rmm-psa-detector.py input_file output.csv [options]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `input_file` | Input file containing URLs (CSV or TXT format) |
| `output.csv` | Output CSV file for results |
| `--column` | Name of the URL column in input file (default: `URL`) |
| `--threads` | Number of concurrent scans (default: `10`) |

### Examples

```bash
# Basic usage with CSV
python rmm-psa-detector.py companies.csv results.csv

# Using a TXT file
python rmm-psa-detector.py urls.txt results.csv

# Custom column name (for CSV files)
python rmm-psa-detector.py leads.csv output.csv --column Website # Default: URL

# Slower, gentler scanning
python rmm-psa-detector.py companies.csv results.csv --threads 3 # Default: 10 (Aggressive - can rate limit, exhaust threads on your machine)
```

## Input File Formats

The script accepts two input formats: **CSV** and **TXT**.

### CSV Format (Comma-Delimited)

Standard CSV with a header row. Use `--column` to specify which column contains URLs.

**Example: `companies.csv`**
```csv
Company,URL,Industry
Acme Corp,https://acme.com,Manufacturing
TechStart,techstart.io,Technology
ServicePro,www.servicepro.com,Services
```

Usage:
```bash
python rmm-psa-detector.py companies.csv results.csv --column URL
```

### TXT Format (One URL Per Line)

Plain text file with the header on the first line, followed by one URL per line.

**Example: `urls.txt`**
```
URL
https://acme.com
techstart.io
www.servicepro.com
example.org
```

Usage:
```bash
python rmm-psa-detector.py urls.txt results.csv
```

### TXT Format (Comma-Delimited)

TXT files with commas are treated as CSV format.

**Example: `leads.txt`**
```
Name,Website,Notes
Acme Corp,https://acme.com,Priority lead
TechStart,techstart.io,Follow up
```

Usage:
```bash
python rmm-psa-detector.py leads.txt results.csv --column Website
```

### Notes

- URLs don't need `https://` prefix - the script adds it automatically
- Empty lines in TXT files are skipped
- The script auto-detects format based on commas or file extension

## Detection Methods

| Method | Description |
|--------|-------------|
| DNS CNAME | Resolves CNAME records to find vendor domains |
| DNS TXT | Checks TXT records for vendor verification strings |
| URL Pattern | Matches known vendor domains in URLs |
| HTTP Redirect | Follows redirects to detect vendor hosting |
| HTTP Headers | Inspects response headers for vendor signatures |
| Cookies | Matches session cookie names |
| Favicon Hash | MMH3 hash matching (Shodan-compatible) |
| Asset Paths | Scans JS/CSS paths for vendor patterns |
| Meta Tags | Checks generator and application-name meta tags |
| Form Fields | Fingerprints login forms by field names |
| HTML Source | Regex pattern matching in page source |
| Portal Discovery | Finds and analyzes support/portal links |

## Currently Detected Platforms

### PSA (Professional Services Automation)
- HaloPSA
- Syncro
- ConnectWise Manage
- Autotask
- Kaseya BMS
- Accelo
- Tigerpaw

### RMM (Remote Monitoring & Management)
- NinjaOne (NinjaRMM)
- Datto RMM
- Kaseya VSA
- Atera
- Pulseway
- Action1
- Level
- N-able
- SuperOps
- Addigy

### Remote Access
- ConnectWise Control (ScreenConnect)
- TeamViewer
- Splashtop
- GoTo Resolve
- AnyDesk

### Helpdesk / ITSM
- Zendesk
- Freshdesk / Freshservice
- ServiceNow
- Jira Service Management
- ManageEngine
- Spiceworks

## Output Format

| Column | Description |
|--------|-------------|
| Input URL | Original URL from input file |
| Detected Software | Platform name or "Not Detected" |
| Category | PSA, RMM, Remote Access, Helpdesk/ITSM |
| Method | Detection method used |
| Evidence | Specific indicator found |

## Configuration

Edit these constants in the script to adjust behavior:

```python
TIMEOUT = 10        # HTTP request timeout in seconds
MAX_THREADS = 10    # Default concurrent threads (10-20 is aggressive, 1-5 is conservative)
USER_AGENT = '...'  # Browser user agent string. Default: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36'
```

## Adding Custom Signatures

To detect additional platforms, add entries to the signature dictionaries at the top of the script:

```python
HTML_SIGNATURES = {
    'NewPlatform': [r'pattern1', r'pattern2'],
}

DOMAIN_SIGNATURES = {
    'NewPlatform': ['newplatform.com', 'np-hosted.com'],
}
```

## License

MIT
