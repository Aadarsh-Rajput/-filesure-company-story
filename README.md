<div align="center">

<img src="./banner.svg" width="100%" alt="A Company's Story" />

<br />

<img src="https://img.shields.io/badge/HTML-0e75b6?style=for-the-badge" alt="HTML" /> <img src="https://img.shields.io/badge/CSS-0e75b6?style=for-the-badge" alt="CSS" /> <img src="https://img.shields.io/badge/JavaScript-0e75b6?style=for-the-badge" alt="JavaScript" /> <img src="https://img.shields.io/badge/Data%20Visualization-0e75b6?style=for-the-badge" alt="Data Visualization" />
<img src="https://img.shields.io/badge/License-MIT-e8830c?style=for-the-badge" alt="MIT License" />

</div>

FileSure AI Builder Internship project by Aadarsh Rajput.

## What I built
A single responsive web page that turns fictional company filings into a simple story for business owners, CAs and lawyers. It shows year-by-year revenue and profit, a timeline of major events, and data problems found in the filings.

## Data handling
- Converted rupees, lakhs and crores to ₹ crore.
- Counted duplicate 2018–19 accounts filing once.
- Used revised 2021–22 accounts.
- Showed 2020–21 as missing, not zero.
- Flagged loan repaid date before loan registered date.
- Treated 2023–24 figures as crores because the labelled lakh scale was inconsistent with surrounding years, and marked this clearly.

## Run
Open `index.html` in a browser, or deploy the folder to GitHub Pages, Vercel or Netlify.

## Files
- `index.html` — complete page
- `filings.json` — provided fictional data
- `ai-chats/` — AI chat exports required by FileSure
