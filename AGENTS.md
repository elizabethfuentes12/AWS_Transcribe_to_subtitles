# AGENTS.md

CDK (Python) app: an MP4 uploaded to the input S3 bucket triggers Amazon Transcribe (SRT); a second Lambda translates the SRT with Amazon Translate into the target-language bucket. aws-cdk-lib 2.277.0, Lambda runtime Python 3.13.

## Commands
Run from `CDK_code/`:
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest tests -q      # one smoke test that synthesizes the stack
cdk synth                      # needs the CLI: npm install -g aws-cdk
cdk deploy                     # creates real AWS resources (S3, Lambda, IAM)
```
No linter or build step is configured.

## Gotchas
- `SOURCE_LANG_CODE` / `TARGET_LANG_CODE` (Transcribe codes like `es-ES`) and `REGION_NAME` are constants at the top of `CDK_code/cdk_code/cdk_code_stack.py`. The translate Lambda gets only the first two letters (`[0:2]`); the Transcribe Lambda gets the full code.
- `app.py` has no `env=` on purpose: the stack is environment-agnostic. The Lambdas read their region from `ENV_REGION_NAME`, set by the stack.
- Lambda handlers use only `boto3` from the runtime; there are no layers. Do not add third-party imports to them.
- `CDK_code/cdk.out/` is committed synth output. Regenerate it with `cdk synth`; never edit it by hand.
- `CDK_code/tests/unit/test_cdk_code_stack.py` is the generated CDK stub, not real coverage.
- `email` in the stack is a placeholder (`YOUR-EMAIL`); keep it a placeholder.
- Transcribe accepts MP4 files up to 2 GB.

## Boundaries
- Always: run `python -m pytest tests -q` and a synth after changing the stack or handlers; keep Lambda `runtime` on a currently supported Python version.
- Ask first: `cdk deploy` or `cdk destroy`; changing bucket names or IAM policies; changing the supported language pair.
- Never: commit AWS account IDs, ARNs, real bucket names or credentials; hardcode new service or model identifiers without checking the official AWS docs.
