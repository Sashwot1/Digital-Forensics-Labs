# Lab 04: Recovering a File's Creation Time From a Deleted Record

**Tool:** HxD Hex Editor 2.5.0.0 (x86-64)
**Skills:** reading a file record at byte level, decoding Windows FILETIME values, unallocated space

> Scenario and data fragment from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Hands-On Project 6-1. The data fragment is not included.

## Objective

A data fragment was recovered from unallocated disk space. It appeared to contain a record for a file named `rebel.txt`. The goal was to find when that file was created.

## What I did

I configured HxD's Data inspector to show only the most common data types (Binary, the Int and UInt types from 8 to 64 bits, FILETIME and GUID), so the useful interpretations were easier to read. Then I opened the fragment, moved to the timestamp bytes in the record, and read them with the Data inspector. I recorded the result in the examiner spreadsheet.

## Findings

- The fragment contained the file name `rebel.txt` and its timestamps.
- The 8 bytes at offset **0x28**, read as a FILETIME, decoded to **2/18/2023 7:26:36 PM**, the creation date and time of `rebel.txt`.
- The file's text was still in the fragment: a quote from Thomas Paine, *"Government, even in its best state, is but a necessary evil..."*

## What I learned

This project showed me what a file record looks like at the byte level. The fragment came from unallocated space, which means the file had been deleted, but the record was still readable. I could see the file name, the timestamps, and even the text the file held. That made me realize how much information a deleted file can leave behind.

I also learned that raw hex does not tell you anything by itself. The bytes at offset 0x28 looked like random values until the Data inspector read them as a FILETIME and turned them into a date. Timestamps help an examiner understand when a file was created and build a timeline of what happened on a system. A timestamp alone may not be enough for a final legal judgement, but it helps build the evidence for a case.

## Screenshot

![FILETIME decoded in HxD Data inspector](screenshots/01-filetime-decoded.png)

*Offset 0x28 selected; the Data inspector shows FILETIME = 2/18/2023 7:26:36 PM.*
