# Architecture

## Overview

```
Browser (static/app.js)  ──HTTP JSON──▶  app.py (http.server, 127.0.0.1:8765)  ──▶  data/books.db (SQLite)
                                                                         └──▶  data/backups/*.db
```

A single Python process serves the static frontend and a JSON API. All state is in one SQLite file. There's no other storage, no network access and no external services.

## Data model

| Table | Purpose |
|---|---|
| `settings` | Key/value: `business_name`, `conversion_date` (start date), `fy_start_month`, `lock_date`, `next_invoice_number`, `setup_done`, `last_recurring_run` |
| `accounts` | Chart of accounts. `name` is what users see and pick by, so it's unique ignoring case and extra spaces (checked in `account_payload()`, not a DB index, so older books with duplicates still open). `code` is backend-only: the server picks the next free `<type digit>-NNNN` when none is sent, and the UI never shows it. `type` ∈ asset, liability, equity, income, cos, expense. `subtype` ∈ bank, ar, ap, re, hist, partner, other. `share_bp` = user's share of a shared bank account in basis points (10000 = 100%). `csv_map` = JSON column choices from the last statement CSV import into a bank account (each column by position and header name). `group_id` = optional account group |
| `projects` | Named sets of accounts to report on together (e.g. an investment property): `name` (unique ignoring case and spacing). Presentation only |
| `project_accounts` | Which accounts are in which project (`project_id`, `account_id`); many-to-many, so an account can be in several projects |
| `account_groups` | Headings with subtotals for the chart of accounts and reports: `name`, `type` (same values as accounts; a group only holds accounts of its type), `parent_id` (optional group of the same type; at most 4 levels). Presentation only |
| `contacts` | Customers/suppliers, default account |
| `journals` | One row per financial event: date, memo, reference, `source` (opening, sale, bill, receipt, payment, spend, receive, transfer, journal), `source_id`, `contact_id`, `recurring_id`; `rule_id`/`rule_mode` (auto, recommend) when a bank rule created it, `reviewed`=1 once a recommended one is edited or reconciled |
| `journal_lines` | Debit/credit lines. `amount` in cents (+debit/−credit), `role` (bank/control), `recon_id`, `bank_text` (the statement description an imported/matched bank line came from) and `bank_date` (that statement line's date, which can differ from the transaction date); together with the amount, the duplicate-check key |
| `bank_rules` | Rules applied to imported statement lines: `priority` (first match wins), `mode` (auto, recommend), text condition (`text_op` contains/equals + `text_tokens` JSON), `direction`, amount condition (`amount_op` eq/lt/gt on the size of the amount), `account_ids` JSON (NULL = all bank accounts), `target_account_id` (a category, or another bank account for a transfer rule), optional `contact_id`/`memo`, `active`, `archived` |
| `invoices` / `invoice_lines` | Sales invoices (`kind='sale'`) and supplier bills (`kind='bill'`). `status` open/void, `historical` flag, `journal_id`, `share_bp` = user's share of a shared invoice/bill (10000 = 100%), `partner` = 1 for a partner contribution |
| `payments` / `allocations` | Customer receipts and supplier payments, and how each is split across invoices |
| `reconciliations` | Statement date and closing balance per bank account. `note='opening'` for the opening-balance pseudo-reconciliation |
| `recurring` | Templates: kind (sale, bill, spend, receive; `partner`=1 makes contributions), frequency, `next_date`, `anchor_day`, `end_date`, lines as JSON, `share_bp` copied to each invoice/bill it creates |
| `budgets` | One per financial year: `fy_start` (YYYY-MM), name, the history months the builder used |
| `budget_methods` | Per budget and account, how the user chose to build it (`average`, `last`, `schedule`, `manual`, `none`) and its `config` JSON. Only used to set up the next year's builder |
| `budget_amounts` | The budget itself: natural-sign cents per account per month (zero months not stored) |
| `alerts` | Named alerts: `op` (`gt`, `gte`, `lt`, `lte`, `eq`), `amount` (the fixed amount, or the adjustment added to the compare accounts), `active`, `triggered_since`, `dismissed` |
| `alert_terms` | The accounts in an alert: `side` (`watch` or `compare`), `account_id`, `sign` (+1 add, -1 take away) |
| `audit_log` | Append-only change history |

### How documents post to the ledger

| Document | Journal lines |
|---|---|
| Sales invoice | Dr Accounts Receivable (total) / Cr each income line |
| Supplier bill | Dr each expense line / Cr Accounts Payable (total) |
| Customer payment | Dr Bank / Cr Accounts Receivable |
| Supplier payment | Dr Accounts Payable / Cr Bank |
| Spend money | Dr each line / Cr Bank |
| Receive money | Dr Bank / Cr each line |
| Transfer | Dr destination bank / Cr source bank |
| General journal | As entered (AR/AP not allowed) |
| Opening balances | One journal dated the day before the start date; any difference goes to Historical Balancing |

Invoices and bills dated before the start date (opening items) post nothing; see invariant 5 in `CLAUDE.md`.

### Reports

All computed on request from `journal_lines` joined to `journals` and `accounts`:

- **P&L:** income/cos/expense lines grouped by `substr(date,1,7)` for the chosen months
- **Balance sheet:** balances as at each month end. Retained earnings = RE account + all profit before the current financial-year start. Current Year Earnings = profit from FY start to the date
- **Aged AR/AP:** open invoices, balance = total − allocations from payments dated on or before the as-at date, bucketed by days past due. The report also returns the control account balance so the UI can show whether they tie
- **Trial balance:** debit/credit per account

**Account groups** are presentation only. P&L and balance sheet rows carry `group_id`; the frontend (`groupTree`/`treeLines` in `app.js`) arranges rows under group headings and adds the subtotals, so section totals, profit and balances never depend on groups. At every level, groups come first A-Z, then ungrouped accounts A-Z by name, so no numbering scheme is needed. "Groups only" collapses each top-level group to one line.

**Projects** are presentation only too. `?project=ID` on the P&L and balance sheet keeps only that project's accounts (still read through `report_lines()`, so shared-account and shared-invoice cuts apply). Budget vs actual follows, since budget rows are keyed by the same accounts. On the balance sheet, a project view shows its tagged asset/liability/equity accounts plus computed "Project earnings" (the project's profit this financial year) and "Project earnings, earlier years"; it leaves out Other owners' share and the whole-business retained earnings, and returns `balanced: null`, because the project's cash sits in accounts outside it.

