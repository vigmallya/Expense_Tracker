# TrackMyXpense

A personal expense tracker and group expense splitter (like Splitwise) that works in the browser and installs on your phone as an app (PWA).

**Live app:** https://trackmyxpense.vercel.app
**Demo login:** `tryme@trackmyxpense.com` / `Tryme100`

The app is invite-only. Use the demo login to look around.

## Features

**Personal tracking**
- Add, edit and delete expenses with category, note and receipt photo
- Dashboard with monthly totals, category breakdown and recent expenses
- Quick add button for fast entry
- Monthly budgets per category
- Fixed expenses (rent, subscriptions) with start and end dates, so price changes do not affect past months
- Income tracking, savings rate and 5-month history

**Groups**
- Create groups and add friends by email (invite-only sign-up)
- Split expenses equally or with custom amounts
- See who owes whom, with debts netted per person
- Settle up fully or partially, and undo a settlement
- Month-wise settlement history

**Under construction**
- AI receipt scanner: take a photo of a receipt and auto-fill amount, merchant and category (planned with Google Gemini Vision via a Supabase Edge Function)

**General**
- Multi-currency: EUR, INR, USD (amounts are never mixed)
- Installable on iOS and Android
- Mobile-first design

## Tech Stack

| Part | Tool |
|------|------|
| Frontend | React + Vite |
| Routing | react-router-dom |
| PWA | vite-plugin-pwa |
| Backend and database | Supabase (PostgreSQL, Auth, Storage) |
| Hosting | Vercel (auto-deploys from GitHub) |

## How It Works

- The React app talks directly to Supabase using the public anon key.
- Security is handled in the database with Row Level Security (RLS), so users only see their own data and their groups' data.
- Some actions run as database functions (`create_group`, `add_group_member`, `handle_new_user`) because RLS blocks them from the client.
- **Balances:** expense splits are permanent records. Settlements are separate payment rows. Outstanding amount = splits minus settlements.

## Project Structure

```
src/
  components/   Modals and shared UI (AddExpenseModal, SettleModal, BottomNav, ...)
  context/      AuthContext (login state)
  lib/          supabase.js (Supabase client)
  pages/        Login, Dashboard, Expenses, Groups, GroupDetail, Budget, Income, Profile
  utils/        splitCalculator.js (split and balance logic)
vite.config.js  PWA setup
vercel.json     Routing for SPA and PWA files
```

## Database Tables

`profiles`, `groups`, `group_members`, `expenses`, `expense_splits`, `settlements`, `budgets`, `fixed_expenses`, `invitations`, `income`

Receipts are stored in a public Supabase Storage bucket named `receipts`.

## Run Locally

**Requirements:** Node.js 18+, a Supabase project.

1. Clone and install:
   ```bash
   git clone <your-repo-url>
   cd expense-app
   npm install
   ```

2. Create a `.env` file in the project root:
   ```
   VITE_SUPABASE_URL=https://your-project-id.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```
   Use the base URL only. Do not add `/rest/v1` at the end.

3. In the Supabase SQL editor, create the tables, RLS policies, functions and the `on_auth_user_created` trigger. Create a public storage bucket called `receipts`.

4. Start the app:
   ```bash
   npm run dev
   ```
   Open http://localhost:5173.

## Deploy

1. Push the code to GitHub.
2. Import the repo in Vercel.
3. Add the two environment variables (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`).
4. Deploy. Every push to `main` redeploys automatically.

## Invite-Only Setup

In Supabase, turn off public sign-ups (Authentication settings). Add users from the group's Invite option. If someone is invited before they have an account, they are added to the group automatically when they sign up.

## Demo Account

The demo user can use the app normally, but sending group invites is blocked inside the `add_group_member` function. The password change option is hidden for this user.

## Install on Phone

- **iPhone:** open the link in Safari, tap Share, then Add to Home Screen.
- **Android:** open in Chrome, tap the menu, then Install app.
