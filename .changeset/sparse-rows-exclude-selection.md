---
'@tanstack/table-core': patch
---

Skip placeholder rows of `sparseRowsFeature` in the `'exclude'` row selection mode: the selected row models and `table.getSelectedRowIds()` contain loaded rows only, and placeholder rows no longer keep the table in `'exclude'` mode when every row is deselected.
