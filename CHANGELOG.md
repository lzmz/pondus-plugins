# Changelog

## 2026-12-17 (tags across categories)

- `pondus` 1.13.0: `create_tag` makes a tag in the user's household or a shared one, and
  `tag_movements` puts tags on movements and takes them off; a shared movement takes only its
  household's tags. `get_tag_totals` says what each tag came to over a period, and
  `search_transactions` finds a movement by its tag or a part's and lists the tags it carries.
  `pondus-review` reports tag totals and answers "how much did the trip cost"; `pondus-import` and
  `pondus-setup` offer to tag movements the user says belong together.

## 2026-12-17 (income counted once, loans and what repeats in the setup)

- `pondus` 1.12.0: `pondus-setup` gains an income step for any user, with or without payslips:
  with one on file, the bank credit for its net is linked as a transfer from the payroll account
  instead of counting the pay twice, a payslip that prints only totals is imported as printed,
  and tax the payslip returns lowers that tax. It asks about loans the user owes, even with no
  statement, and offers to schedule their payments. An account connected in the app starts its
  movements on the month chosen for the history, with an opening balance on that day. `check_payslip` marks a credit for the net
  stored as income (`countedTwice`); `import_draft` looks for movements that repeat, as the app
  does, and reports `newRecurringPatterns`; `get_setup_gaps` adds `planning` (budget, goals,
  recurring movements, unconfirmed patterns), which `pondus-setup` and `pondus-review` read.
  Needs the Pondus connector version that returns those fields; with an older one the skills
  work as before.

## 2026-12-16 (a movement is split among categories)

- `pondus` 1.11.0: `split_movement` divides one income, expense or refund among parts, each with
  its own category, amount, note and tags, adding up to the movement's amount; `unsplit_movement`
  gives it one category again. An installment purchase is split once, for every installment.
  `search_transactions` lists a split movement's `parts`, finds it by a part's category and no
  longer calls it uncategorized; `get_payee_history` groups split movements apart, and rule
  suggestions skip them. `pondus-import` and `pondus-setup` offer a split when the user says a
  purchase held several things; `pondus-review` reads parts and changes them after a yes.

## 2026-12-16 (a budget is a monthly plan)

- `pondus` 1.10.0: a budget is one standing monthly plan per household: expected income, monthly
  savings, fixed and non-monthly bills, and one flexible pool for everything else. `get_budget`
  replaces `get_budgets` and reads this month against the plan; `save_budget_plan`,
  `save_budget_line` and `delete_budget_line` replace the period and template tools.
  `pondus-setup` agrees the plan and its bills with the user; `pondus-review` reports what is
  left of the flexible pool and any bill over its amount.

## 2026-12-14 (movements import already categorized)

- `pondus` 1.9.0: `pondus-import` proposes a category for every row the preview leaves in the
  default category, not only for history mismatches, and once the user agrees puts each one in the
  draft as `categoryId`, so movements import already categorized instead of being fixed afterwards.
  After an import, a first one above all, it proposes rules for the payees that repeat. Needs the
  Pondus connector version whose `get_import_contract` offers `categoryId`; with an older one it
  still categorizes after importing. When Pondus refuses a statement because too many drafts
  wait, it lists them and offers to discard the ones the user names (`discard_import_drafts`).

## 2026-12-10 (a withholding is claimed from the conversation)

- `pondus` 1.8.0: `claim_withholdings` moves withholding charges whose credit will not come to the
  tax return, or puts them back, the way the Debt page does. `pondus-import` offers it for a charge
  `get_pending_withholdings` lists as overdue once the user says the account will not return it.
  A charge is now overdue once a later statement of its account is imported without the credit,
  rather than after a fixed number of days.

## 2026-12-10 (balances without statements are checked)

- `pondus` 1.7.0: a balance no statement shows, such as a wallet's dollars, is checked with the
  new `check_account_balance` instead of moving its opening balance. `pondus-import` (step 3b)
  asks for the figure the app shows and what the difference was, and records it as parts that add
  up to it; `pondus-review` offers to check the balances `get_setup_gaps` lists in
  `balanceChecksDue`. `get_account_balances` carries each followed balance's `lastCheck`.

## 2026-12-10 (withholdings to be credited back)

- `pondus` 1.6.0: a withholding row carries its `taxRegime`, the regime's identifier as printed,
  so Pondus can pair a charge with the credit that returns it. After importing a statement that
  charges or credits one, `pondus-import` reads `get_pending_withholdings` and says whether the
  credit arrived; `pondus-review` reports a withholding whose credit did not. A charge the user
  moves to their tax return in Pondus is reported under `toDeclare` with `claimedByUser`.

