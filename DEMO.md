# TraceSentry demonstration

TraceSentry classifies security log entries, exports structured results, and drafts detection rules using an OpenAI-compatible model. The following labeled screenshots document an actual run of the Lab 7 capstone in JupyterLab. Credentials are not shown.

## 1. Command-line options

`python logtriage.py --help`

![CLI options](docs/demo-1.png)

## 2. Live analysis

```bash
python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --limit 25 --rule sigma --rule-out rule.txt
```

The live run classified 25 entries: 16 benign, 8 suspicious, and 1 malicious. It generated [CSV results](results.csv), [JSON results](results.json), and a [Sigma rule](rule.txt).

![Live analysis and exports](docs/demo-2.png)

## 3. Generated detection rule

`cat rule.txt`

![Generated Sigma rule](docs/demo-3.png)

The rule is experimental; review it and validate field mappings and false positives before deployment.

## 4. Offline unit tests

`python -m pytest`

![Five passing tests](docs/demo-4.png)

All five provided tests passed. The local Semgrep scan reported zero findings across 290 rules. [GitHub Actions](https://github.com/Friday90/TraceSentry/actions) documents continuous integration.

## Future improvement

Add automated validation of generated Sigma rules and evaluate detection accuracy against labeled security logs.
