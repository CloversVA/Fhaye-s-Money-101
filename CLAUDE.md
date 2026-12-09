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
  - Shared-loan groups come first, then other send-to groups, then "<other> owes you".
  - The tick box is on the group card (ticks every item in it), not on items inside.
  - Show what the other person will pay you next ("coming up"), and count later
    months when the user views them.
- Paid things are obvious at a glance: green tint, green left edge, "✓ Paid" pill
  ("✓ All paid" on groups), in every theme. When a group is all paid, only the
  smaller inner cards in its dropdown are full green; the outer card stays plain.
- Ticks must change the numbers: "Still to pay" counts card bills (Shopee PayLater,
  Maya, subscriptions) and Borrowed paybacks, and ticking them lowers it. Borrowed
  rows are tickable (paid from the goal). Cash/debit spends are "Paid when bought"
  (no tick). Unticking restores everything.
- Installments: Edit and Delete only on the plan (main transaction). Monthly rows
  only get Open (in Transactions: "View plan").
- Shared savings never create a payment or anything owed (including starting
  balances). A deposit counts as whoever added it; "both" = each person's amount.
- If you have no share in a shared item, show it as "<other> pays you", never as
  a ₱0 expense of yours.
- Borrowed: offer "Borrow the full amount from" another goal only when the chosen
  goal's balance can't cover the amount.
- Open buttons (own profile): Dashboard → Transactions (right tab); section
  Overview → its tab → back to Transactions. Shared: Dashboard → section
  overview → its tab → your own profile. Category/account Opens keep their filter.

## Checking changes
Load the page headless (Playwright, Firebase blocked) and click through every tab
in all three profiles; there must be no console errors.