## 2026-12-10 (balances close, every payee checked)

- `pondus` 1.5.0: `pondus-import` treats the balance check after importing as part of closing a
  statement, per currency, and always calibrates with the whole previous statement. It goes
  through the preview's `historyMismatches` instead of looking payees up one by one, refuses a
  preview with `ledgerMismatches`, creates a specific rule ahead of a broader one with
  `beforeRuleId`, and lets Pondus pair cash withdrawals with the cash account. New guidance on
  money sent to people (`other`, never `account_transfer`) and on money that comes back (gift,
  share paid back, own money returning). `reference/reading-statements.md` adds that a payment
  printed twice is two payments, a credit balance a card returns undoes a payment, and a tax
  collected on account of another is a withholding.

## 2026-11-26 (whole history needs no opening balance)

- `pondus` 1.4.0: an account without an opening balance counts its whole history, so
  `pondus-setup` and `pondus-import` set none for an account whose statements go back to the day
  it opened, and take one from the oldest statement only otherwise. `get_setup_gaps` lists only
  accounts with neither an opening balance nor any movement.

## 2026-11-25 (notes on each source, kept by the user)

- `pondus` 1.3.0: `pondus-import` no longer ships notes on particular banks. What holds for any
  statement is in `reference/reading-statements.md`; what the agent learns about each of the
  user's own sources it keeps in `~/.pondus/statement-notes.md` (or in its memory when it cannot
  write files), only after a statement passed every check, and never with an amount, a name or
  a number from it.

## 2026-11-15 (every movement names its account)

- `pondus` 1.2.0: Pondus no longer has payment methods; every movement names the account it went
  through. The skills create accounts only, leave `paymentMethodId` out of `preview_import`, and
  let a payslip land in the payroll account Pondus opens for it. `create_payment_method` and
  `update_payment_method` are gone from the connector.

## 2026-11-14 (link pairs, recategorize many)

- `pondus` 1.1.0: the skills use the connector's new tools. `link_movements` links a currency
  exchange printed as a plain expense and income, or a transfer Pondus left unlinked;
  `categorize_movements` recategorizes many movements at once; `search_transactions` filters by
  kind and by linked or unlinked legs. `pondus-import` and `pondus-review` check for unlinked
  exchanges and transfers.

## 2026-11-13 (compare before previewing)

- `pondus` 1.0.1: `pondus-import` gets step 3b. Before showing a preview it calibrates each
  source against its previous statement, compares kinds, dates and references with the stored
  rows, reads each unusual payee's history, checks the other accounts for oddities (negative
  cash, other legs of withdrawals and transfers) and handles currencies that have no statements.
  The layout notes record the withholding movement type and the wallet dollar gap.

## 2026-11-12 (one plugin)

- One plugin, `pondus` 1.0.0, with one import. `pondus-import` takes attached statements or
  reads them from a folder set up once in `~/.pondus/import.json`; the `pondus-import-folder`
  plugin and skill are gone. The wallet parser and the regression check move into
  `pondus-import`.

## 2026-11-12 (any period)

- The skills no longer assume a month. `pondus-monthly-close` is now `pondus-import` and
  `pondus-monthly-review` is now `pondus-review`: imports take statements of any period and the
  review covers whatever period the user names, the last full month by default.
- The folder-based plugin and skill `import-monthly-statements` is now `pondus-import-folder`
  1.0.0; its settings move to `~/.claude/pondus-import-folder/config.json`. `pondus` is 0.4.0.

## 2026-11-12

- Renamed for the Pondus brand: the marketplace is `pondus-plugins`, the plugin `vitra` is now
  `pondus` 0.3.0, the skills are `pondus-setup`, `pondus-monthly-close` and
  `pondus-monthly-review`, and the connector is the `pondus` MCP server.
  `import-monthly-statements` 2.0.0 ships the renamed skills and connector.

## 2026-10-13 (history)

- `vitra` 0.2.1 and `import-monthly-statements` 1.1.1: `vitra-setup` asks how much history the
  user wants, loads every statement from that month on and imports it oldest first.

## 2026-10-13 (later)

- `vitra` 0.2.0 and `import-monthly-statements` 1.1.0: add `vitra-setup`, which proposes the
  accounts from the user's statements and agrees them before creating anything, and
  `vitra-monthly-review`.

## 2026-10-13

- `vitra` 0.1.0: Vitra connector and the `vitra-monthly-close` skill.
- `import-monthly-statements` 1.0.0: Vitra connector and the folder-based monthly close; settings
  live in `~/.claude/import-monthly-statements/config.json`.
