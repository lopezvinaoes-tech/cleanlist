# CleanList

**Live demo:** https://lopezvinaoes-tech.github.io/cleanlist/

CleanList removes from a list the rows that appear in another text: an error report, a list of unsubscribed emails, rejected references… You load your main list, paste (or load) what has to be removed, review the matches and download a clean copy. The original file is never modified.

Available in **English, Spanish and German**, with light and dark mode.

## Why I built it

At my job as a hotel receptionist I had to clean guest files by hand every time an online system rejected some records. I automated that task, and CleanList is a general, rewritten-from-scratch version of the same idea that works for any kind of list.

## Features

- **Main list formats:** Excel (`.xlsx`), CSV, TSV, TXT and Word (`.docx`)
- **What to remove:** paste free text, load a file, or both
- **Two-step matching**
  - *Exact:* the value appears in the text (case, accents and extra spaces are ignored). Uses a `Map` index for direct lookups.
  - *Similar:* catches typos using Levenshtein distance. Matches at **90 % or more** are marked for removal; between 85 % and 90 % they are shown but kept by default, so a person decides.
- **Review before deleting:** remove or keep each row, search the results, bulk actions
- **Keeps the original format:** Excel → Excel, Word → Word (formatting kept), CSV/TXT → same lines untouched
- **100 % local and private:** everything runs in the browser. A Content Security Policy blocks any network connection, so no data ever leaves the computer.

## Try it

Open the live demo and click **"Try an example"**. You will see one exact match, one similar match at 94 % (removed) and one at 88 % (kept for review).

## Tech

- HTML, CSS and JavaScript, in a single file with no build step and no server
- [ExcelJS](https://github.com/exceljs/exceljs) to read and write Excel files
- [JSZip](https://github.com/Stuk/jszip) to open and save Word (`.docx`) files

The code is commented in Spanish, section by section.

## Limitations

- PDF and old `.doc` / `.xls` files are not supported
- For Excel, only the first sheet is processed and formatting is not kept
- In a Word file with several tables, only the longest one is used

## Author

Built by **lopezvinaoes-tech**, DAM/DAW student, with AI assistance.