### Shared bank accounts and shared invoices/bills

A bank account or credit card can be shared (e.g. a joint account), with `accounts.share_bp` < 10000 giving the user's share. The ledger always stores full amounts, so the account still reconciles to the real statement. All reports (P&L, balance sheet, trial balance, dashboard profit, and the "Your share" column in registers) read lines through `report_lines()`, which cuts them to the user's share (`share_amounts()` works out every cut line once, over the whole ledger):

- lines in a shared bank account are cut to that account's share;
- if every bank line in the journal is in one shared account and the journal isn't the opening balances (a spend, receive, payment or journal from that account), its other lines are cut by the same share, except AR/AP, which stay full so the aged reports tie;
- every other line stays full (e.g. the other side of a transfer from an unshared account).

An invoice or bill can also be shared (e.g. rent split with someone else): `invoices.share_bp` < 10000. Its journal still posts the full amount, and AR/AP stay full (the whole amount is owed), but `report_lines()` cuts its income/expense lines to the user's share (`shared_documents()` supplies the share per journal). Payments against it are normal payments. A recurring sale/bill template carries its own `share_bp`, which each generated invoice/bill copies. The API takes the share as `share_pct` (e.g. 50) on `POST/PUT /invoices` and `/recurring`; leaving it out of a `PUT /invoices` keeps the current share.

