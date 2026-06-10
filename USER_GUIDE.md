# SplitLedger — User Guide

SplitLedger keeps track of shared expenses — a trip, a flat, a project — and tells everyone exactly who should pay whom, in as few transfers as possible.

## Getting started

1. **Sign up** with your name, email, and a password (8+ characters). You can add an avatar later from the profile.
2. **Create a group** from the dashboard: give it a name, an optional description, and pick the **base currency**. Every total and balance is shown in this currency, so choose the one you actually settle in. It can't be changed later (that keeps old conversions honest).
3. **Add members** in *Settings → Members*, either by their account email or by generating an **invite link** — anyone with the link can join within 7 days.

## Adding expenses

Open a group → *Expenses* → **+ Add expense**. Fill in the description, amount, date, who paid, and optionally a category and receipt photo/PDF.

Pick how to split it:

- **Equal** — tick who participated; the amount divides evenly (stray paise go to the first shares so the total always matches).
- **Percent** — assign percentages; they must total 100%.
- **Custom** — type exact amounts per person; they must add up to the expense.
- **Items** — list line items ("Biryani 450", "Juice 120") and tick who shared each item. The expense total is the sum of items.

**Foreign currency?** Pick the currency next to the amount. SplitLedger converts it to the group currency at the current rate and remembers that rate forever, so the books never shift retroactively.

**Templates**: if you keep using the same split (say 60/40 with a flatmate), name it and hit *Save template*. Apply it from the dropdown next time.

You can edit or delete any expense later — balances recalculate instantly, and everything is recorded in the *Activity* tab.

## Settling up

The *Balances* tab shows where everyone stands: green means they should receive money, red means they owe.

The **Settle up** panel lists the fewest transfers that clear all debts — e.g. instead of A→C and C→B, it may just say A→B. When someone actually pays (UPI, cash, whatever), hit **Record** next to the suggestion (or *Record a different payment* for partial/other amounts). Recorded payments appear in *Payment history* and the balances update.

## Recurring expenses

For rent, subscriptions, or the maid's salary: *Settings → Recurring → + New recurring*. Choose weekly or monthly and the first run date. SplitLedger creates the expense automatically on schedule (split equally among current members) and you can pause or delete the rule anytime.

## Analytics

The *Analytics* tab shows total spend, a category pie chart, a paid-vs-fair-share comparison per person, and a monthly timeline. Filter by preset ranges or custom dates.

## Exporting

*Settings → Export → Download CSV* gives you the full ledger — every expense, current balances, and the suggested settlements — ready for Excel or Google Sheets.

## Notifications & dark mode

The bell in the top bar shows new expenses and payments in your groups (refreshes every 30 seconds). The moon/sun toggle switches dark mode; your choice is remembered on this device.

## Forgot your password?

Use *Forgot password* on the login page. The administrator can find your reset link in the server logs (and in development, the page links you straight to the reset form).

## Tips

- A member with an outstanding balance can't be removed — settle first.
- Deleting an expense is reversible only by re-entering it; deleting a **group** removes everything for everyone, permanently.
- Receipts and notes are great for the "what was this 2,400 in March?" conversations.
