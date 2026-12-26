# Troubleshooting

## "File could not be read" (app or script)
- Make sure the file is a `.json` file.
- Make sure it is not empty.
- If someone edited it, make sure commas/brackets are correct.

## "SHAPE_UNSUPPORTED" or "not an audit-output payload"
- The validator `validate_audit_json.py` expects audit-output JSON (`schema_version`, `claim_summary`, `findings`).
- Raw claim fixtures (like `Health/fixtures/claim_fixtures.json`) use a different format. Use the plain-English summary tool or the engine/CLI for those.

## "Project file check failed"
- Run: `python3 Health/src/fixtures_manifest_tool.py verify --json`
- If you changed tracked files on purpose, run: `sh scripts/refresh_manifest.sh`
- If you did not change files, restore from Git.

## "Permission denied"
- Run: `chmod +x scripts/*.sh`

## No Python found
- Install Python 3. In Termux: `pkg install python`

## Still stuck
- Read `START_HERE.md`
- Run: `sh scripts/run_all_checks.sh`
