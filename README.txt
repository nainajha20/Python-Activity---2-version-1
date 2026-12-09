TRIPSPLIT — ADVANCED EDITION
Problem 7: Shared Trip Cost Splitter

RUN THE WEBSITE
1. Extract TripSplit-Advanced.zip.
2. Open TripSplit-Advanced/index.html in a regular modern browser (Chrome, Edge, Firefox, Safari, Brave or Opera) with JavaScript enabled. Do not use a ZIP viewer or restricted file preview.
3. Click Load sample trip to explore the existing equal-split example, or register your own participants. No internet, server, API key or installation is required. All application code is in index.html.

ADD AN EXPENSE
Click + Add expense in the header or Expenses section. Enter the expense ID, description, amount, category, date and payer. Check only the beneficiaries. Select Equal shares, Unequal shares — weights, or Unequal shares — percentages. Enter each selected beneficiary's weight or percentage if applicable. Review the live exact share preview, then press the large green + Add expense button. Edit or delete records from the Expenses list. The payer need not be a beneficiary; zero expense is accepted. Duplicate expense IDs, empty beneficiaries and negative amounts are rejected.

EXAMPLE: Register three participants. Enter a ₹100.01 expense with the three beneficiaries selected. Equal shares allocate ₹33.34, ₹33.34, ₹33.33 (by registration ID). Weights 2, 1, 1 allocate ₹50.01, ₹25.00, ₹25.00. Percentages 50, 30, 20 allocate ₹50.01, ₹30.00, ₹20.00. Each method reconciles to ₹100.01. Selected weights must be positive (up to 1,000,000), selected percentages positive and totaling exactly 100.00%; both accept up to two decimal places. Exclude a person to give them zero responsibility. Amounts and the total trip are limited to ₹1 billion for exact currency display.

ROUNDING RULE
All amounts are integer paise. Split calculations use exact integer arithmetic (BigInt) for intermediate products. Floor each proportional share to whole paise; give any remaining paise one at a time in descending order of fractional remainder. Break ties using ascending numeric participant ID. All displayed currency amounts use two decimals. The sum of beneficiary shares always equals the original amount, even for one paisa or zero expenses.

SETTLEMENT ALGORITHM
Net balance = paid minus allocated shares. Repeatedly choose the largest remaining debtor and creditor and transfer the smaller absolute balance. Re-sort after each transfer; ties use ascending participant ID. Each transfer clears at least one nonzero balance. For n nonzero balances, the result contains at most n-1 transfers (zero transfers if there are no outstanding balances). This is a greedy heuristic, not a proof of the globally minimum transaction count. Marking a transfer paid is a tracking action only. Changing records clears paid marks after confirmation; reconcile money already transferred before changing the plan.

REPORTS AND DATA
Use CSV to download a report including actual shares, split methods, weights/percentages, rounding rule, balances and transfers. PDF summary opens a printable report; use Print / Save PDF to save the file. A copyable CSV fallback is provided if downloads are restricted. Browser storage is local; older equal-split records are interpreted as equal when accessible under the same origin. If the revised settlement plan cannot match existing paid marks, a warning is shown and marks are cleared in the session. Data may not migrate across different HTML paths or browsers. Export important information first. If browser storage is unavailable, the app works for the current session only.

TESTING
- node test_logic.cjs: 26 checks, including 500 generated equal-split scenarios and 1,000 generated mixed-method scenarios. All passed.
- TRIPSPLIT_EMBEDDED=1 python test_app.py: 67 checks passed with Chromium and Playwright. Tests actual form interactions, edit/delete/reset, invalid entries, live previews, exports, 320px viewport and no uncaught JavaScript errors.
- Normal local HTTP navigation was attempted but blocked by the environment (ERR_BLOCKED_BY_ADMINISTRATOR). Embedded Chromium was used instead. Actual CSV download and PDF rendering were tested; real localStorage persistence after reload and the native print dialog were not verified. Firefox and Safari were not independently tested. Modern JavaScript (including BigInt) is required; obsolete browsers such as Internet Explorer are unsupported.
- See test-results.txt and browser-test-results.txt for detailed results. To run the normal browser integration test yourself, install Python Playwright and Chromium, set CHROMIUM_PATH if necessary, then run python test_app.py.
