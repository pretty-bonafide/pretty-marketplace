# Reports

Build a sales or revenue report by exporting the data and computing it with code. Don't page through list or read operations and add up rows.

1. **Export.** Find the export with `capability_search` in the user's terms ("sales by channel for November", "revenue totals for Q3"): `agent.orders.order.export` for sales by product, channel, tender, brand or SKU; `agent.reports.income.export` for revenue totals over a period; `agent.reports.accounting.export` for the transaction register or payout statement. An export is a write, so it runs as preflight, then execute.
2. **Download.** Follow the job with `agent.exports.job.get` until it finishes, request a link with `agent.exports.file.getDownloadLink`, and download the file from the `downloadUrl` it returns before computing anything.
3. **Compute with a script**, never with mental math.
4. **Treat refunds, discounts, tax, shipping and tips explicitly.** Decide whether each is in or out of each total, and say which.
5. **State the method:** the export, the date range, the filters and the formulas.
6. **Compare** headline totals with the admin's own report figures when they're available, and say plainly when they differ.
