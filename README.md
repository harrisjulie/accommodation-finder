# Accommodation finder (the first version)

A one-page tool for looking up workplace accommodations by disability, limitation, barrier or work
function. Checked against the files on 2026-12-22.

**This is not the version people should be sent to.** The maintained finder is the one on ernesty.com
(`/tools/accommodation-finder`). Its page and its data live in the `ernest-website` repository. Changing the
files here does not change that page.

## What is here

| File | What it is |
|---|---|
| `index.html` | The whole tool. It loads the six data files below from this repository's `main` branch on GitHub, so a merged change to them changes the page. |
| `accommodations.json` (581), `disabilities.json` (145), `limitations.json` (141), `barriers.json` (127), `functions.json` (110) | The lists |
| `relationships.json` | What connects them |
| `app.py`, `load_to_database.py`, `setup_all.py`, `process_askjan_data.py`, `Procfile`, `railway.json`, `requirements.txt` | An earlier, separate design: a web service with a PostgreSQL database. `index.html` does not use it. |
| `Disability Database Info Total.txt`, `parsed_disabilities.json`, `all_data.json`, the `.xlsx` | Source material and earlier exports |
| `validate_relationships.py` | A data check. It looks in a `data/` folder that does not exist, so it fails as it stands. |

There are no tests. To see the page, open `index.html` in a browser with an internet connection.

## Older documents

`ACTION_PLAN.md`, `SETUP_INSTRUCTIONS.md`, `DEPLOY_NOW.md`, `RAILWAY_DEPLOYMENT_GUIDE.md`,
`cloud_hosting_and_implementation_plan.md` and `claude_prompts.txt` are plans from before the tool was built.
They are kept as history. Do not follow them.

This repository is public. Never put a password, token or anything about a customer in it.
