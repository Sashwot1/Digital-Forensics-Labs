# Lab 01: Autopsy Case Triage (Four Short Cases)

**Tool:** Autopsy 4.23.1
**Skills:** creating a case, adding a disk image, browsing by file type, keyword search, tagging, exporting files, generating reports, writing findings memos

> The scenarios and evidence images come from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Module 1 hands-on projects. The evidence files are not included in this repo. All names in the scenarios are fictional.

## Objective

Use Autopsy on four small USB drive images. Each case had a different goal: find relevant files, search for a keyword, find photos from a date range, and export only the allocated files. Then report the findings the way an examiner would report them to a legal or HR department.

## Case A: USB drive from a suspicious death scene

**What I did:** I created a new case in Autopsy, added the USB image as a data source, and went through File Views > File Types > By Extension > Documents.

**Findings:** Two allocated files were on the drive:
- `suicide1.txt`, a plain text file. Its text was a short note signed "Sylvia" asking for help.
- `Sylvias Assets.xls`, an Excel file listing stocks, bonds, real estate, annuities, savings and life insurance, with a total of $2,796,000.

One detail I noticed: the name is spelled "Sylvia" in the note but "Silvia" inside the spreadsheet. I reported this as an observation only, because a spelling difference alone does not tell who created the files.

## Case B: Keyword search for "confidential"

**What I did:** I ran a keyword search for "confidential" on a former employee's USB drive image and generated an Excel report of the hits.

**Findings:** The search returned 18 file instances representing 9 different filenames (eight `.msg` email files and one `.ods` spreadsheet). Every file was found in two places: the root directory and a `Lab Reports` folder.

In the memo to the legal department, I stated that the drive contains files with the keyword "confidential", but this alone does not show how the files were obtained or prove that industrial espionage happened.

## Case C: Boat photographs within a date range

**What I did:** An HR complaint said a former employee took photos of boats and boat parts. I reviewed the image files and their metadata, tagged the boat-related photos from the October 2022 review period as **Follow Up**, and generated an HTML report limited to the tagged items. I also exported the case summary, tagged files and tagged images as PDFs.

**Findings:** Five photographs showed boats or boat parts, and their metadata placed them in the October 2022 period. I recommended that the legal department review them, and noted that a final decision should only be made after further investigation.

## Case D: Exporting only allocated files

**What I did:** I reviewed the images and Office documents on the drive, identified which ones were allocated (not deleted), and exported only those to the case's `Export` folder.

**Findings:** There were 4 images and 9 Office documents, and only 6 files in total were allocated:

| # | File | Type |
|---|------|------|
| 1 | Translation (Magna Carta) | Word document (.doc) |
| 2 | The United States Constitution | Word document (.doc) |
| 3 | The Declaration of Independence | Word document (.doc) |
| 4 | New World Order commentary | Word document (.doc) |
| 5 | Gettysburg Address page | JPEG image |
| 6 | Lincoln Tomb monument | JPEG image |

## What I learned

- Autopsy's File Types view is a fast way to see what kind of data is on a drive before going deeper.
- Keyword search finds every copy of a file, so the same file in two folders shows up twice. The count of hits is not the same as the count of unique files.
- Tagging and report generation turn a list of files into something another person (legal, HR) can review.
- The **Flags (Meta)** column shows whether a file is allocated or unallocated, which matters when a request asks only for active files.
- In a memo, my job is to report what the evidence shows, not to decide what happened.

## Screenshots

| | |
|---|---|
| ![Plain text file found](screenshots/01-plain-text-file.png) | ![Keyword search report](screenshots/02-keyword-search.png) |
| Case A: the text file under File Types | Case B: keyword search results and Excel report |
| ![Tagged images](screenshots/03-tagged-images.png) | ![Allocated files export](screenshots/04-allocated-export.png) |
| Case C: photos tagged as Follow Up | Case D: exporting allocated files |
