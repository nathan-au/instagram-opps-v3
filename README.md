# instagram-opps-v3: Find who doesn't follow you back

A Python script that compares your Instagram followers and following lists and prints your "opps": accounts you follow that don't follow you back.

It works from your Instagram data export, so it never asks for your password.

## How it works

1. Reads your followers and following lists from the export.
2. Finds accounts in "following" that are missing from "followers".
3. Visits each of those profiles in a headless Chromium browser ([Playwright](https://playwright.dev/python/)) and drops the ones that show "Profile isn't available".
4. Prints the remaining accounts and the elapsed time.

A browser is needed for step 3 because Instagram renders profile pages with JavaScript.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install playwright
playwright install chromium
```

## Get your data

1. In Instagram's Accounts Center, request a download of your information. Choose **JSON** format, include followers and following, and set the date range to all time.
2. Unzip it and put the `connections/` folder next to the script:

```
connections/
└── followers_and_following/
    ├── followers_1.json
    └── following.json
```

`connections/` is gitignored, so your data is not committed.

## Usage

Run from the repository root:

```bash
python3 instagram_opps_v3.py
```

## Limitations

- Only `followers_1.json` is read. If your export splits followers across several files, the results will include people who do follow you.
- Profiles are checked one at a time, so long lists take a while.
- The availability check depends on the text of Instagram's page and can stop working if Instagram changes it or blocks automated visits.
- Instagram's terms restrict automated access. Use it at your own risk.