Shares are rounded to the cent on running totals, never line by line (rounding each line on its own pushes every half cent the same way, so the error builds up). In a shared bank account, a line's share is the rounded share of the balance after it less the rounded share of the balance before it, in date, journal, line order from the first transaction, so the user's share of the balance is always the rounded share of the real balance and no line is more than a cent out. In a spend or receive from one shared account, the other lines together take exactly the bank line's share; within a journal, cut lines are rounded on their running total so they add up exactly. A shared invoice/bill's lines together take the rounded share of their total. Whatever no longer balances belongs to the other owners and is posted to a pseudo account (`PARTNER`, id 0), shown as the computed equity line "Other owners' share" on the balance sheet and trial balance, so both still balance. Changing the share re-states all history, including locked periods.

### Partner contributions

Money a partner is due to put into an account the user tracks (e.g. a joint account) is a *partner contribution*: an `invoices` row with `kind='sale'` and `partner=1`. It posts **no journal**, so it never touches the P&L, balance sheet or aged receivables (all of those filter `partner=0`). It has one `invoice_lines` row in the `partner` system account (equity, "Partner Contributions", created by `init_db()`). Paying it is a normal receipt (`POST /payments`), but the payment credits the partner account instead of AR; a payment can't mix contributions and invoices. `report_lines()` never cuts partner-account lines and reports them as `PARTNER`, so a deposit into a 50% joint account shows as +half on the bank and +half on "Other owners' share". In the API, `kind=partner` is accepted by `GET /invoices`, `POST /invoices` (with `amount` and optional `description` instead of `lines`) and `POST/PUT /recurring` (stored as `kind='sale'`, `partner=1`; read back as `kind='partner'`). `GET /payments?kind=contribution` lists contribution receipts.

`POST /invoices/:id/to-partner` converts an existing customer invoice: it deletes the invoice's journal, replaces its lines with one partner-account line, and moves each payment's `role='control'` line from AR to the partner account. Bank lines aren't touched, so it works on reconciled payments. It refuses opening items (they're inside the opening AR balance), locked dates, and payments allocated to more than one invoice.

### Bank rules and statement import

The Reconcile screen parses a bank CSV in the browser, then sends the lines to `POST /reconcile/import` with the bank account the user picked. For each line, in order:

