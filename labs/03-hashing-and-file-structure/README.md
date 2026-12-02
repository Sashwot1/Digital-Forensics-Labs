# Lab 03: Hashing and Comparing Documents That Look Identical

**Tools:** HxD Hex Editor, Windows Command Prompt (`fc`, `findstr`), Microsoft Word
**Skills:** MD5 hashing, comparing file structure, command-line text comparison, examiner notes

> Scenario and sample files from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Hands-On Projects 5-1 and 5-4. The sample files are not included.

## Objective

Hash files with HxD, then compare two documents that look the same when opened, to find out whether they really are the same and whether anything is hidden in them.

## What I did

- Used HxD's checksum feature to generate the MD5 hash of a PDF file (`4FC433945428AFDC8ADC34918456F6F9`).
- Opened two versions of the same document in HxD, generated their hashes, and compared their internal structure with the Data comparison feature.
- Used the Command Prompt to move to the working folder and ran `fc` to compare the text versions of the documents and `findstr` to pull out just the lines that mattered. I saved the output of both commands to text files.
- Recorded every command, step and result in an examiner notes spreadsheet so another examiner could repeat it.

At first, typing commands to move between directories felt less comfortable than working with files the normal way, and one of my first commands failed because I typed the path without `cd`. That is in the screenshot too.

## Findings

The two documents looked identical when opened, but their hash values were different, and the comparison showed differences in their internal structure. Using the command line, I was able to separate the text that carried hidden messages from the normal-looking content of the file.

## What I learned

Two documents may look exactly the same but still have different internal structures and different hash values. The slightest change in the metadata or file structure changes the hash, even when the visible content stays the same. That is why a hash is used to prove a file has not changed, and why "it looks the same" is never enough.

I also learned that the command line is an important tool in a forensic examination. When there are a large number of differences between files, or when hidden text needs to be extracted from a normal-looking file, the right CLI commands can do it much faster than reading through the files manually.

## Screenshots

| | |
|---|---|
| ![Hash and compare in HxD](screenshots/01-hash-and-compare.png) | ![Command prompt](screenshots/02-cli-commands.png) |
| MD5 hash and data comparison setup in HxD | `fc` and `findstr` commands (username redacted) |
