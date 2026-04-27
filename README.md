# Overdraft Status

This project is a lightweight web dashboard that reads four live values from your Google Sheet and displays them in a browser-friendly status page.

## Live values shown

- Overdraft Limit from `O2`
- Overdraft Withdrawn from `R2`
- Overdraft Remaining from `R3`
- Total Interest Accrued from `R4`

## Main file

- Web app page: [index.html](C:/Users/lenovo/Documents/Codex/2026-04-27/i-want-to-build-an-application-2/index.html)

## How it works

The page reads your sheet from the public Google Sheets visualization endpoint and refreshes every 60 seconds.

Current mapping:

- `O2` -> Overdraft Limit
- `R2` -> Overdraft Withdrawn
- `R3` -> Overdraft Remaining
- `R4` -> Total Interest Accrued

## Upload to GitHub

1. Create a new GitHub repository.
2. Upload the files from this folder.
3. Make sure `index.html` stays in the repository root.

## Publish as a public link with GitHub Pages

1. Open the repository on GitHub.
2. Go to `Settings` -> `Pages`.
3. Under `Build and deployment`, choose `Deploy from a branch`.
4. Select the main branch and the `/ (root)` folder.
5. Save the settings.
6. GitHub will give you a public web link for the dashboard.

## Important note

Your Google Sheet needs to remain shared in a readable way for the page to load the live values directly.
