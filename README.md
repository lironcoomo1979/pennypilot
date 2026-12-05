<p align="center">
  <img src="docs/banner.png" alt="Penny Pilot: budget, track and plan your money" width="100%">
</p>

<h1 align="center">Penny Pilot</h1>

<p align="center">
  <b>A calm, private budgeting app for your everyday money</b><br>
  Give every dollar a job, import your bank statements, watch your net worth grow and save for the things you care about. Your numbers stay on your own computer.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/nodejs.svg" alt="Node.js 20+"></a>
  <a href="LICENSE"><img src="docs/badges/license.svg" alt="License"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Harbor Studio">
  <a href="#why-you-need-it"><img src="docs/badges/local-first.svg" alt="Local-first data"></a>
  <img src="docs/badges/windows.svg" alt="Platform: Windows">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#budgeting">Budgeting</a> ·
  <a href="#reports">Reports</a> ·
  <a href="#goals">Goals</a> ·
  <a href="#faq">FAQ</a>
</p>

## Installation

You need Windows 10 or 11 and an internet connection. It takes one command; here it is step by step.

**Step 1. Open PowerShell.**
The quickest way: press **Win + R** on your keyboard, type `powershell` in the small window that appears and press **Enter**.
Another way: press **Win + X** and choose **Terminal** from the menu.

**Step 2. Paste the command.**
Copy the line below, then right-click inside the PowerShell window or press **Ctrl + V**:

```powershell
irm https://YOUR-SITE/pennypilot/install.ps1 | iex
```

**Step 3. Press Enter.**
Wait a little: Penny Pilot downloads, installs and opens on its own in your browser at `http://localhost:5006`.

From then on, you can launch it from the Start menu, where a **Penny Pilot** shortcut will appear.

## Why you need it

Most people know roughly what they earn and have no idea where it goes. A month ends, the account is lower than expected, and nobody can say why. Spreadsheets help for a week and then become a chore. Apps that read your bank login send a copy of your whole financial life to someone else's server.

**Penny Pilot** takes a different route. Every month you decide, in advance, what each dollar is for: rent, groceries, a trip, a rainy-day fund. When you spend, the money comes out of that category, so you always see what is actually left, not just what the bank balance says. If you overspend in one place, you move money from another and carry on. No guilt, no lectures, just clarity.

Your data lives in a file on your own computer. You can add sync between your devices if you want it, and your numbers are never used for ads or sold to anyone.

## Who it is for

- **Households** who want one shared picture of bills, groceries and savings.
- **Freelancers and small-business owners** who mix irregular income with fixed costs and need to know what is safe to spend.
- **Students and first-time earners** learning to budget without a complicated tool.
- **Couples and families** planning a trip, a move or a big purchase together.
- **Privacy-minded people** who prefer their financial history on their own disk.

## Features

<a id="budgeting"></a>

### Envelope budgeting that makes sense
Money you have is split into categories such as Bills, Everyday, Fun and Savings. Each category shows what you budgeted, what you spent and what is left. A single banner tells you how much is still unassigned, and a gentle prompt suggests moving money when a category runs over.

### Every account in one place
Checking, savings, cash, investments and credit cards sit side by side. See assets, debts and your net worth at a glance, and follow a twelve-month chart that shows whether you are getting ahead.

### A fast, searchable ledger
Add a transaction in seconds, search by payee, note or category, mark items as cleared when they show up at the bank and keep a running balance for each account. Splits, transfers between accounts and notes are all built in.

### Import from your bank
Drop in a statement file and Penny Pilot reads the dates, descriptions and amounts, skips duplicates it has already seen and shows a preview before anything is saved. No bank passwords are ever requested.

### Rules that categorise for you
Teach it once that anything from your supermarket is Groceries and every future import follows the rule. Suggestions appear for payees it has not met yet.

<a id="reports"></a>

