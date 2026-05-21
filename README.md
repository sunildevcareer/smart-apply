# Smart Apply
<!-- run commend -->
<!-- taskkill /f /im node.exe 2>nul & timeout /t 1 /nobreak >nul & start "Smart Apply" cmd /k "node server.js" -->

AI-powered job application automation using Ollama (local LLM), Playwright, LinkedIn Easy Apply, and Naukri Quick Apply.

## Prerequisites

- Node.js 18+
- [Ollama](https://ollama.ai) running locally with `llama3` pulled:
  ```bash
  ollama pull llama3
  ollama serve
  ```

## Setup

```bash
cd backend
npm install
npx playwright install chromium
```

Edit `.env` with your credentials:
```
LINKEDIN_EMAIL=your@email.com
LINKEDIN_PASSWORD=yourpassword
NAUKRI_EMAIL=your@email.com
NAUKRI_PASSWORD=yourpassword
```

## Run

```bash
cd backend
npm start
```

Open `http://localhost:3000` in your browser.

## How It Works

1. **Upload Resume** — Upload a PDF or DOCX. Ollama (llama3) extracts your skills, experience, and preferences.
2. **Search Jobs** — Playwright logs into LinkedIn and Naukri, searches for jobs matching your profile.
3. **Match Scoring** — Each job is scored 0–100 by Ollama based on how well it matches your resume.
4. **One-Click Apply** — Click Apply to have Playwright automatically complete LinkedIn Easy Apply or Naukri Quick Apply.

## Notes

- The browser window opens visibly (`headless: false`) so you can handle CAPTCHAs or 2FA manually if prompted.
- LinkedIn/Naukri may require OTP verification on first login — complete it in the browser window.
- Job selectors may need updates if LinkedIn/Naukri change their UI.
