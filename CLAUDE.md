# Fhaye's Money: working rules

The whole app is `index.html` (three profiles: Fhaye, Mae, Shared).

## Apply every instruction everywhere it fits
When the owner asks for a change in one place, apply it to every related place
in all three profiles (Fhaye, Mae, Shared): dashboards, Transactions, Expenses tabs,
Accounts, Who owes who, pending lists. Don't wait to be asked twice.

## Standing UI rules
- Dropdowns are labelled "Items" (or what they hold), never "3 items".
- Payments / who owes who / pending lists:
  - Always group by the account the money is sent to, with an **Items** dropdown,
    even when there is only one item.
  - Order (owner's sequence): solo expenses → solo loans → shared expenses →
    shared loans → what you receive from the other person.
  - The tick box is on the group card (ticks every item in it). Every item also
    gets its own mini tick, even when it is the only one (shared, Borrowed, loans).
    Proof ("📎 Add proof" / "📎 Mae’s proof") is ALWAYS on the individual items,
    never on the group card, even for a single item, in every list (solo, pays you,
    Shared Who owes who). Card bills (Maya, Shopee PayLater) are paid as one bill:
    group tick only.
  - Count later months when the user views them. Every list ("<other> pays you",
    Shared "Fhaye → Mae" / "Mae → Fhaye") shows only items dated in the viewed
    period; never carry earlier unpaid months into a later month's list (that
    made monthly subscriptions look doubled). Totals like "owes you" stay running.
    Never add a "<other> will pay you · coming up" card (the owner rejected it).
  - Show the "📷 QR" button on every send-to group whose account has a saved QR
    (match names loosely: apostrophes, spaces, case).
- Nothing comes out of an account or goal until it is ticked paid (shared shares,
  gifts "from Gift savings", loans, card bills, Borrowed paybacks). Only "Paid when
  bought" cash/debit spends and Borrowed's initial withdrawal leave right away (the
  owner confirmed both exceptions).
