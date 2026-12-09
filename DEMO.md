# CyberSentryAI – Capstone Demonstration

## 1. Run the Application

```bash
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt --limit 25
```

## 2. Demonstration Results

- Total events analyzed: 25
- Benign events: 16
- Suspicious events: 8
- Malicious events: 1

## 3. Generated Output Files

- results.csv
- results.json
- rule.txt

## 4. Unit Testing

```bash
python -m pytest
```

Result: 5 tests passed.

## 5. Security Analysis

```bash
semgrep scan --config auto logtriage.py
```

Result: Zero findings in the application file.

The repository-wide scan identified two unpinned GitHub Actions references that require further security improvement.

## 6. Continuous Integration

The GitHub Actions workflow completed successfully.

## 7. Conclusion

CyberSentryAI demonstrates how artificial intelligence can assist cybersecurity analysts with log classification, suspicious activity detection, and automated detection rule generation. AI-generated results and Sigma rules require human verification before production use.
