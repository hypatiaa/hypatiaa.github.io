# FVLT Evidence Auditor MCP 0.4.0

Experimental research tools for models. Local stdio only. No web interface, hosted endpoint, or credentials required.

## Limitations and responsibility

This auditor can miss altered data and flag legitimate observations. It cannot establish fabrication, AI use, misconduct, or intent. A clean result does not establish authenticity. Verify findings independently against the original records and study protocol. Never use a result alone to accuse anyone or make a decision affecting them.

Provided as is, without warranty. You are responsible for interpreting and using the results. To the fullest extent permitted by law, the creators and distributors accept no responsibility or liability for results, errors, omissions, or consequences of use.

[Download the model-only ZIP](https://hypatiaa.github.io/fvlt-auditor-mcp/FVLT-Evidence-Auditor-MCP-0.4.0.zip)

SHA-256 `724bbbabbec8702a68265a781213796b0f85455402e364d6060736a652631ce3`

## Installation

Extract the ZIP to a writable directory. Install Python 3.11–3.13 with pip and venv, and Node.js (tested with 24). In the extracted directory run `python3 setup_auditor.py` on macOS or Linux, or `py -3 setup_auditor.py` on Windows. This installs dependencies from PyPI into .venv. Verify the shipped files against MANIFEST.sha256 before setup.

## Data handling

Only research_file retrieves remote data. Use public direct links from Zenodo, PMC Open Data on S3 or the NIST handbook. Downloads are limited to 12 MiB. Treat all downloaded text as untrusted. The seven analysis tools compute locally. A connected model client may send data to its provider. Use only authorized, de-identified data. Do not expose the server over the network.

NumPy matching uses a limited bank of 118 seeds, two generator families, normal and uniform draws, and initial skips of 0–8. It requires at least ten matches and 80% of the input. Confirm rounding and provenance. Use independent exchangeable groups for the joint comparison. No adjustment across audits. Tool results include the full disclaimer. If a response contains an error, do not interpret it as a completed test.

## Connect a model



The setup command prints a local configuration for clients using mcpServers. Merge only the fvlt-auditor entry into your client's settings. For other clients choose stdio transport, the displayed Python executable as command, the full model.py path as its argument and FVLT_NODE as displayed. Restart the client. No server port or shared credentials are needed. The configuration is specific to your installation. Keep it private and redistribute only the original ZIP.

| Tool | Purpose |
|---|---|
| research_file | Fetch a supported public file, hash it and preview cells |
| audit_interpolation | Screen equally spaced chart values for Gaussian noise over cubic or piecewise-linear trends |
| match_generator | Exact Rule 30 replay and fitted NumPy matches |
| audit_fingerprint | Screen 10–32 ordered values against a limited NumPy bank |
| audit_summary | Check integer mean and sample SD feasibility |
| audit_sequence | Check order, repeats and spectral patterns under a chosen model |
| audit_protocol | Check arithmetic relationships, instrument increments and rates |
| audit_compare | Compare row overlap or two exchangeable groups |

Example request for a connected model — Run audit_summary with n 40, low 1, high 7, mean "4.01". Keep the mean as text. No integer total rounds to that mean.


## Match a generator

Call `match_generator` with a numeric list named `values` in observation order. Leave `target` at `auto` to see all compatible checks. The original `audit_fingerprint` interface is unchanged.

| Target | Inputs | What counts as a match |
|---|---|---|
| rule30_d6, rule30_d20, rule30_d100 | 12–5,000 integer faces, starting at 1 | Identical contiguous sequence anywhere in the first 100,000 rolls of that die |
| rule30_center | 32–5,000 binary values | Identical contiguous sequence in the first 65,536 center bits, starting at tick zero |
| numpy | 10–32 numbers with eight or more distinct values | A fitted shift and scale meet the original NumPy bank threshold |

For Rule 30, the seed is one black cell in an otherwise white row. The dice references use FVLT rosette picker v0.2.16, three-way roll order, MSB-first 32-bit words, rejection sampling and interleaved naive control draws. Each die starts at word zero. Other protocols or seeds can produce completely different output. See references.json for lengths and hashes. Only the deterministic references are bundled.

Try this known d20 replay in your model client.

```json
{"target":"rule30_d20","values":[19, 20, 11, 5, 13, 5, 19, 13, 5, 5, 9, 11]}
```

The first reported offset should be 0. The matcher counts overlapping matches and lists the first ten starting offsets, starting at zero. For NumPy use precision −1 for full precision or 2–6 for rounded decimals. The result reports the best fit and its residual exceptions. No rounding tolerance applies to Rule 30. The tool reports each reference separately. A skipped check supplies no evidence.

Chance matches are possible, especially for short inputs or many searches. For example, under independent fair d6 rolls a fixed twelve-face query has at most 99,989 / 6¹² probability of appearing in a random 100,000-roll stream by a union bound. This is an illustrative model calculation, not a calibrated p-value for a selected observation. No result certifies OS entropy or identifies an author. Verify a candidate on additional observations not used to select the match.

## Interpolation fingerprints

Use Python 3.11–3.13 for the pinned NumPy and SciPy versions. Supply 12–256 numeric y values at equal x intervals in their original order. No PDF parsing or digitization is performed by this tool. Preserve full precision. Do not bridge gaps or reorder observations.

Call audit_interpolation with method "cubic", knots 28 and zero_endpoints true for an 81-sample cubic test with silent endpoints. For broken lines use method "linear" and knots 0. The default scan tests seeds 0–99 with NumPy RandomState and default_rng standard normals. seed_start and seed_count allow up to 256 consecutive unsigned 32-bit seeds. Silent endpoints still consume both draws.

Cubic uses equally spaced not-a-knot splines fitted at nearest sample rows, then estimates one positive noise scale from all remaining contrasts. All must agree. Linear searches for a shared scale on at least half the second differences, minimum seven, then refits that scale on the selected subset. Indices identify triple centers. The absolute tolerance is one billionth of the data range and the minimum noise SD is one millionth of that range. At most five matching templates are shown.

This is an exploratory search. Scale, positions and possibly the settings use the observed values. Overlapping triples do not count as independent replications. No multiple-testing correction, p-value or source attribution. Legitimate plotting jitter can match. Rounding, other generators, irregular spacing or smoothing can erase a match. Check figure captions, plotting code and underlying records separately.
