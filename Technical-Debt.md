# Technical debt

Snapshot of the BankVision repo on November 21, 2026. The app is a Vite + React client. Every figure comes from `src/data/mockData.ts`. There is no server, database, or API.

## What counts as technical debt here

Technical debt is a choice already in the code that makes the next correct change more expensive, easier to get wrong, or likely to disagree with another screen. The cost is the interest. A missing product (Plaid, accounts you can edit, login) is a gap in the roadmap. A single typo that is fixed in one place and stays fixed is a defect. An item is on this page when the current structure would recreate the problem as soon as the data or the UI changes.

Three tests, applied to every item:

1. ****Spread.**** The same rule lives in more than one file, or a live calculation sits next to a handwritten copy of its result.

2. ****Interest.**** The next honest change (a new account, a paused bill, a new month of transactions) requires a hunt through JSX, and missing one spot leaves two screens disagreeing.

3. ****Hidden contract.**** A future reader can believe a number is derived because of where it sits on the page. The source shows it is a string literal.

Severity is the interest rate, not a moral ranking:

- ****Blocker**** — the app fails to load, or the headline number is already wrong.

- ****High**** — two screens disagree today, or one user action updates only one of them.

- ****Medium**** — the duplication or the dead path will tax the next feature.

- ****Low**** — naming or routing that will mislead the next edit, with no wrong dollar amount today.

## Summary

The six pages are readable, and the domain types are worth keeping. The debt is that each page owns its own math, its own currency formatting, and a private copy of state. Several numbers on screen are string literals sitting beside a live calculation of a different number. `tsc` does not catch the unused imports, because `noUnusedLocals` is off.

Pay the blocker and the money-math items first. Leave the visual design of the six pages in place and feed them from one set of functions.

## TD-01. The app does not boot

****Severity:**** Blocker

****Where:**** `index.html` line 95, `src/main.tsx`

The HTML entry loads `/src/main.jsx`. The file on disk is `src/main.tsx`. Vite does not rewrite that URL, so the module request 404s and React never mounts.

`src/main.tsx` also imports `./App.tsx` with an extension. Every other file imports without an extension (`./components/Sidebar`). `tsconfig.json` sets `allowImportingTsExtensions` and `jsx: react-jsx`. The explicit `.tsx` suffix and the unused `import React from "react"` are leftovers of an earlier entry file.

****Why this is debt.**** The script URL and the filename are a contract that was allowed to fork. Anyone who renames `main.tsx`, adds a second entry, or copies `index.html` into a static host will hit a blank page with a 404 in the network log and no compile error. Typecheck does not look at `index.html`. The mismatched import style makes the next person unsure which form is legal, so both forms will keep spreading. A boot failure is a defect on its own. It stays debt until the HTML entry and the TypeScript entry are generated from the same source, or until a smoke check loads `/` and fails the build when the script 404s.

****Direction.**** Point the script src at `/src/main.tsx` (or rename the entry so the tag matches). Drop the unused React import and the `.tsx` suffix so `main.tsx` matches the other files.

## TD-02. Three different net-worth figures

****Severity:**** Blocker

****Where:**** `src/pages/Dashboard.tsx` lines 38–40, the landing hero in `src/pages/Landing.tsx`, `src/pages/Growth.tsx` line 48, `netWorthHistory` in `src/data/mockData.ts`

Positive balances sum to ****$84,152.50****. The only negative balance is the card, ****−$1,245.67****. Dashboard net worth is ****$82,906.83****.

| Source | Value | How it is produced |

| --- | --- | --- |

| Dashboard | $82,906.83 | Sum of `accounts` where `balance > 0`, minus the absolute value of negative balances |

| Landing hero | $77,906.83, assets line $79,152 | Written into the JSX. $79,152.50 is the asset sum with the $5,000 emergency fund removed. $79,152.50 − $1,245.67 = $77,906.83 |