0. **Before the last reconciliation.** Dated before the account's latest `reconciliations.statement_date` (the opening one counts) → `before_recon`: no duplicate check, no rule, nothing created. The screen leaves these lines out and says how many. Lines dated on the reconciliation date itself go on as normal. The response's `last_reconciled` gives the date.
1. **Duplicate.** Same account, date (`bank_date`, else the transaction date), amount and statement text (case and spacing ignored) as an existing line's `bank_text` → skipped. Counted, so two identical lines in the file against one already stored gives one duplicate and one new line. The result names the existing line so the screen can still tick it if it isn't reconciled.
2. **Rule.** The first active rule (by `priority`) whose account scope, direction, amount and text all match creates an ordinary `spend`/`receive` journal (bank line carries `bank_text`; the other line goes to the rule's account), tagged `rule_id`/`rule_mode`. Rules win over items the user entered by hand: an unreconciled hand-entered line with the same amount within 7 days is returned as `possible_dup_line_id` and the screen warns. Locked dates are reported as `locked`; other validation errors as `error` (per-line SAVEPOINT).
   A **transfer rule** (target is a bank account) creates a `transfer` journal instead: money out of the imported account goes to the target, money in comes from it. It never applies when importing the target account itself. If the other side is already there (an unreconciled transfer line in this account to/from the target, same amount, within 7 days, with no `bank_text`, e.g. made by the same rule when the other account's statement was imported), the rule claims that line (stores `bank_text`/`bank_date`) and reports it as a `duplicate`, so the transfer is never created twice.
3. **None.** The screen matches it to an unreconciled item (same amount, within 7 days) or lists it as unmatched.

`auto` lines are ticked on the Reconcile screen; `recommend` lines aren't, until reviewed. Reconciling still needs the statement closing balance, so a wrong rule can't silently reconcile. On reconcile, the CSV text of matched hand-entered lines is saved to `bank_text` so the next import skips them.

The rule builder stores pattern *parts* (`text`, `number`, `letters`, `date` with a format like `DD/MM/YYYY`, `any`); `compile_rule_regex()` turns them into a regex (text escaped, parts joined by optional whitespace, `equals` anchored, case-insensitive). Users never write regex.

### Budgets

A budget covers the 12 months of one financial year and P&L accounts only. It is planning data: it never touches journals, balances or the lock date.

The builder has three steps: year, a method per account, review. The builder data (`GET /budgets/builder`) gives each active P&L account its history over the last 12 complete months (fewer if the books are younger; read through `report_lines()`, so shared accounts are cut): `average` (sum / months, rounded half away from zero) and `last` (the latest month with any activity). The user picks a method per account:

- `average` / `last`: that figure in every month.
- `schedule`: a list of segments that add together. Monthly `{freq, amount, from, to}` (months); yearly `{freq, amount, from, to}`, a total spread evenly over those months (leftover cents go to the first months, so it adds up exactly); with `spread: 'quarterly'` it is shared evenly over the quarters instead, landing in `from` and every third month after it up to `to`. Annual `{freq: 'annual', amount, from}` puts the amount in the one month `from` (inside the year); next year's builder puts it in the same month again (annual subscriptions). Quarterly `{freq, amount, from, to?}` (months) puts the amount in `from` and every third month after it, up to `to` if given (no `to` = it continues); `from` may be before the financial year to set the rhythm, but at least one quarter must land in the year. A yearly segment with `spread` set to `weekly` `{…, spread, weekday (0 = Monday), start, end}`, `fortnightly` `{…, spread, start, end}` or `daily` `{…, spread, days: 'all'|'weekdays', start, end}` instead shares the total across the matching dates from `start` to `end` (inside the financial year): that weekday, every 14 days from `start`, or every day / Monday to Friday. Each month gets total × its dates ÷ all dates, rounded cumulatively (`allocate()`) so the months add up exactly; a missing `spread` means `monthly`. Next year's builder moves `start`/`end` forward a year (a month-end `end` stays a month end; a fortnightly `start` keeps its rhythm). Weekly/fortnightly `{freq, amount, first, to?}` (dates), where each occurrence lands in the month it falls in, so some months get 5 weeks or 3 fortnights.
- `manual`: `{amounts: [12 cents]}` in financial-year order.
- `none`: not budgeted.

All the maths is server-side (`POST /budgets/preview` while building, the same code on `POST /budgets`). Saving stores the choices in `budget_methods` and the resulting figures in `budget_amounts`. **From then on the figures are only changed by hand** (`PUT /budgets/:id`), and the choices are never re-applied unless the user rebuilds the budget on purpose (Rebuild with builder, `PUT /budgets/:id/rebuild`), which replaces both. They exist so the next year's builder starts the same way: it takes the latest earlier budget's choices and rolls them forward (`roll_config()`: monthly, quarterly, annual and yearly segments move by the gap in months, so quarters keep their rhythm; weekly/fortnightly start dates move to the same point in the original series, keeping the weekday; typed months are copied as typed, not as later edited). Accounts with no earlier choice default to `average` when they have history, else `none`. Deleting a budget removes its choices too. An account in a budget can't be deleted (archive it); one only marked `none` can.

**Budget vs actual.** The P&L has a view switch: Actual, YTD accumulative, Month by month and Cumulative. Every `GET /reports/pl` response carries `budget_cover` (`available`, `missing` months, the `budgets` that cover the range); the budget views are only offered when every month in the range has a budget, which may mean two financial years' budgets together. With `budget=1` each account row also carries `budget` (per month) and `budget_total`, sections carry `budget_totals`/`budget_total`, and the response adds `gross_profit_budget(_total)` and `net_profit_budget(_total)`. Accounts with a budget but no actuals are included. Budget figures come straight from `budget_amounts`; the actual figures are identical to the plain P&L. YTD accumulative shows one set of totals for the range (actual, budget, variance, variance %, a bar against budget). Month by month is laid out like a budget spreadsheet: Budget, Actual and Difference columns under each month (and a range Total), in whole dollars with zeros left blank. Cumulative is the same grid with running totals from the first month of the range to the end of each month and no Total column (the last month is the total); future months carry actual forward flat, so it shows when cumulative spend comes back within budget. It is worked in the browser from the same per-month arrays. The difference is signed so positive is better than budget (actual less budget for income, budget less actual for costs) and is worked from the rounded figures shown; worse than budget is red.

### Alerts

An alert goes off while `sum(sign * value of watch accounts) <op> sum(sign * value of compare accounts) + amount` is true; with no compare accounts, `amount` is a fixed dollar figure. Alerts are read-only: they never post journals or change reports.

- **Current values only.** Balance sheet accounts use the balance as at today; P&L accounts use this financial year so far (`fy_start()` to today). Transactions dated after today are ignored (`alert_values()`).
- **Full ledger amounts.** Values come straight from `journal_lines`, not `report_lines()`, so a shared bank account counts at its whole balance and matches the bank statement (useful for comparing offset accounts with a loan).
- **State.** `evaluate_alerts()` runs whenever alerts are read (`GET /alerts`, `/alerts/count`, `/dashboard`). When the condition becomes true it sets `triggered_since`; when it becomes false it clears `triggered_since` and `dismissed`, re-arming the alert. "Got it" (`POST /alerts/:id/dismiss`) sets `dismissed` (status `seen`); a seen alert still counts in the menu and shows on the Dashboard until its condition stops, so it can't be forgotten. Editing an alert starts it fresh. Statuses: `triggered`, `seen`, `ok`, `off` (turned off).
- The nav count (`updateAlertCount()` in `app.js`) refreshes after every screen change. An account in an alert can't be deleted.

### Dashboard

The Dashboard shows the visuals the user picks, in the order they choose. Like reports, it is presentation only: every figure is computed on request and nothing is stored except the choice of visuals.

- **Layout.** `settings.dashboard_layout` is a JSON list of `{id, type, opts}`, checked by `clean_layout()` and saved with `PUT /dashboard/layout`. That call writes a `dashboard_layout` audit row. When the setting is unset, `default_layout()` gives one tile per bank account plus the standard visuals.
- **Types:**
  - `tile`: one account or group, with a 12-month trend.
  - `profit_forecast` (shown as Profit outlook): profit so far added up, the budget added up, and the forecast (profit so far plus each later month's budgeted profit).
  - `in_out`
  - `budget_used`: `mode` `to_date` or `full_year`; `by` `account` or `group`; `sort` `pct` (share of budget used; rows with no budget last) or `spent` (dollars); `track`, up to 8 expense or cost of sales account/group refs to show instead of the default; or `exclude`, up to 40 refs left out of the default (never both, `clean_picks()`). The default is the 8 rows that have used the most, by account or top-level group. Every view is sorted by `sort`, most first; an excluded account also comes out of its group's total.
  - `dollar`: `account` or `group`.
  - `yoy`: `year` or `month`, `spending` or `income`, and `by` `account` or `group` (each account counts under its top-level group). Up to 15 rows, biggest increase first. `picks` holds a separate `{track, exclude}` pair for `spending` and for `income` (track up to 15, exclude up to 40, same rules as `budget_used`); the side showing uses its own pair.
  - `next_days`: 14, 30 or 60 days.
  - `calendar`: `overall` or a bank account id.
  - `net_worth`: half width, first by default (beside `in_out`, with `profit_forecast` beside `budget_used`). A saved `profit_budget` or `cash_runway` visual (both retired) is replaced by `net_worth` in that place, moving an existing Net worth card there; if `profit_forecast` comes earlier, the two then swap (`dash_layout()`).
  - `goals`: a name, account or group, target and optional date for each goal.
  - `two_years`
- **Account references.** A reference is `{account_id}` or `{group_id}`. A group means every account in it and in its subgroups (`group_account_ids()`). If a referenced account or group is deleted, its visual comes back as `{missing: true}` and asks the user to edit or remove it.
- **Figures.**
  - `DashBooks` makes one pass over `report_lines()` up to today, so shared accounts and shared invoices count at the user's share. Budgets are read from `budget_amounts`.
  - Balance sheet accounts use the balance at month end, and today for the current month. P&L accounts use the total for the period.
  - The profit forecast adds each later month's budgeted net profit to the actual profit so far. Comparisons with the budget "so far" include the current month's budget in full, not pro rata by day, so a bill paid in one go early in the month doesn't look overspent.
  - The bank spending calendar leaves out `transfer` journals.
  - Coming up projects active recurring templates with `advance()`.
- **Drawing.** The charts are hand-drawn SVG in `app.js` (`DASH_DRAW`), with no library, so the app still works offline.

## API reference

All endpoints are under `/api`, take and return JSON, and require header `X-Ledger: 1`. Money is integer cents.

| Method & path | Purpose |
|---|---|
| `GET /state` | Settings, accounts (with balances), contacts, account groups, projects (`{id, name, account_ids}`); runs due recurring once per day |
| `PUT /settings` | Update settings (business name, FY month, invoice number, start date, lock date, setup_done) |
| `GET/PUT /opening` | Read or replace opening balances (`{balances: {account_id: natural_cents}}`). `locked_accounts` lists accounts with a real reconciliation; their opening balance can't change (PUT keeps it and their opening reconciliation) |
| `GET/POST /accounts`, `PUT/DELETE /accounts/:id` | Chart of accounts. `code` is optional (generated on create, kept on edit). A name already used by another account is refused; a pre-existing duplicate can still be edited until it is renamed. `group_id` puts the account in a group; `new_group: {name, parent_id}` creates one and joins it in the same request. Changing an account's type takes it out of a group of the old type. `project_ids` (optional) sets exactly which projects the account is in |
| `POST /groups`, `PUT/DELETE /groups/:id` | Account groups (`{name, type, parent_id, account_ids}`; `account_ids` sets the exact members). Delete moves the group's accounts and subgroups up one level |
| `POST /projects`, `PUT/DELETE /projects/:id` | Projects (`{name, account_ids}`; `account_ids` sets the exact members). Delete removes only the project, never accounts or transactions |
| `GET/POST /contacts`, `PUT/DELETE /contacts/:id` | Contacts |
| `GET /invoices?kind=&status=&contact_id=` | List (status: open, overdue, paid, void, all) |
| `GET/PUT /invoices/:id`, `POST /invoices`, `POST /invoices/:id/void` | Invoices and bills |
| `GET/POST /payments`, `GET/DELETE /payments/:id` | Receipts and payments with allocations |
| `POST /txn/:source` (spend, receive, transfer, journal) | Create a bank transaction or journal |
| `GET /journals?source=&from=&to=`, `GET/PUT/DELETE /journals/:id` | List, edit and delete those transactions. A reconciled one can't be deleted, but PUT may change its categories and unreconciled lines as long as the date and every reconciled line (account and amount) stay the same; the lines keep their `recon_id` |
| `GET /register?account_id=&from=&to=` | Account transactions with running balance; when shared accounts affect it, also `share`/`share_balance` per line and `share_opening`/`share_closing` |
| `GET /reconcile?account_id=`, `POST /reconcile` (optional `bank_text: {line_id: text or {text, date}}`), `POST /reconcile/undo` | Bank reconciliation |
| `POST /reconcile/import` | Statement lines for one account: skip duplicates, apply bank rules (`{account_id, lines: [{date, amount, description}], mapping?}`; `mapping` = the column choices, saved on the account and returned as `csv_map` in `/state`) |
| `GET/POST /rules`, `GET/PUT/DELETE /rules/:id`, `POST /rules/reorder`, `POST /rules/test` | Bank rules; delete archives a rule that has created transactions; test returns the regex, a sample match and recent matching lines |
| `GET/POST /recurring`, `GET/PUT/DELETE /recurring/:id`, `POST /recurring/:id/skip`, `POST /recurring/run` | Recurring templates |
| `GET /reports/pl?from=YYYY-MM&to=YYYY-MM[&budget=1][&project=ID]` | Profit & Loss by month, with `budget_cover` and `project`. `project` limits it to that project's accounts. `budget=1` adds budget figures and fails (400) unless every month has a budget |
| `GET /reports/bs?from=YYYY-MM&to=YYYY-MM[&project=ID]` | Balance sheet, one month-end column per month (max 36). `project` shows only that project's accounts and earnings (`balanced: null`). Older form `?to=YYYY-MM&count=N` still works |
| `GET /reports/aged?kind=sale\|bill&as_at=` | Aged receivables/payables |
| `GET /reports/tb?as_at=` | Trial balance |
| `GET /budgets` | Budgets with yearly income, expenses and net profit |
| `GET /budgets/builder?fy=YYYY-MM` | Builder set-up for a financial year (defaults to the first of this/next years without a budget): months, history window, earlier budget, per account `average`/`last`/`last_month`, default `method`/`config`, `from_prior` |
| `POST /budgets/preview`, `POST /budgets` | `{fy, name?, accounts: [{account_id, method, config}]}`. Preview returns 12 values per account (an `error` per account instead of failing) and totals; create saves it |
| `GET/PUT/DELETE /budgets/:id` | Budget laid out like the P&L; `PUT {name?, amounts: [{account_id, month, amount}]}` edits figures by hand (amount 0 removes) |
| `GET /budgets/builder?budget=ID`, `PUT /budgets/:id/rebuild` | Rebuild: the builder opened again on a built budget. Each account starts with its saved choice; one whose figures no longer match that choice (changed or added by hand; average/last month are checked against the history the budget was built from) starts as `manual` holding its current figures, flagged `edited`. `PUT {name?, accounts}` (same shape as `POST /budgets`) replaces the budget's choices and figures and records the current history window |
| `GET /alerts`, `GET /alerts/count` | Every alert with `watch`/`compare` accounts and their current `value`, `watch_value`, `compare_value`, `met`, `status` and a plain-English `summary`; the count of alerts going off (`triggered` or `seen`) |
| `POST /alerts`, `GET/PUT/DELETE /alerts/:id` | `{name, op, active?, watch: [{account_id, sign?}], compare: [{account_id, sign?}], amount}` (cents) |
| `POST /alerts/preview` | Same body (name not needed): the evaluated alert, nothing saved. Used for the live "Right now" box |
| `POST /alerts/:id/dismiss` | "Got it": marks a triggered alert as seen. It still counts until the condition stops |
| `GET /dashboard`, `PUT /dashboard/layout` | The dashboard's `layout`, the data for each visual (`widgets`, keyed by visual id) and `alerts` going off; save the list of visuals (body `{layout}`, returns the same as GET) |
| `GET /audit`, `POST /backup` | Audit log, manual backup |

## Design decisions

- **Standard library only.** The app has to start on a fresh Windows machine with just Python and survive years without dependency maintenance.
- **Integer cents.** No floating-point drift in totals.
- **No stored balances.** Reports can't disagree with the ledger, and back-dated corrections flow through automatically (until the period is locked).
- **Opening items rather than migrating MYOB history.** You start clean from a date, which avoids a lossy import.
- **CSV parsing is client-side; only the description is kept.** The file is parsed in the browser. Statement text is stored only as `journal_lines.bank_text` on lines that rules created or that were matched, so re-imports can skip them. Bank rules create ordinary spend/receive journals, so every report and invariant treats them like hand-entered ones.
- **Budgets keep choices and figures apart.** The builder's choices only seed next year's builder; a built budget is plain figures, so changing how you'd build it never rewrites a budget you've already made.
- **Threaded server.** One thread per connection, so a browser holding an idle connection open can't stall other requests. Each request still runs in its own `BEGIN IMMEDIATE` transaction, which SQLite runs one at a time.
- **Localhost only** with a custom-header check, so other websites in the same browser can't call the API.
