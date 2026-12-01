# VECTRA — JEE Physics CBT Portal (2-File Turso Cloud Edition)

Upload only these **2 files** to the root folder of your GitHub repository and deploy on Vercel (no `vercel.json`, no `config.json`, no Vercel Environment Variables):
- `index.html` — Complete VECTRA portal with your Turso libSQL URL & JWT token built in
- `README.md` — Deployment & usage guide

## Zero Manual SQL Needed
On first open, `index.html` automatically creates `vectra_students`, `vectra_exams`, `vectra_attempts`, and `vectra_settings` in your Turso database (`bharath-reddypj4-sys.aws-ap-south-1.turso.io`).

## Features
- **White & Blue Interface** with 20 Mock Tests, 130+ Formulas, 73 Verified PYQs, and 12+ White-Paper Diagrams.
- **Strict CBT Exam Mode**: Gemini AI disabled during exams, copy/right-click blocked, 3 tab-switch warnings auto-submit.
- **Student Passwords**: Enabled by default; Teacher can toggle ON/OFF or add/edit/remove any student's password.
- **Teacher Corner** (`teacher123`): Multi-device live sync across all exams, Top/Least/Average marks, `View result ›`, Inspect, Reset, Export CSV, and **Test Server Connection**.
