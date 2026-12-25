# SmartJobs KE — Vercel deployment

## What's included
- Responsive SmartJobs KE landing page
- KSh 50 weekly subscription price
- Specialization field (e.g. electrician, driver, plumber)
- M-Pesa Buy Goods payment instructions for Till 3524883
- WhatsApp follow-up link with the selected specialization

## Deploy on Vercel
1. Extract this ZIP on your phone or computer.
2. Create a new GitHub repository and upload the contents of this folder (the `app` folder and `package.json` must be at the repository root).
3. In Vercel, choose **Add New → Project**, import that GitHub repository, and click **Deploy**.
4. Vercel should detect Next.js automatically. Leave the build command and output settings at their defaults.

## Before publishing
Open `app/page.tsx` and check `WHATSAPP_NUMBER` near the top. It is currently set to `254796501646` (Kenya format without the leading 0). Change it if you want subscribers to contact a different WhatsApp number, then redeploy.

## Important
This version displays payment instructions and a Till number. It does **not** automatically verify M-Pesa payments or activate subscriptions. Verify each payment in your M-Pesa/Till records before sending access or job alerts.
