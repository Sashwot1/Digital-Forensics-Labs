# Lab 02: Finding Hidden Differences Between Two Files (HxD)

**Tools:** HxD Hex Editor, Microsoft Excel
**Skills:** byte-level comparison, reading hex and ASCII, using the Data inspector, recording offsets

> Scenario and sample files from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Hands-On Project 5-2. The sample files are not included.

## Objective

Compare two text files that look the same and find every place where they differ at the byte level.

## What I did

I opened both files in HxD and used the Data comparison feature with the windows tiled horizontally, so the two files were shown one above the other. Both files contained the Preamble of the US Constitution, starting with "We the People of the United States". I used **Next difference** to jump to each change one by one, checked the value of each byte in the Data inspector, and recorded every offset and value in a comparison spreadsheet.

## Findings

| Offset (hex) | File 1 | File 2 |
|---|---|---|
| 22, 49, 5C, 79, 99, B6, FA | `2C` (comma) | `3B` (semicolon) |
| 146 | `00` | `2E` (period) |

So there were eight differences: seven commas changed to semicolons, and a period added at the end of the second file.

## What I learned

Two files can look almost the same when they are read normally, but still be different at the byte level. Commas changed to semicolons and one extra period are very easy to miss when just reading the text. In HxD, each change showed up as a single byte with a different hex value, and the Data inspector confirmed the value of the selected byte.

I also understood why recording the exact offset of each difference is important in a forensic examination. It shows exactly where the files are different and lets another examiner go to the same location and verify the result.

## Screenshots

| | |
|---|---|
| ![First difference at offset 22](screenshots/01-first-difference.png) | ![Last difference at offset 146](screenshots/02-last-difference.png) |
| First difference at offset 0x22: comma (2C) vs semicolon (3B) | Last difference at offset 0x146: 00 vs period (2E) |
