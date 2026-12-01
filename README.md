# BL_Policy_Analyzer – Loan Management System (React prototype)

A clickable prototype of the Ops & Admin web app, built as one React app:
sign-in and registration by role, a role-based sidebar, and seven screens
(Dashboard, Add customer, Applications, Application detail, Bank partners,
Policy rules, Commissions). All data is sample data kept in memory, so a page
refresh resets everything.

## Roles at sign-in
| Role            | Lands on      | Sidebar shows                                        |
|-----------------|---------------|------------------------------------------------------|
| Ops executive   | Applications  | Dashboard, Add customer, Applications                |
| Ops manager     | Dashboard     | Dashboard, Applications, Bank partners, Commissions  |
| Admin           | Bank partners | Everything                                           |
| Bank partner RM | Assigned files| Applications (only files with the bank or sanctioned)|

Any email, any password and any 6-digit code work in the demo.

## Run it on your computer
1. Install Node.js 18 or newer from nodejs.org.
2. In this folder run:
   npm install
   npm run dev
3. Open the link it prints (usually http://localhost:5173).

## Put it online for free
The `dist` folder is a ready-built copy of the site.

**Netlify Drop (easiest):** go to app.netlify.com/drop and drag the `dist`
folder onto the page. You get a live link straight away.

**Vercel / Cloudflare Pages / Netlify with Git:** push this whole folder to a
GitHub repository, import it, and use build command `npm run build` with
output folder `dist`.

**GitHub Pages:** run `npm run build`, then upload the contents of `dist`
to a repository and turn on Settings → Pages.

After any code change, run `npm run build` again and re-upload `dist`.

## Where things are
- `src/App.jsx` – the whole app: styles, sample data, and each screen as its
  own component (Auth, Dashboard, Applications, ApplicationDetail,
  NewCustomer, BankPartners, BankPolicy, Commissions).
- Sample data lives near the top of `App.jsx` (`INITIAL_APPS`, `BANKS`,
  `INITIAL_COMMISSIONS`). Bank rules in `BANKS` drive the eligibility check.