| `netWorthHistory` Jan 2026 | 77906 | Static series. Drops the cents |

| Growth calculator principal | 77906 | Literal passed to `calculateProjection`. The chart subtitle reads the history array instead |

The landing page, the history chart, and the calculator describe a book that excludes the emergency fund. The dashboard includes it. Any edit to `accounts` updates only the dashboard.

****Why this is debt.**** Net worth is the identity of the product. It is already implemented four times, and the four implementations disagree. That is the definition of interest: the formula was copied into marketing JSX and into a chart series at a moment when the fixture was smaller, and the copies were never pointed back at the function. Adding the emergency fund (or any later account) cannot be done in one place. A contributor who “updates the demo numbers” will fix whichever screen they have open. The other three stay wrong, and the app still typechecks, because a string literal and a `reduce` have the same type. The history series also freezes a rounded integer, so even a correct later month has to be typed by hand next to a function that already knows the cents.

****Direction.**** One function, `netWorth(accounts)`, used by the dashboard, the landing hero, the history’s latest point, and the calculator’s principal.

## TD-03. Dashboard badges are not the calculation next to them

****Severity:**** High

****Where:**** `src/pages/Dashboard.tsx` lines 73, 83, 87, 96, 109, 148–151

The big numbers are computed. The captions beside them are constants.

| Caption | Literal | What the fixtures actually say |

| --- | --- | --- |

| “+$2,397.75 today” | line 73 | Sum of `change24h` across all seven accounts is ****+$329.44**** |

| “+3.2%” on assets | line 83 | No series in the fixtures produces 3.2% |

| “Across 6 accounts” | line 87 | True today only because six balances are positive. The count is not derived |

| “−$89.50” on liabilities | line 96 | Happens to equal the card’s `change24h`. A second liability would not be included |

| “12 active” | line 109 | Happens to equal `recurringPayments.filter(r => r.isActive).length`. Pausing a bill on the other page does not change this (see TD-07) |

| “+49.8%” on the net-worth chart | line 151 | (77906 − 52000) / 52000 = 49.8% against the ****history**** series, not against the live $82,906.83 |

****Why this is debt.**** Each badge was a shortcut: the author computed the number once, pasted the result into the subtitle, and shipped the layout. The shortcut is invisible because the subtitle sits in the same card as a live total, so it reads as a label for that total. The interest shows up on the next data change. Update a balance, and the total moves while “+$2,397.75 today” stays. The two numbers are not even wrong in the same direction, so a reader cannot see which one to trust. “Across 6 accounts” and “12 active” are especially expensive, because they are true by coincidence. A coincidence in the UI teaches the next editor that the caption is safe to leave alone. Tests cannot protect a caption that is not an expression.

****Direction.**** Delete a caption, or compute it from the same values as the total. A hardcoded percent next to a live total will drift on the first data edit.

## TD-04. Two monthly-recurring formulas

****Severity:**** High

****Where:**** `src/pages/Dashboard.tsx` line 41, `src/pages/RecurringPayments.tsx` lines 19–25 and again around lines 167–171

Dashboard:

