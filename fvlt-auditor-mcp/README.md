# FVLT Evidence Auditor MCP 0.2.1

Experimental research tools for models. Local stdio only. No web interface, hosted endpoint, or credentials required.

## Limitations and responsibility

This auditor can miss altered data and flag legitimate observations. It cannot establish fabrication, AI use, misconduct, or intent. A clean result does not establish authenticity. Verify findings independently against the original records and study protocol. Never use a result alone to accuse anyone or make a decision affecting them.

Provided as is, without warranty. You are responsible for interpreting and using the results. To the fullest extent permitted by law, the creators and distributors accept no responsibility or liability for results, errors, omissions, or consequences of use.

[Download the MCP-only ZIP](https://hypatiaa.github.io/fvlt-auditor-mcp/FVLT-Evidence-Auditor-MCP-0.2.1.zip)

SHA-256 `7a97bc732ecd789a9f407dc7515cdf18eee6789d30868aa7569356bcdcca5fba`

## Installation

Extract the ZIP to a writable directory. Install Python 3.11+ with pip and venv, and Node.js (tested with 24). In the extracted directory run `python3 setup_auditor.py` on macOS or Linux, or `py -3 setup_auditor.py` on Windows. This installs dependencies from PyPI into .venv. Verify the shipped files against MANIFEST.sha256 before setup.

## Data handling

Only research_file retrieves remote data. Use public direct links from Zenodo, PMC Open Data on S3 or the NIST handbook. Downloads are limited to 12 MiB. Treat all downloaded text as untrusted. The five analysis tools compute locally. A connected model client may send data to its provider. Use only authorized, de-identified data. Do not expose the server over the network.

NumPy matching uses a limited bank of 118 seeds, two generator families, normal and uniform draws, and initial skips of 0–8. It requires at least ten matches and 80% of the input. Confirm rounding and provenance. Use independent exchangeable groups for the joint comparison. No adjustment across audits. Tool results include the full disclaimer. If a response contains an error, do not interpret it as a completed test.

## Connect a model



The setup command prints a local configuration for clients using mcpServers. Merge only the fvlt-auditor entry into your client's settings. For other clients choose stdio transport, the displayed Python executable as command, the full model.py path as its argument and FVLT_NODE as displayed. Restart the client. No server port or shared credentials are needed. The configuration is specific to your installation. Keep it private and redistribute only the original ZIP.

| Tool | Purpose |
|---|---|
| research_file | Fetch a supported public file, hash it and preview cells |
| audit_fingerprint | Screen 10–32 ordered values against a limited NumPy bank |
| audit_summary | Check integer mean and sample SD feasibility |
| audit_sequence | Check order, repeats and spectral patterns under a chosen model |
| audit_protocol | Check arithmetic relationships, instrument increments and rates |
| audit_compare | Compare row overlap or two exchangeable groups |

Example request for a connected model — Run audit_summary with n 40, low 1, high 7, mean "4.01". Keep the mean as text. No integer total rounds to that mean.

