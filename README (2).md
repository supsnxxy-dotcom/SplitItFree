# Split It Fairly

Expense splitting for shared flats, hostels and group trips, built for people who don't split everything equally.

**Live app:** https://claude.ai/artifact/W6p9sJ2uGhkwUJHkLUoMBZ

## Features
- **My groups**: every flat, hostel room and trip saved in one place, each card showing people, total spent and what you owe or get back.
- **Shared groups with live sync**: every group has its own link and code. Share it on WhatsApp; everyone sees the same balances and updates appear instantly.
- **Custom and partial splits**: equal (any subset of people), exact amounts, percentages, shares (e.g. 2:1:2:1) or item by item.
- **Receipt scanning**: snap a bill, AI reads the items, total and category; tap who had what. Tax and service are shared in proportion.
- **Settle-up engine**: calculates the fewest payments needed to clear every debt.
- **Friendly reminders**: one tap opens WhatsApp with a polite, pre-filled message and the exact amount.
- **"I'm…" view**: pick yourself to see what you owe or get back, with your payments highlighted.
- **Edit expenses, categories and spending breakdown**: tap any expense to fix it; see where the money went by category and your share.
- **Activity feed**: who added or edited what, and when.
- Mark as paid with undo, multi-currency (AED, INR, USD, EUR, GBP, SAR).

## The settle-up algorithm
1. Net every person's balance (what they paid minus what they owe), in integer cents so nothing gets lost to rounding.
2. Find the largest number of sub-groups whose balances cancel out to zero on their own (bitmask dynamic programming).
3. A group of k people always needs k-1 payments, so **minimum payments = people with a balance - number of zero-sum groups**. This is the provably optimal answer, not a greedy guess.
4. Inside each group, match the biggest debtor with the biggest creditor.

Example: balances `+5, -5, +3, -3, +10, -4, -6` → 4 payments (a simple greedy approach can take 5).
Exact for up to 12 people with a balance; falls back to greedy above that.

## Saving
- Opened through the live link while signed in to Claude, groups are saved online and synced live between everyone in the group.
- Opened as a plain file (e.g. from this repo), groups are saved in that browser only.

## Run it
It's a single `index.html` with no build step. Open it in any browser.

## Next
Recurring bills (rent, wifi), bank and UPI pay links, monthly flat reports.
