# AX Talent Projects

This repository contains three independent Codex workflow prototypes. Each reads local example files, runs a small Python command-line workflow, and writes reviewable output files. There is no shared application server or top-level installer.

## Projects

| Project | Workflow |
| --- | --- |
| [`guru-avatar`](./guru-avatar/README.md) | Turn sample financial indicators and investment-philosophy lenses into educational analysis and run a phrase-based compliance check. |
| [`missing-doc-hunter`](./missing-doc-hunter/README.md) | Compare a PBC request list with an evidence manifest, flag gaps for review, and draft a report and follow-up email. |
| [`musinsa-smell-remover`](./musinsa-smell-remover/README.md) | Score similarity risk in sample fashion products and generate alternative outfit recommendations. |

Each project has its own `PROBLEM.md`, `VERIFICATION.md`, sample inputs, outputs, tests, Codex plugin manifest, and skill definition. See the linked project README for its assumptions, output details, and limitations.

## Requirements and setup

- Python 3.
- No third-party Python packages are required. The tools use the standard library and local sample files.

Clone or download the repository. For a fresh checkout:

```bash
git clone https://github.com/sskys18/ax-talent.git
cd ax-talent
```

No dependency installation or API credentials are needed for the included examples. Generated files are written under that project's `src/outputs/` directory. Run each workflow block below from the repository root in a fresh shell, or enter the named project directory and omit its initial `cd` line.

Within each project, `src/.codex-plugin/` and `src/skills/` contain its Codex plugin metadata and workflow instructions. There is no repository-wide plugin installer; use the relevant project package with your Codex setup, or run the tools directly as shown below.

## guru-avatar

The report generator reads the profile, stock metrics, public holdings, and lens definitions, then produces Markdown and JSON educational output. Run the phrase check against the Markdown report before a person reviews it.

```bash
cd guru-avatar
python3 src/tools/guru_lens.py \
  --metrics src/examples/stock_metrics.csv \
  --holdings src/examples/public_holdings.csv \
  --lenses src/examples/guru_lenses.json \
  --profile src/examples/user_profile.json \
  --out-dir src/outputs
python3 src/tools/compliance_check.py \
  --report src/outputs/guru_avatar_report.md \
  --out src/outputs/compliance_check.md
python3 -m unittest discover src/tests
```

The report is an educational decision aid, not investment advice. Its indicators and scores are heuristics over the provided samples. It does not fetch current prices or news, and a human must verify facts and wording before use.

## missing-doc-hunter

The first command compares the PBC requests with the evidence manifest and writes a JSON submission manifest. The second turns that manifest into a review report, a missing-items summary, and a follow-up email draft.

```bash
cd missing-doc-hunter
python3 src/tools/doc_matcher.py \
  --requests src/examples/pbc_requests.csv \
  --evidence src/examples/evidence_manifest.csv \
  --trial-balance src/examples/trial_balance.csv \
  --out src/outputs/submission_package_manifest.json
python3 src/tools/report_writer.py \
  --manifest src/outputs/submission_package_manifest.json \
  --out-dir src/outputs
python3 -m unittest discover src/tests
```

The matcher evaluates metadata in the manifest. It does not open or validate the underlying evidence files. `Ready` means only that the sample manifest has no obvious missing signal; it is not an audit conclusion. Review uncertain items and all final judgments manually.

## musinsa-smell-remover

First score the sample product catalog using rankings, review signals, and the user request. Then generate recommendation outputs from those scores.

```bash
cd musinsa-smell-remover
python3 src/tools/clone_risk.py \
  --products src/examples/products.csv \
  --rankings src/examples/rankings.csv \
  --reviews src/examples/reviews.csv \
  --request src/examples/user_request.json \
  --out-dir src/outputs
python3 src/tools/outfit_report.py \
  --products src/examples/products.csv \
  --scores src/outputs/clone_risk_scores.csv \
  --request src/examples/user_request.json \
  --out-dir src/outputs
python3 -m unittest discover src/tests
```

The score describes similarity risk in the supplied sample data. It is not a live popularity, inventory, fit, or style-quality signal. Review recommendations for availability, fit, and user preferences before use.

## Outputs and verification

Each project writes generated files to its own `src/outputs/` directory. Run its test command from that project's root. The `submission-zips/` directory contains packaged project archives. Existing generated outputs and project-specific verification notes provide examples, but rerunning a workflow replaces files with the same output names.