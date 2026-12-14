# n8n Workflow Templates by Roem

Practical, importable n8n templates for spreadsheet processing, invoice follow-up
and reporting automation. Each template runs on synthetic sample data out of the
box — import the JSON, run it, see the output, then swap in your own rows.

## Templates

| Template | What it does | File |
|---|---|---|
| Invoice payment chasing | Finds unpaid invoices, sorts them into gentle / formal / final stages by days overdue, and drafts a ready-to-review reminder for each. Nothing is sent automatically. | [`workflows/invoice-payment-chasing.json`](workflows/invoice-payment-chasing.json) |
| Spreadsheet reconciliation | Compares two exports (e.g. accounting vs supplier statement) by reference and classifies every row: matched, amount-mismatch, only-in-a, only-in-b — with source-row traceability. | [`workflows/spreadsheet-reconciliation.json`](workflows/spreadsheet-reconciliation.json) |
| Data cleaning pipeline | Dedupes and normalizes emails/amounts and flags invalid rows as exceptions instead of silently deleting them. | [`workflows/data-cleaning-pipeline.json`](workflows/data-cleaning-pipeline.json) |

Sample inputs are in [`samples/`](samples/). Design notes: never silently delete
a row, never invent a value, keep the source row on every exception.

## Import

In n8n: **Workflows → Add workflow → ⋯ → Import from File**, pick a JSON from
`workflows/`, then **Execute workflow**. Replace the sample arrays in the Code
node with rows from a Spreadsheet File, Google Sheets, or HTTP node for real use.

## 中文说明

三个可直接导入 n8n 的模板：发票催收（按逾期天数分三档生成催款草稿，不自动发送）、
双表对账（匹配/金额不符/单边缺失，异常保留源行号）、数据清洗（去重、标准化、
异常标记不删行）。导入后先用内置合成数据跑通，再换成自己的表格数据。

## License

MIT — see [LICENSE](LICENSE).
