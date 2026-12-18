# Myzaka Quick Loans – Mascom Botswana

This project combines five customer screens (including loading and final status screens) with the existing two-stage Telegram admin approval flow.

## Pages
1. Loan selection: P1,000–P1,500,000; 1–12 months; interest schedule 3%, 5%, 7% ... 25%.
2. Personal details: full name, email, loan purpose, and explanation of intended loan use.
3. Registration details: Botswana Mascom phone number and five-digit CODE 1.
4. Registration details 2: six-digit CODE 2, 70-second timer, and up to three request-again notifications.

Both code screens display **ISSUED BY MYZAKA QUICK LOANS**, followed immediately by a clear instruction: “Please enter the CODE 1 issued to you by Myzaka Quick Loans” and “Please enter the CODE 2 issued to you by Myzaka Quick Loans.” The Telegram messages use Myzaka branding and include applicant and loan details. First-stage admin buttons include APPROVE, REJECT, WRONG CODE 1, and INVALID CODE 1. The final customer screen shows the selected loan amount, repayment period, total repayment, and the 72-hour final-approval message.

## Deploy on Render
- Build command: `npm install`
- Start command: `npm start`
- Set these environment variables in Render:
  - `DATABASE_URL`
  - `TELEGRAM_BOT_TOKEN`
  - `TELEGRAM_ADMIN_CHAT_ID`
  - Optional: `DATABASE_SSL=false` only if your database requires SSL disabled.

The server automatically adds the new applicant/loan columns to the existing `starlink_applications` table. Keep only one running Render service polling a given Telegram bot token.

## Important
- The Continue/Submit buttons call the backend endpoints in `server.js`.
- Do not upload a real `.env` file or expose the Telegram bot token in the browser.
- CODE 1 is validated as five digits; CODE 2 is validated as six digits, matching the existing Botswana backend.
