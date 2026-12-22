# JRR (Job Ready Resume), temporary name

A small job-search helper that runs on your own computer, shared free for personal use. This repository only holds release downloads. There is no JRR website, server or account.

## Download (Releases → latest)
- **JRR-v&lt;version&gt;.zip**: full package (Windows includes a portable Python). Unzip, then double-click `Start.bat` (Windows) or `Start.command` (Mac).
- **JRR-app-&lt;version&gt;.zip**: app code only, used by JRR's built-in updater.
- **SHA256SUMS**: checksums. Windows: `certutil -hashfile <file> SHA256`. Mac: `shasum -a 256 <file>`.

## Your data
Everything stays on your computer (the `JRR-Data` folder in your home folder). Settings → "Delete all my data" removes it.

Update check: at most once a day (you can turn it off in Settings), and when you click "Check for updates", JRR asks api.github.com for the latest release. No account, token or personal data is sent. GitHub sees your IP address and handles it under the GitHub Privacy Statement. The developer can see only GitHub's total download counts, not who downloaded.

## Rules JRR follows
- No bots, scraping or auto-login on job portals. You always click the final Apply or Send yourself.
- Your resume never gets a skill, employer, degree, date or number that is not already in it. Every change is shown to you first.
- Every job shows its source. Job APIs are used under their own terms, with your own keys.

## Please note
- Personal, non-commercial use only. You must be 18 or older.
- Provided as-is, without any warranty. Fit %, ATS and match scores are estimates, not guarantees. You are responsible for what you send to employers and for following the terms of the sites and services you use.
- Not affiliated with, endorsed or sponsored by Anthropic, Adzuna, LinkedIn, Naukri, Indeed, GitHub, Microsoft, the Python Software Foundation or any company shown in the app. All names and trademarks belong to their owners.
- "JRR" is a temporary working name.
- Licence: see LICENSE. Third-party parts: see NOTICE.md and the `licenses` folder inside the download.
- Please do not post resumes, emails or other personal data here.