```ts

recurringPayments.filter(r => r.isActive).reduce((sum, r) => sum + r.amount, 0)

That treats every amount as already monthly. The recurring page converts frequency first:

- monthly: amount
- biweekly: amount × 2
- weekly: amount × 4.33
- yearly: amount / 12

There are twelve active rows. The raw sum is **$2,635.94**. The normalized sum is **$3,135.94**, because “Fidelity Auto-Invest” is $500 biweekly (`rp-9`). The yearly total on the recurring page is that normalized number × 12 = **$37,631.28**. Multiplying the dashboard figure by 12 gives **$31,631.28**.

The same ×2 / ×4.33 / ÷12 logic is copied again inside the category summary at the bottom of `RecurringPayments.tsx`.

**Why this is debt.** The business rule “what does this bill cost per month?” is the rule every later feature will need: safe-to-spend, the growth contribution, budget vs bills, yearly totals. It already has two answers, and one of those answers is inlined a second time for the category breakdown. The interest is that the weekly factor 4.33 is an approximation with no name. The next person who wants 52/12, or who wants biweekly × 26/12, will “correct” one copy and leave the others. Dashboard and the recurring page will then disagree by a different amount, and both will look intentional. A named helper with the approximation written next to it turns one decision into one decision. Until then, every new screen that sums bills is a chance to invent a third formula.

**Direction.** One `monthlyAmount(payment)` helper. Dashboard, the yearly total, and the category summary all call it. Write the 4.33 choice down beside the helper so it is not “fixed” differently in each file.

## TD-05. Spending is three unrelated datasets

**Severity:** High **Where:** `transactions` and `spendingByCategory` in `src/data/mockData.ts`, `src/pages/CreditCards.tsx` lines 9–25, the dashboard pie and budget bars, the savings budget bars

Nothing on the spending charts is reduced from `transactions`.

- `spendingByCategory` drives the dashboard pie and both budget-bar UIs. “Food & Dining” is $485. The grocery and restaurant transactions in the fixture (`Whole Foods` $87.32, `Chipotle` $14.25) sum to $101.57. “Investments” $1,000 is included in a chart titled “Spending Breakdown.”
- `CreditCards.tsx` has its own `categoryBreakdown` and `monthlySpending` arrays inside the component. The six category amounts sum to **$1,230**. The nine transactions on `acc-5` sum to **$348.26**.
- Rewards copy (“$24.90 this month”, “$298.80 annually”), the “increased 18%” sentence, and “Due: Feb 15” are JSX strings. The utilization **bar** is real: `abs(balance) / 3000`. The red alert under it repeats “41.5%” as text, and `alerts` in the fixture says “42%”. 1245.67 / 3000 = 41.522…%, so the bar is the only one of the three that follows the balance.

`creditLimit = 3000` is a local constant (`CreditCards.tsx` line 38). It is not a field on `Account`. A second card, or a limit change, cannot be represented in the data.

**Why this is debt.** Transactions are the source of truth a fintech eventually has to keep. The charts were built from a parallel summary because grouping, budgeting, and “this month” were not written yet. That parallel summary is now a second ledger. It has no foreign key to a transaction, so it cannot be reconciled, and it cannot go stale in a way the type system notices. The interest is concrete: import a CSV, add a transaction, or recategorize Whole Foods, and every chart the user trusts stays on the old story. The credit limit is the same pattern one level down. It is a property of the account that was stashed in the component because the `Account` type had no field for it. The next card has nowhere to put a different limit except another local constant, which is how one screen becomes a pile of special cases. The 41.5% / 42% split is the interest already being paid: the same ratio was rounded by hand in two sentences and computed in a third place.

**Direction.** Categories and monthly card spend are grouped from `transactions`. Credit limit, statement due date, and APR live on the account. The 30% utilization threshold can stay as a named constant. Alerts read that constant.

## TD-06. Statements are hand-filtered and mis-assigned

**Severity:** High **Where:** `src/data/mockData.ts` lines 289–317, `src/pages/Statements.tsx` lines 24–38

`bs-1` is “Checking • ****4521” and its transactions are `accountId === 'acc-1' || accountId === 'acc-5'`. `acc-5` is the rewards card. Card spend (Netflix, Whole Foods, Amazon, and the rest) renders inside the checking statement.

`bs-3` is the brokerage `****9012` (`acc-3`) and also pulls `acc-4` (Roth IRA, mask `****3456`). No Roth transaction exists today, so the extra account is invisible. The filter still describes the wrong account.

`bs-2` (SoFi) has `transactions: []`. That matches the fixture (no `acc-2` or `acc-7` rows). The emergency fund (`acc-7`, also SoFi, `****1234`) has no statement at all.

The institution `<select>` options (`All`, `Bank of America`, `SoFi`, `Fidelity`) are written in the component. They are not the distinct institutions on `bankStatements`. The Export button has no `onClick`.

**Why this is debt.** A statement is a view of one account over a period. The fixture instead stores a hand-built `Transaction[]` on each statement, with the account ids written out as a boolean expression. That expression is a query that escaped into the data file. The interest is that the query can be wrong forever without a failing test: `bs-3` already includes an account that has no rows, so the screen looks fine. The next transaction posted to the Roth will appear on the brokerage statement, and the person debugging it will look at the page, not at a filter buried in the fixture. The dropdown is the same kind of escaped query. Add a credit union and the data will contain it while the filter cannot select it. Export with no handler is a smaller version of the same habit: the control was drawn before the behavior existed, and the type of `button` does not require an `onClick`. The empty handler is how placeholder UI becomes a permanent API. Callers will eventually depend on the button being there.

**Direction.** A statement points at an `accountId`. Its rows are `transactions.filter(t => t.accountId === statement.accountId)`. One statement per account. Build the dropdown from the data. Give Export a real download, or remove the button until it has one.

## TD-07. Page state does not survive navigation or refresh

**Severity:** High **Where:** `src/pages/RecurringPayments.tsx` line 6, `src/pages/Dashboard.tsx` line 37, `src/pages/Growth.tsx` lines 16–18

`RecurringPayments` copies the fixture into `useState`. Pause and the Active / Paused filter update that copy only. `Dashboard` imports `recurringPayments` fresh, so a paused bill still counts on the dashboard, and a refresh restores every bill.

`hideBalances` lives inside `Dashboard`. Statements, credit cards, recurring, growth, and savings keep formatting money with `toLocaleString` / `toFixed` and never see the toggle.

Growth’s scenario, monthly contribution, and return rate are local state. The main area chart does not use them. It plots `growthProjections[scenario]`, a static series. The calculator plots a second, live series from `calculateProjection`. Changing the contribution updates the small chart and leaves the “10-Year Growth Projection” chart alone.

There is no context, store, or `localStorage`.

**Why this is debt.** `useState(fixture)` feels like a reasonable way to make a demo interactive. It splits the model into “the data” and “a page’s private draft of the data.” Every later feature that should react to a pause, a hidden balance, or a contribution has to know which draft to read. The interest is already visible: the dashboard’s “12 active” badge and the recurring page’s toggle are two answers to one question, and only one of them changes when the user acts. Refreshing throws the user’s action away, so the interaction cannot be trusted and also cannot be tested from the outside. Growth makes the split worse. The controls look like inputs to the hero chart. They are inputs to a second chart. The next editor will wire a new control to whichever chart they notice. A single store is the cheap version of this fix. Waiting until each page has its own `localStorage` key is the expensive version, because the drafts then disagree across tabs as well as across routes.

**Direction.** One module owns accounts, transactions, recurring rules, and UI preferences. Pages read selectors. Persist preferences only after the selectors exist, otherwise each page will grow its own storage key.

## TD-08. Idle cash, what-if cards, and savings goals are constants

**Severity:** Medium **Where:** `src/pages/Dashboard.tsx` lines 304–326, `src/pages/Growth.tsx` lines 204–223, `src/pages/Savings.tsx` lines 127–155, `savingsOpportunities` in `src/data/mockData.ts`

These look like outputs and are authored text:

- Idle money: “$1,200”, “$1,832”, “$54”. The $1,200 matches the alert about the emergency fund ($5,000 minus an implied $3,800 target). $1,832.50 is checking $4,832.50 minus a $3,000 buffer, displayed as $1,832. $54 is savings opportunity `s-2`. None of the three is read from those sources in the component. The checking label says “Above recommended $3,000 buffer” while the figure is the excess over that buffer.
- What-if cards: “+$17,800”, “+$24,600”, “+$8,500”, with the monthly savings written in the sentence. They do not call `calculateProjection`.
- Savings goals (vacation, laptop, investment buffer) use inline widths `65%`, `85%`, `40%` and matching dollar strings. `Take Action` on each recommendation has no handler.

`chartData` in `Growth.tsx` lines 50–54 was the start of joining the scenario series to the calculator’s contribution line. Nothing renders it.

**Why this is debt.** A constant that is the output of a formula someone did on the side is a cache with no invalidation. The moment the checking balance or the emergency-fund target changes, the card is a lie, and nothing in the build tells you. That is interest, distinct from “we have not built goals yet.” Goals that do not exist yet would be an empty state. Goals whose progress is a `width: 65%` style are a fake implementation that later code will have to rip out, including any copy that quotes $1,950 of $3,000. The unused `chartData` is the other face of the same debt: an abandoned attempt to connect the calculator to the scenario chart. It documents a relationship the UI does not keep, and it will bit-rot (the index alignment between `currentData` and `customProjection` is unspoken). Dead code that encodes a design decision is worse than no code, because the next person will either trust it or be afraid to delete it.

**Direction.** Wire these cards to the helpers from TD-02 and TD-04, or mark them in the component as sample copy so the next editor does not treat them as formulas. Delete `chartData` until a chart uses it.

## TD-09. Duplicated presentation

**Severity:** Medium **Where:** Dashboard, Savings, Header, and every page that prints money

- Budget bars are implemented twice: `Dashboard.tsx` (about lines 247–266) and `Savings.tsx` (about lines 48–79). Thresholds differ. Dashboard turns red only above 100%. Savings also turns amber above 80%.
- Alert severity colors are implemented twice: `Header.tsx` lines 49–52 and `Dashboard.tsx` lines 127–131. The same `warning / danger / success / info` mapping is copied.
- Currency has no shared formatter. Dashboard uses `Intl.NumberFormat` and can mask the value. Other pages use `` `$${n.toLocaleString(...)}` `` or `toFixed(2)`. Dashboard already prints the sign itself and then passes `Math.abs` into a formatter that would have printed the sign. A later edit can produce `$-87.32` or a double minus.

**Why this is debt.** Presentation duplication is debt when the duplicated piece carries a rule. The budget bar’s rule is “what color is over budget?” It already has two answers, so a design change to the threshold is a search problem, and shipping only one of them looks like an intentional difference between pages. The alert colors are a closed set of four meanings. A fifth type, or a contrast fix, has to be remembered in both files. Currency is the expensive one. Money formatting is a product rule (cents, sign, mask, locale). Every inline `toFixed(2)` is a place the mask toggle cannot reach, which is why TD-07 cannot be finished by lifting a single boolean. The `Math.abs` plus a manual sign is a small trap that only exists because the formatter was not shared. Shared components are how those rules stay one rule. They are not a style preference.

**Direction.** `formatMoney(amount, { masked })`, one `BudgetBar`, one alert marker. Pages stop formatting raw numbers.

## TD-10. Dates are parsed as UTC midnight

**Severity:** Medium **Where:** `src/pages/RecurringPayments.tsx` lines 31, 94, 137; `src/pages/Statements.tsx` line 69; `src/components/Header.tsx` line 58

`nextPayment` values are date-only strings (`2026-02-01`). `new Date("2026-02-01")` is UTC midnight. In US Eastern that instant is the previous evening, so `toLocaleDateString` can show January 31 for a February 1 bill. The same parse applies to any later date-only field passed through `new Date`.

Timestamps that include a time (`lastUpdated`, alert `timestamp`) are real instants and format correctly. Statement dates in the statement header are printed as the raw string, so that one spot does not shift. The app now has two date styles by accident.

`date-fns` is installed and never imported.

The recurring header says “Upcoming Payments (Next 30 Days)” and the code sorts every active bill and takes the first five (`slice(0, 5)`). There is no 30-day window. As of this snapshot those dates are January and February 2026, which are in the past relative to November 21, 2026.

**Why this is debt.** Calendar dates and instants are different types that JavaScript represents with one constructor. The codebase already uses both, with no helper to mark which is which. Every new “due on” or “statement date” will copy `new Date(someString)` from a nearby file. Half of those copies will shift a day for anyone west of UTC, and the unit of failure is a timezone on a laptop, which is hard to see in review. That is ongoing interest, not a one-time display bug. The “next 30 days” heading is the same class of problem as TD-03: the label states a rule the code does not implement. The next person who adds a sixth bill, or who tries to hide bills outside the window, has to discover that the window never existed. Leaving `date-fns` installed while hand-rolling dates tells the next editor the library is the intended fix and also that it is optional. Unused dependencies are covered in TD-11. Here the point is the missing date type.

**Direction.** Parse `YYYY-MM-DD` as a calendar date, not an instant. One date helper. Make the “next 30 days” heading match the filter, or change the heading to “Next 5 bills.”

## TD-11. Dead code and unused dependencies

**Severity:** Medium **Where:** imports and `package.json`

Unused in the current tree:

| **Item**                                                   | **Evidence**                                                                                                              |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| `BarChart`, `Bar`                                          | Imported in `src/pages/Dashboard.tsx` lines 23–24. The dashboard charts are area and pie. Credit cards has its own import |
| `TrendingUp`                                               | Imported in `src/pages/Growth.tsx` line 2. Never referenced                                                               |
| `chartData`                                                | `src/pages/Growth.tsx` lines 50–54. Never read. See TD-08                                                                 |
| `currentPage`                                              | `Sidebar` prop, declared line 19, passed from `App.tsx` line 16. The sidebar calls `useLocation()` itself                 |
| `import React`                                             | `src/main.tsx` line 1. The runtime is the automatic JSX runtime                                                           |
| `@supabase/supabase-js`                                    | Dependency. No import anywhere in `src/`                                                                                  |
| `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities` | Same                                                                                                                      |
| `framer-motion`                                            | Same                                                                                                                      |
| `canvas-confetti` and `@types/canvas-confetti`             | Same                                                                                                                      |
| `date-fns`                                                 | Same. See TD-10                                                                                                           |
| `uuid` and `@types/uuid`                                   | Same. Ids in the fixture are hand-written strings                                                                         |
| Font Awesome 6                                             | `index.html` loads it from cdnjs. Icons on screen are `lucide-react`                                                      |
| Inter                                                      | `src/index.css` names `Inter` first. No stylesheet loads that font, so the stack falls through to the system font         |

`package.json` `"name"` is `sandbox-workspace`. `README.md` is the title and one subtitle. `.gitignore` lists `.next/`, which this Vite app does not emit.

**Why this is debt.** Dead imports are cheap one by one. They are debt in aggregate because they describe a design the repo does not have, and `tsc` currently blesses them. A new contributor reads `package.json` and will build the next feature on Supabase, dnd-kit, or Framer Motion on the assumption that the app already chose them. That is a false constraint. Ripping the wrong library out later, after a feature has been written against it, costs more than deleting it now. The Font Awesome stylesheet is the one that has a runtime cost today: an extra request to a third party on every page load, for icons the app does not render. The unused `currentPage` prop is a worse kind of dead code, because `App` still computes `useLocation()` to feed it. It looks like the sidebar is a controlled component. It is not. The next routing change will pass a new value and wonder why the highlight ignores it. `noUnusedLocals` is off, so none of this fails CI. The check is the thing that stops the pile from growing. The package name and the Next.js ignore entry are the same signal at the repo root: this tree was copied from a sandbox template, and template residue will keep confusing tooling and docs.

**Direction.** Delete unused imports and unused packages in one pass, then turn on `noUnusedLocals` and `noUnusedParameters`. If the next milestone is still client-only, Supabase should not sit in the dependency list as a hint. Add it back when a module imports it.

## TD-12. Global CSS transitions every element

**Severity:** Medium **Where:** `src/index.css` lines 33–37

* {

transition-property: background-color, border-color, color, fill, stroke;

transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);

transition-duration: 150ms;

}

This applies to chart SVG, table cells, and text. Recharts updates `fill` and `stroke` on hover and on data change, so those updates animate. There is no `prefers-reduced-motion` override. Several buttons also set Tailwind `transition-colors`, stacked on this rule.

**Why this is debt.** A universal transition is a shortcut for “make the UI feel smooth” that taxes every future component. Charts, skeleton loaders, and theme switches will all inherit a 150ms delay on color, and the cause will not be in the component file. That is the expensive part: the behavior is invisible at the call site. Someone will “fix” a sticky hover on a chart by adding more CSS, on top of a rule they did not know was global. Users who need reduced motion have no opt-out, and adding one later means auditing every animation that was accidentally opted in by `*`. Scoped transitions are local and reviewable. This rule is not.

**Direction.** Remove the universal rule. Keep transitions on the specific controls that need them.

## TD-13. Routing has no unmatched state

**Severity:** Low **Where:** `src/App.tsx` lines 37–40, `src/components/Sidebar.tsx` lines 33 and 47–49

`path="/*"` renders `DashboardLayout` for every non-landing URL. Nested `<Routes>` only match the six known paths. `/settings`, a typo, or a removed route renders the sidebar and header with an empty `<main>`.

The mobile sidebar flag is named `collapsed`. `collapsed === false` hides the drawer on small screens (`-translate-x-full`). `collapsed === true` shows it. The button icons happen to match what the user sees. The name describes the opposite state.

The drawer does not close when a nav link is chosen, and there is no backdrop.

**Why this is debt.** An empty main is a missing page, and it is debt because the catch-all will silently absorb every route someone adds and then misspells. A new page that fails to match looks like a blank dashboard, so the author debugs the layout instead of the route table. The inverted flag is pure interest on the next edit. Any condition written as `if (collapsed)` will do the opposite of what the author meant, and the bug will show up only on a narrow viewport. Renaming it now is cheap. Renaming it after more conditions depend on it is a behavior change. The drawer that stays open is a product gap on mobile. It is listed here because the state machine is already the wrong shape (one boolean, inverted name, no “close on navigate”), and every mobile fix will be written against that shape.

**Direction.** An explicit unmatched route inside the layout that says the page does not exist. Rename the flag to `mobileOpen`. Close it when the path changes.

## TD-14. Types, fixtures, and pages are one layer

**Severity:** Medium **Where:** `src/data/mockData.ts`, every file in `src/pages/`

`Account`, `Transaction`, `RecurringPayment`, `BankStatement`, and `Alert` are exported from the same module as the sample arrays. Pages import the arrays and compute immediately. There is no selector module and no test seam. The helpers from TD-02 through TD-06 have nowhere to live except inside a page, which is how they got copied.

`BankStatement` stores a `Transaction[]` rather than an `accountId`. That copy is how TD-06 happened.

Account ids (`acc-1` … `acc-7`) are repeated as string literals in page components. `CreditCards` filters `accountId === 'acc-5'`. The fixture filters repeat the same ids.

**Why this is debt.** Putting types next to sample data is comfortable in a demo and expensive the moment a second data source exists. Every page has already taken a dependency on the fixture module. A future API client, a CSV import, or a test fixture has to either impersonate `mockData.ts` or edit every page. Stringly-typed account ids make that migration a search-and-replace over JSX. The statement type that embeds transactions is the structural cause of TD-06, not a separate bug: the model allows a statement to disagree with the ledger, so it does. Separating types, pure functions, and fixtures is what makes the money tests in the direction below possible. Without that split, the only way to lock the $82,906.83 result is to render React, which is why the wrong numbers have survived.

**Direction.**

- `src/domain/types.ts` for the interfaces.
- `src/domain/money.ts` for net worth, monthly recurring, utilization, and grouping.
- `src/data/mockData.ts` for arrays only, satisfying those types.
- Pages import selectors.

Add tests for the money helpers before moving the JSX. The cases are already known:

- Net worth is $82,906.83 for the current accounts.
- Raw recurring sum is $2,635.94. Normalized monthly recurring is $3,135.94.
- Card utilization is 1245.67 / 3000.
- The checking statement does not contain `acc-5`.

## TD-15. No safety net around the build

**Severity:** Medium **Where:** `package.json` scripts, `tsconfig.json`, repo root, `index.html`

Scripts are `dev`, `build`, and `typecheck`. There is no ESLint, Prettier, test runner, or CI config. `strict` is on. `noUnusedLocals` is off, which is why TD-11 typechecks.

`index.html` sets `<html lang="zh-CN">`. Every string in the app is English.

The same file contains a pre-React theme snippet and a `window.parent.postMessage` error reporter aimed at a sandbox host. The React screens hardcode light Tailwind colors, so the theme message does not theme the product. Those scripts are host glue.

**Why this is debt.** The missing test and lint setup is the reason the rest of this page can exist unnoticed. TD-02 through TD-06 are all green under `tsc --noEmit`. A typechecker checks shapes. The failures here are disagreements between two correct shapes (a `number` and a string of a different number). Only a test, a fixture assertion, or a reviewer who adds the column by hand will catch them. Leaving that net unbuilt means every item above starts accruing interest again the week after it is fixed. `lang="zh-CN"` is a one-line defect with a debt tail: assistive tech and translation tooling will treat the document as Chinese, and any future i18n setup will inherit the wrong root language. The sandbox scripts in `index.html` are debt if product code starts depending on them. They are an external contract with a host page (theme messages, error forwarding). Building the app’s theme or error reporting on that contract ties BankVision to the sandbox. Keep them isolated, and replace them with app-owned behavior when the app needs a theme or an error reporter.

**Direction.** ESLint with unused-import failures, one test file for `money.ts`, and `lang="en"` on the document. Add CI when the test script exists. A README that lists `npm install` and `npm run dev` is enough until an architecture page exists.

## Suggested payoff order

1. **TD-01**, so the dev server loads.
2. **TD-14**, just far enough to create `money.ts` and the types. No visual rewrite.
3. **TD-02, TD-03, TD-04, TD-05, TD-06**, by switching the existing JSX to those helpers. Headline numbers then match.
4. **TD-07**, so pause, hide-balance, and the calculator stop being page-private.
5. **TD-08**, once the helpers exist. Wire the cards, or label them as sample copy.
6. **TD-09, TD-10, TD-11, TD-12**, as the cleanup pass. Enable `noUnusedLocals` at the end of TD-11, not before, or the branch stays red the whole time.
7. **TD-13 and TD-15**, alongside that cleanup.

The order follows the interest. TD-01 blocks everything else. TD-14 is the seam that makes the money fixes testable. The money items are next because they are already lying. State sharing comes after there is a single formula to share. Cleanup comes last so the lint rule ratifies an already-clean tree.

## What is not debt

Keep these. Later work should feed them, not replace them.

- Account types: `checking | savings | investment | credit | crypto`.
- Transactions with a signed `amount` and a `category`.
- Recurring frequency: `weekly | biweekly | monthly | yearly`, plus `isActive` and `nextPayment`.
- The six routes and the landing page.
- The dashboard order: net worth, alerts, history, accounts, budgets, transactions.
- The growth calculator’s compound loop (`calculateProjection`). It is the one projection that actually runs. Point it at the shared principal and use it for the main chart.

Missing Plaid, login, editable accounts, and a database are scope, not debt. They become debt only if they are bolted on while TD-02 through TD-07 are still true, because each new source would then be copied into every page the same way the fixture is today.