- Paid things are obvious at a glance: green tint, green left edge, "✓ Paid" pill
  ("✓ All paid" on groups), in every theme. When a group or account row is all
  paid (including "Paid when bought" cash/debit rows), the OUTER card is green
  (tint + green left edge + pill) and the inner cards stay white with a "✓ Paid"
  pill and struck-through name (owner's GCash screenshot). Never strike through
  the main card's name; only inner items are struck.
- Ticks must change the numbers: "Still to pay" counts card bills (Shopee PayLater,
  Maya, subscriptions) and Borrowed paybacks, and ticking them lowers it. Borrowed
  rows are tickable (paid back from expenses). Cash/debit spends are "Paid when bought"
  (no tick). Unticking restores everything.
- Installments: Edit and Delete only on the plan (main transaction). Monthly rows
  only get Open (in Transactions: "View plan").
- Shared savings never create a payment or anything owed (including starting
  balances). A deposit counts as whoever added it; "both" = each person's amount.
- If you have no share in a shared item, show it as "<other> pays you", never as
  a ₱0 expense of yours.
- Borrowed vs Loan (the owner's definition):
  - Borrowed = paid back from EXPENSES. The full amount leaves the chosen goal now;
    monthly paybacks count in the budget and Still to pay; each tick puts the money
    back into the goal. The Borrowed form has no "pay back from savings" option.
    "Borrow from savings" when an expense account is short also asks how many
    months to pay it back from expenses (not counted in the budget a second time).
  - Loan = paid from SAVINGS. The Loan form's "Where the money comes from" can be a
    lender/store or "🐷 Take the full amount from" another goal (lg = lender goal).
    Loans never touch the expenses budget.
  - Loan from a lender or store: also pick "Send payments to" (l.to). Options are
    the lenders already used (shared + solo loans, e.g. Tito’s Maribank) plus
    "✏️ Somewhere else…", which adds a new one. Payments group by that send-to
    account with the 📷 QR button.
- QR codes for accounts that are neither Fhaye’s nor Mae’s (lenders) are uploaded
  in Shared → Loans ("📷 QR codes for other accounts") and stored in the shared doc.
- "Already paid until <month>" / "already paid my share in full" (shared loans: your
  settings S.shPu/S.shPuK; solo loans: l.pu) marks those months paid but NOTHING comes
  out of any account or goal for them, and the other person doesn't receive or get
  alerted for them. Only ticks after that range move money.
- Warn before anything would make a goal negative (adds and edits of Borrowed,
  savings withdrawals, loans paid from a goal) and let the user choose to go ahead.
  Judge it day by day (negPath): on the purchase date count only allocations
  planned on or before that day, then follow every later allocation, scheduled
  saving, payback, loan payment and later-dated borrow on its own date. Warn
  only if the balance dips below zero; say on which date and when the next
  planned allocation comes.
- Open buttons (own profile): Dashboard → Transactions (right tab); section
  Overview → its tab → back to Transactions. Shared: Dashboard → section
  overview → its tab → your own profile. Category/account Opens keep their filter.

- One card format everywhere (dashboard Payments, Transactions "Payments by account",
  Expenses tab "By account", Shared Who owes who): the card TITLE is the account
  (💳 Maya Black, 🛍️ Cash, 🐷 goal, ➡️ Tito’s Maribank, 💞 Mae’s GoTyme), the
  SUBTITLE is type · due date · status ("Due Dec 15 · Pending" / "✓ Paid"). Inside
  the Items dropdown the item title is what it's for, the subtitle is date · kind.
  Never "1 item" / "3 items" in subtitles. Dashboard and Transactions use the same
  builder (payCards), so they always match; Shared uses the same groups (owList).
- Order of payment cards: solo expenses (cash/debit, cards, Borrowed paybacks) →
  solo loans → shared expenses (your own share, then send to the other person's
  accounts) → shared loans → "<other> pays you". Same in
  the Shared profile's Who owes who (shared loans after expenses). A solo loan is
  in a dropdown even when alone.
- Transactions: completed expenses stay in place (no "Completed" section). Income:
  upcoming on top, received at the bottom of the section, green like paid items.
- Accounts → "✏️ Manage accounts" starts with "Income, Expenses and Savings" (Edit:
  Income/Savings names, which accounts hold expenses money), then "Your accounts".
  The Accounts list above it only shows them.
- Starting balances (Accounts, Expenses tab): "＋ Add an account" adds a new expenses
  account with its starting balance (also adds it to Expenses); ✕ removes one from
  Expenses (balance kept). Typed numbers are kept when adding/removing.
- What if (Expenses → What if, Savings → What if, Future → What if, and Shared's):
  the purchase list is saved in the doc (S.simL / S.swl / S.fwl) and stays after a
  refresh until removed; every item has Edit and ✕. Money left (allLeft) counts
  everything: starting balances (+ corrections), all income, expenses (shared,
  subscriptions, installments, Borrowed), savings allocations and family, carried
  month to month. Savings What if follows every planned goal change (fwDelta).
- Future Accumulations → Overview counts everything like Transactions → All:
  income, expenses, saved, family, plus loan payments (shown, not taken from left over).
- Future Accumulations lists every transaction too (futTx, from ledger like
  Transactions → All): one card per month ("In +₱X · Out −₱Y"), Items dropdown with
  each transaction. Overview = everything; Income/Expenses/Savings tabs = their kind.
  "Next 12 months" = from today on ("coming up"); "Year to date" = this year.
- Shared loans you pay from a goal (your settings "🐷 I pay this from savings"):
  every unpaid upcoming payment (your share) lowers that goal in Future
  Accumulations, Savings What if and negative-goal checks (fwShL in fwDelta), and
  shows in the Future lists as "Shared loan · your share · from 🐷 <goal>".
- Shared loans you pay from an expenses account (Cash etc.): your share of every
  payment in the month comes off "left over" (st().lc, shLCash) on the dashboard,
  Future Accumulations and What if (not the expenses budget). Gifts "from Gift
  savings" still to come lower the Gift goal in projections (fwDelta).
- Shared profile, share per person everywhere: a "Fhaye’s share · Mae’s share" strip
  under the month picker on every tab (headBar: Expenses, Bills, Transactions,
  Savings, Loan incl. "still to pay", Future); goal rows, "Where it went" and
  "By type" rows show "Fhaye ₱X · Mae ₱Y"; item ticks read "⏳ Fhaye ₱X".
- Shared Dashboard → Expenses rows and Shared Expenses → "By type" rows have an Items
  dropdown (shWrap, each item with date and "⏳ Fhaye ₱X") like solo's
  "By account".
- Shared goals: starting balance per person (Add goal and Edit goal: Fhaye’s /
  Mae’s), saved as one o:1 entry by "each" with sp [F,M] (setStartSh). Old ones
  without an owner count half each.
- Solo Savings "In savings" tile subtitle: "In savings · ₱X incl. shared" (own savings +
  your part of shared goals, shGoals().mine). Accounts → Savings row: "GoTyme · ₱X with
  your shared part (₱Y)". Only when there are shared goals.
- Solo Savings → Overview "💞 Shared savings" rows: "You +₱X · Shared +₱Y this month"
  (your own deposits this month, no starting balances · the goal's change this month).
  Never the all-time "Your part".
- Shared profile goal rows (Savings → Overview and Dashboard → Savings): "Fhaye +₱X ·
  Mae +₱Y this month/this period" (each person's deposits in the period, no starting
  balances), never all-time parts. Shared Dashboard → Expenses rows: subtitle is only
  "Fhaye ₱X · Mae ₱Y" (item names live in the Items dropdown).
- No "Send payments to… (not set)" option. Accounts have no "built-in" tag.
- A credit card marked "subscriptions" (Maya Black) is charged in the month of the
  subscription (no statement shift), so it shows in that month everywhere.
- Ticked card bills and Borrowed paybacks come out of the expenses account (shAcc)
  in Accounts, so Accounts balances follow the Expenses tab.
- Zero-share shared items never count as pending items of yours.
- Installment plan cards (Expenses → Bills) use the same format: plan name, then
  "💳 Shopee PayLater · Dec 2026 – Feb 2027 · Next due Dec 15 · Pending". No counts.
- Credit card bought in full, paid from savings (e.g. future BPI CC): record it as a
  Loan with "Pay in full (one payment)" (or installments), paid from a goal, and
  "Send payments to" = the card ("💳 BPI CC (your card)" lists the user's own
  credit cards except Shopee PayLater and the subscription card). Payments then
  fall on that card's due date after its billing day, and the card shows as
  "💳 BPI CC · Loan · card bill paid from savings". Never in the expenses budget.
- Completed loans (every payment ticked; in Shared, both people's ticks) leave the
  active lists and counts and move to Loan → "✅ Completed" (tab shown only when
  there is one), like Savings → Completed goals: green all-paid card, "Completed
  <date> · ➡️ send-to · Monthly Jun – Nov 2026", Items with each payment. The Shared
  dashboard Loans list adds a "✅ Completed loans" row. Unticking moves it back.
  Loan rows say "Paid in full" / "Monthly <first> – <last>", never "6 installments".
- Completed Borrowed (every payback ticked) also goes to Loan → "✅ Completed"
  (own "🐷 Borrowed" heading when loans are there too) and leaves Expenses → Bills,
  which gets a "✅ Completed borrowed" row instead. Borrowed cards read
  "Borrowed · Dec 2026 – Nov 2027 · Next due Dec 15 · Pending", dropdown "Items".
- A shared purchase you paid for both with cash/debit: your share shows inside the
  "🛍️ <account> · Paid when bought" card of the account the money left (the one
  Accounts deducts it from, shAcc), as "Shared · you paid for both · your share ·
  💞 <other> pays you ₱X". The other person's share stays in "<other> pays you".
  There is no "You paid (shared)" group. Display only: balances are unchanged.
- Payment alerts when one of you pays the other (ticks a share owed to the other):
  - In-app: "🔔 New: <other> paid you ₱X" box at the top of the payer's partner's
    dashboard, from the other's ticks (seen keys in S.seenP; "✓ Got it" clears).
  - Phone: ntfy.sh. Settings in Shared → Dashboard "🔔 Phone notifications"
    (S.ntfy = {t: secret channel, h: hide names/amounts}, in the shared doc).
    Ticking sends to "<t>-fhaye" / "<t>-mae" (the receiver's); settle up too.
- Nudges: each "<other> pays you" card with something unpaid has "🔔 Nudge" (shows
  "Nudged · again" once used today). It saves {to, dest, keys} in the sender's
  S.nudges and buzzes the other's ntfy channel. The other sees "🔔 Reminders" at
  the top of their dashboard until they tap OK or tick those items.
- New shared items: adding a shared expense, subscription, installment or loan in
  Shared logs it in the shared doc (S.addLog, adder = money-who) and buzzes the
  other's ntfy channel. The other sees "🔔 New shared from <adder>" on their
  dashboard ("your share ₱X", or "you paid · <adder> owes you ₱X") until "✓ Got it".

## Checking changes
Load the page headless (Playwright, Firebase blocked) and click through every tab
in all three profiles; there must be no console errors.
- Logo: the browser tab icon (favicon) is the original R logo, made bolder. The pink
  rounded-tile R is ONLY the phone home-screen icon (apple-touch-icon). The faded
  watermark in the middle of the background and the password screen use the original R. No logo in the header.
