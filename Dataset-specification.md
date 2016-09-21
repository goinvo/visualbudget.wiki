Visual Budget Data Definition Specification

Visual Budget 2.0 (VB2) is a tool for visualizing budget data. In order to be properly parsed and displayed by VB2, the data must conform to this specification.

File format.

Each dataset is a two-dimensional table, i.e. a spreadsheet. Natively, VB2 deals with spreadsheets serialized in JavaScript Object Notation (JSON) as described below; however, VB2 will include tools for automatic validation and conversion of CSV, XLS(X), and XML (as exported, for example, by Microsoft Excel) to JSON. VB2 will also accept JSON in the format used by Visual Budget 1.0.

During intake, the datasets are normalized (e.g. stripped of extra whitespace) and validated (e.g. having duplicate records flagged), with appropriate error messages or warnings and suggested corrective action.

Standard datasets.

The standard datasets are revenues, expenses, funds, and debt & liabilities.

Spreadsheet structure.

A standard dataset conforms to the following structure. The terminology is explained below. For examples of standard datasets, see the reference implementation.

| LEVEL1 | LEVEL2 |  …  | LEVEL\<N\> | \<TIMEPOINT\> |  …  | \<TIMEPOINT\> | \<METADATA\> |  …  | \<METADATA\> |
|:------:|:------:|:---:|:----------:|:-------------:|:---:|:-------------:|:------------:|:---:|:------------:|
| \<level\> | \<level\> | … | \<level\> | \<value\> | … | \<value\> | \<string\> | … | \<string\> |
| \<level\> | \<level\> | … | \<level\> | \<value\> | … | \<value\> | \<string\> | … | \<string\> |
| … | … | … | … | … | … | … | … | … | … |
