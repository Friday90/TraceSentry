# TraceSentry demo

TraceSentry classifies security log entries, exports structured results, and drafts detection rules using an OpenAI-compatible model. A future improvement would be automated validation of generated Sigma rules.

## Walkthrough (2–3 minutes)

Configure the Qwen environment privately before capturing the screen. Show these commands and their actual output:

```bash
python logtriage.py --help
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --limit 25 --rule sigma --rule-out rule.txt
cat rule.txt
python -m pytest
semgrep scan --config auto logtriage.py
```

Open `results.csv` and `rule.txt` for review. On PowerShell, use `Get-Content rule.txt` instead of `cat` if desired.

## Demo evidence

Pending: add the actual recording link or labeled screenshots here after a successful live run. Do not show the API key.
