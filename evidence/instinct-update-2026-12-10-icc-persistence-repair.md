# ICC command persistence follow-up — 2026-12-10
Owner-relayed report; exact send time unspecified. No independent execution by ChatGPT.
- Persistence built using existing single-writer architecture.
- Recording same command twice returned same command ID, no second row. Second start and start after completion rejected. Failure path produced reason.
- Previous 02:27 command not reexecuted or backfilled.
- Fresh owner dashboard journey remains required: submit new harmless read-only command, verify stored ID, status and actual result after reopening, replay activation and verify one execution.
- UI has no separate submission timestamp or failure reason columns; failure reason appears within result. Submission timestamp persistence itself not demonstrated. Instinct requests approval before design changes. Reviewer recommends no new columns before core acceptance; underlying data requirements unchanged. No permission expansion, IEE change or new stage.
Stage 0 remains OPEN; no new IEE test results.