# TraceSentry

TraceSentry is an AI-powered security log triage tool developed for IS2083 Advanced Scripting. It uses an OpenAI-compatible language model to classify security log entries and assist with detection engineering.

## Features

- Structured JSON classifications: BENIGN, SUSPICIOUS, or MALICIOUS, with a severity from 1 to 5 and a reason.
- Input validation and an UNKNOWN fallback for invalid model responses.
- Batch processing of security logs with concurrent requests.
- CSV and JSON exports for review.
- AI-assisted Sigma detection rule generation.
- Prompt injection defenses that treat log entries as untrusted data.
- Offline unit tests for parsing, fallback behavior, and input validation.

## Getting started

Install the Python dependency:

```bash
pip install openai
```

Open the Lab 6 notebook in Jupyter when available in this repository. Place your authorized log dataset in the notebook directory and configure the model endpoint at runtime. The notebook prompts for the API key using Python's getpass module when the QWEN_API_KEY environment variable is unset.

Run the cells in order. The notebook processes up to 200 nonempty log entries and produces:

- triage_results.csv
- triage_results.json
- detection_rule.txt

The offline tests do not require a model server.

## Security and limitations

Never commit API keys, credentials, or sensitive production logs. Prompt hardening reduces but does not eliminate prompt injection risk. AI-generated classifications and detection rules require human review and validation before operational use. The generated rule is experimental.

## Project history

Lab 5 introduced the original security log triage notebook. Lab 6 extends that project with structured results, batch analysis, detection rules, prompt hardening, and offline testing.

## License

MIT — see [LICENSE](LICENSE).