### Clear reports
See where your money went by category, compare income with spending month by month, review your biggest payees and track how much you saved this year. Pick any date range and the charts follow.

### Scheduled bills and income
Rent, phone, insurance, subscriptions and paychecks can repeat on their own. A calendar shows what is due this month, and a reminder tells you when a bill is about to post.

<a id="goals"></a>

### Savings goals
Name a goal, set an amount and a date, and Penny Pilot shows your progress and whether you are on track. Emergency fund, holiday, a new laptop or a roof repair: each goal has its own ring and its own budget line.

### Works offline, syncs when you choose
The app works fully without a connection. If you use more than one device, turn on sync and your changes follow you, protected with a password that only you know.

## Screenshots

**Budget**: a month strip on top, every category with its own progress bar, and a side panel with history and a nudge about dining out:

![Budget](docs/01-budget.png)

**Accounts**: a card for each account with a trend line, a twelve-month net worth chart and the split of your assets:

![Accounts](docs/02-accounts.png)

**Transactions**: a ledger grouped by week with pending marks, categories and a running balance:

![Transactions](docs/03-transactions.png)

**Reports**: a treemap of where the month's money went, income against spending and the biggest changes:

![Reports](docs/04-reports.png)

**Schedules**: a 30-day timeline of bills and transfers, with the cash needed week by week:

![Schedules](docs/05-schedules.png)

**Goals**: a featured goal with a projection, progress bars for the rest and this month's contributions:

![Goals](docs/06-goals.png)

**Import and rules**: a three-step import with column mapping, suggested categories and skipped duplicates:

![Import](docs/07-import.png)

## Getting started

1. Open **Accounts** and add your checking account with today's balance. Add savings, cash and cards the same way.
2. Open **Budget** and split the money you have across categories until the "to budget" banner reads zero.
3. Add your first transactions, or open **Import and rules** and drop in a statement file from your bank.
4. Create a couple of **rules** for the places you shop most, so imports sort themselves.
5. Add recurring bills in **Schedules**, then set a savings **goal** and give it a monthly amount.
6. Check **Reports** at the end of the month and adjust next month's plan.

## FAQ

**Does it connect to my bank?**
No. You bring statements in as files, so no bank credentials are stored anywhere. It is a few clicks a week or month and keeps you in control.

**Where is my data stored?**
In a file on your computer. Copy that file to move to another machine or keep a backup.

**What happens if I overspend a category?**
It turns red and offers to cover the gap from a category with spare money. Nothing is blocked; the app simply shows the truth.

**Can two people use it?**
Yes. Turn on sync, share the password with your partner and both of you see the same budget on your own devices.

**Can I use another currency?**
Yes. Amounts and formats follow your regional settings, and you can set the currency symbol per file.

**Is my data used for anything else?**
No. There are no ads, no trackers and no accounts to create.

## Technical details

| | |
|---|---|
| Interface | local web application at `http://localhost:5006` |
| Storage | single local database file per budget |
| Budget model | envelope (zero-based) budgeting with category carry-over |
| Sync | optional, end-to-end encrypted between your devices |
| Import | statement files with column detection and duplicate skipping |
| Rules | payee-based matching applied on import and on new entries |
| Reports | spending by category, cash flow, net worth, custom date ranges |
| Platform | Windows 10/11 x64 |

**How the budget works.** Income lands in an unassigned pool. You assign it to categories, and every expense reduces the category it belongs to. Leftovers can roll over to the next month, and overspending is covered by moving money from another category.

**How import works.** The file is parsed locally, each row is compared with what you already have, and new rows are matched against your rules. You review the preview and confirm; nothing is saved before that.

## Limitations

- There is no automatic bank connection; statements are imported as files.
- Penny Pilot plans and tracks money, it does not move it or pay bills for you.
- Investment accounts show balances you enter, not live market prices.
- Sync needs an internet connection and your devices must be unlocked with the same password.
- It is a personal finance tool, not a replacement for professional accounting or tax software.
