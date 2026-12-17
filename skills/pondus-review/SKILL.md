---
name: pondus-review
description: Review any period in Pondus in plain words (a week, a month, a quarter, a year, or a range the user names) - what came in, what went out and what was saved, against the user's usual periods of the same length, budgets and goals, what stands out, and what to adjust - and answer questions about the user's spending. Use when the user asks how their week, month or year went, for a report or summary, how a budget or goal is doing, or how much they spent on something.
---

# Pondus review

Goal: the user understands the period in a few minutes and leaves with one or two concrete
things to adjust. Numbers come from Pondus, never from estimates.

Answer in the language the user writes in, with the user's base currency from
`get_setup_context` (`preferences`); the summaries come in USD, so say which currency each
figure is in. Work only through the Pondus connector tools (named like `get_setup_context`).

## 0. Before starting

- If the Pondus connector is not connected, ask the user to connect it and stop.
- Review the period the user names; without one, the last full month. Check
  `get_statement_coverage`: if an account has no movements in the period, say it looks
  incomplete and offer to import the missing statements first.

## 1. The period in numbers

- `get_financial_summary` for the period and the periods of the same length before it: take-home pay, other income,
  spending and savings, and the savings rate.
- `get_category_variance` over the last year: which buckets were above or below their usual
  range in the period.
- `get_tag_totals` for the period when the user has tags: what each one (a trip, a move) came
  to across categories.
- `search_transactions` for the period's largest movements and anything new: a payee not seen
  before, a subscription that started, a refund, an installment plan that began
  (`get_debt_summary`), a withholding whose credit did not arrive (`get_pending_withholdings`).

## 2. Plans

- `get_budget`: the household's monthly plan and this month read against it - the flexible
  pool and what is left of it per day, each fixed bill due, paid or over, and what is set aside
  for each non-monthly bill. The plan runs by month: for a shorter or longer period, compare
  against the share of the month that period covers and say so.
- `get_goals`: each goal's progress, and whether the period's saving keeps it on track.
- `get_savings_forecast` when the user asks where they are heading.

## 3. Report

Lead with three lines: earned, spent, saved, each against a usual period of the same length. Then, briefly:

- the two or three categories that moved most, with the movements behind them;
- whether the flexible pool lasts the month, and any fixed bill that cost more than planned;
- goals ahead or behind;
- anything unusual worth a look.

End with one or two suggestions the user can act on (a bill to plan as fixed or non-monthly, a subscription to
review, an amount to move to a goal). Offer to make the change; any write waits for a yes.

## 4. Loose ends

`get_setup_gaps`: mention movements without a category and accounts missing a balance, and
propose the fix. Do not apply it without a yes.

- `planning` says what is still empty: no budget (`hasBudget`), no goals, no recurring
  movements, and repeating movements Pondus found that nobody confirmed (`suggestedPatterns`).
  Mention each in a line and offer the step that fills it, once; skip what the user already
  said they do not want.

- `balanceChecksDue` lists balances no statement shows (a wallet's dollars) whose last check is
  over 35 days old (`due`) or that no longer match it (`drifted`: something was added on or
  before that day). Offer to check each with `check_account_balance`: ask the user for the figure
  their app shows and what the difference was, as `pondus-import` does in step 3b. Never fix one
  with `set_opening_balance`, which rewrites the account's history.

- A currency exchange recorded as a plain expense and income inflates both spending and income:
  `search_transactions` with `kinds` `income` and `expense` around the same day, and propose
  linking it with `link_movements` as an exchange.
- Transfers still unlinked (`search_transactions` with `linked: false`) may be money that went
  to or came from someone else. Ask what they were before proposing a category.
- To recategorize several movements at once, use `categorize_movements`.
- A movement with `parts` is split: each part counts in its own category and it is not
  uncategorized. Change its parts with `split_movement`, or give it one category again with
  `unsplit_movement`, only after a yes.
- To tag movements that belong together across categories (a trip, a move, what work will pay
  back), use `tag_movements`, after a yes; `create_tag` makes a tag that does not exist yet. A
  shared movement takes only its shared household's tags.

## Questions

For a question such as "how much did I spend on delivery this year", use `search_transactions`
with the period and the category or payee, and say how many movements the answer covers. If the
search may miss some (a payee written several ways), say so and show the variants found. For
"how much did the trip cost", use `get_tag_totals`, and `search_transactions` with its `tagId` for
the movements behind it.

## Do not

- Estimate a figure the tools do not give.
- Change anything without the user's yes.
- Give investment advice; describe what the data shows.
