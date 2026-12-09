# The Raccolta (1910): 73 prayers transcribed from the scan

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762073.svg)](https://doi.org/10.5281/zenodo.24762073)

73 of the best-known prayers of *The Raccolta, or Collection of Indulgenced Prayers and Good Works*, the Church's official collection of indulgenced prayers, in the authorized English translation by Ambrose St John. A rough, unchecked OCR draft of all 446 entries is included as material for proofreading.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 11,182 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own parts. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with other editions and translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** Wikisource has the same scan set up for proofreading ([Index:Theraccoltaorcol00unknuoft.djvu](https://en.wikisource.org/wiki/Index:Theraccoltaorcol00unknuoft.djvu)). In November 2026, 6 of its 458 pages were proofread. No other corrected text of this edition was found.

## Source

- **Edition:** *The Raccolta, or Collection of Indulgenced Prayers and Good Works*, authorized English translation by Ambrose St John (London: Burns & Oates, 1910). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/theraccoltaorcol00unknuoft

## Files

| File | What |
|---|---|
| `prayers.json` | The 73 prayers: `number` (the entry number in the book), `section`, `title` and `text` (a list of paragraphs) |
| `prayers.txt` | The same, as plain text |
| `ocr-draft/raccolta-ocr.json` | **Unchecked** OCR draft of all 446 entries |
| `ocr-draft/build.py` | The script that made the draft |

## Method

**The 73 prayers** were transcribed with machine assistance from the scanned page images, then compared with the Internet Archive's OCR of the same scan.

**The OCR draft** (`ocr-draft/`) was made by a script from the Internet Archive's OCR, which records where each word sits on the page. The script uses those positions to separate the Latin and English that the book prints side by side, splits the text into numbered entries, and repairs common OCR errors. `ocr-draft/build.py` is that script, kept as a record of the method.

## Conventions

- A line written `_like this_` is a rubric (an instruction), printed in italics in the book.
- ℣ and ℟ are the book's versicle and response signs, and ✠ its sign of the cross.
- Spelling, capitals and punctuation are the book's.

## Known limits

- The 73 prayers have not yet been proofread a second time, against the scan, by a person.
- The indulgences the book gives after each prayer are left out of the 73, because the Church revised them in 1968 (*Enchiridion of Indulgences*). They are in the OCR draft.
- Page numbers are not yet recorded for the 73 prayers.
- The OCR draft has many errors: entry 1 reads "LorpGopof Hosts" for "Lord God of Hosts", and some entries have lost their headings or run into the next. It is material for proofreading, not a text to quote.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762073](https://doi.org/10.5281/zenodo.24762073), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762074](https://doi.org/10.5281/zenodo.24762074)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
