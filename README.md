Company Q&A: ask anything about a company, get answers only from its data.

Enter a company domain (for example, retool.com). The app pulls the company's profile from the Crustdata Company Enrich API and shows a summary card. Ask questions in the chat and each answer lists the field it came from ("Based on"). If the data doesn't contain the answer, the app says so instead of guessing.

Example questions that work:
- What does the company do?
- When was it founded?
- How many employees does it have?
- Is it public or private?
- What is the website?

## Problem statement

**C1: The $15-an-hour expert.** Researching a company normally needs an analyst who digs through many sources. This app answers common company questions in plain language, using one trusted data source, and shows which field each answer came from. Anyone can check the answer, so it works as a first step before a specialist is needed.

**What it doesn't do:** It does not replace an analyst. It answers only from Crustdata's data, so questions outside that data (such as the CEO or revenue) get an honest "not in the data" reply.

Limitation: leadership details such as the CEO are not in the Crustdata data, so the app says it doesn't have that information.

Built with: Next.js, Tailwind CSS (UI from v0), TypeScript, Crustdata API.

Repo: https://github.com/AndyChaudhary/company-qa
Demo video: https://drive.google.com/file/d/1U2KEsgKx60uuO1kZtj-PiD73DGDkaUSh/view?usp=drivesdk

Setup: clone the repo, run pnpm install, add CRUSTDATA_API_KEY to a local .env file, then run pnpm dev.

Andy Chaudhary, solo entry, Homingo Hack Days x Crustdata.
