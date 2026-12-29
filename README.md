# MeterSeam

Catch missing machine shifts, broken hour-meter continuity and fuel issued against zero running hours.

**मशीन की रीडिंग और डीज़ल जाँचें।**

[Download ZIP](https://github.com/rahulsharma7700/MeterSeam/archive/refs/heads/main.zip) · [Example input](example.csv) · [MIT license](LICENSE)

## Run offline

1. Extract the ZIP and open **index.html** in a recent browser. The built-in example runs immediately.
2. Keep the column names and order. Paste a table from a spreadsheet or open a UTF-8 CSV or TSV file.
3. Select **Analyze rows**. Review the highlighted results and export CSV or JSON.

हिन्दी में उपयोग करने के लिए ZIP निकालें और index.html खोलें। उदाहरण के अनुसार अपना डेटा डालें। Analyze rows दबाएँ और रिपोर्ट डाउनलोड करें।

## Input and assumptions

One row per machine per calendar day. Enter decimal opening and closing hours and litres issued. A missing day may be a holiday. Issued fuel is not measured consumption. A daily meter increase above 24 is flagged.

```csv
machine,day,opening,closing,litres
EX01,2026-04-03,109,109,15
EX01,2026-04-01,100,108,48
DG02,2026-04-01,210,207,0
```

The example produces 3 results, with 2 marked for review. Expected statuses in order are **OK**, **missing day + meter mismatch + idle fuel**, **check hours**.

## Limits and privacy

- Runs locally without packages, analytics, remote APIs or sign-up. Reloading resets the example. Use synthetic identifiers for sensitive data.
- Up to 5,000 records and 1 MB per file. No blank fields. Leading and trailing whitespace is trimmed. Use decimal points without thousands separators. The preview shows up to 300 results. Exports include all results.
- CSV export prefixes text beginning with common spreadsheet formula characters with an apostrophe. Use JSON for exact string values. Review externally supplied files before opening them in spreadsheet software.
- Results depend on the supplied records and rules above. Investigate flags before taking action. This tool never modifies your source file.

## Test or contribute

Run `node --test test.mjs` with Node.js 22 or newer. Tests exercise the engine inside index.html and simulate the page controls with a minimal DOM. For changes, add a synthetic edge case and explain the expected result. Keep private business data out of issues and pull requests.

MIT licensed for personal and commercial use. Keep the copyright and license notice when redistributing.
