# CyberSentryAI

## Project Overview
CyberSentryAI is an AI-powered security log analysis tool developed for the IS2083 Lab 7 Capstone Project.

## Features
- Automated security log analysis
- Benign, suspicious, and malicious event classification
- CSV and JSON report generation
- Automated Sigma rule generation
- Unit testing with Pytest
- Static security analysis with Semgrep
- GitHub Actions continuous integration

## Installation

```bash
git clone https://github.com/brothees1710/CyberSentryAI.git
cd CyberSentryAI
pip install -r requirements.txt
```

## Usage

```bash
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt --limit 25
```

## Testing Results
- Unit tests: 5 passed
- Local Semgrep scan: 0 findings in logtriage.py
- GitHub Actions: Successful workflow execution
- Repository-wide Semgrep scan: 2 findings involving unpinned GitHub Actions references

## Demonstration Results
- Total events analyzed: 25
- Benign: 16
- Suspicious: 8
- Malicious: 1

## Security Limitations
AI-generated classifications and Sigma rules require human review and validation before production use.

## License
MIT License.

## Author
Angel Hernandez
