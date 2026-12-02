# Digital Forensics Labs

**Sashwot Dhital** · MS Cybersecurity, Webster University

Hands-on digital forensics work using Autopsy, FTK Imager, HxD and Wireshark. These labs show how I examine disk images, read data at the byte level, recover information from deleted and cloud-synced files, and document every step so another examiner can repeat it.

![Decoding a FILETIME from a deleted file record in HxD](labs/04-filetime-from-deleted-record/screenshots/01-filetime-decoded.png)
*Recovering a deleted file's creation time from raw hex in HxD (Lab 04)*

## Highlights

- **Recovered a deleted file's creation time from raw hex.** A fragment from unallocated space still held the file name, timestamps and text. I decoded 8 bytes at offset 0x28 as a Windows FILETIME: 2/18/2023 7:26:36 PM. → [Lab 04](labs/04-filetime-from-deleted-record/)
- **Found 8 hidden byte-level changes between two "identical" files.** Seven commas had been swapped for semicolons and one period added, all invisible when reading normally. I recorded each offset so the result can be verified. → [Lab 02](labs/02-hex-byte-comparison/)
- **Showed why "it looks the same" is never enough.** Two documents that opened identically had different MD5 hashes, and I used `fc` and `findstr` to pull out hidden text. → [Lab 03](labs/03-hashing-and-file-structure/)
- **Linked a computer user to cloud accounts without cloud access.** From a disk image, I recovered 23 images inside a Dropbox sync folder and found the Google Drive account, sync folder and version in a local `sync_log.log`. → [Lab 06](labs/06-cloud-artifacts-dropbox-google-drive/)
- **Examined a tablet's SD card.** I tied two photos to a Samsung SM-T560NU through EXIF data, recovered an unallocated video by file carving, and produced a tagged Excel report. → [Lab 07](labs/07-mobile-sd-card-exam/)
- **Triaged four USB drive cases in Autopsy.** The cases covered keyword search (18 hits across 9 unique files), date-range photo review, exporting only allocated files, and writing findings memos for legal and HR. → [Lab 01](labs/01-autopsy-case-triage/)
- **Read packets layer by layer in Wireshark.** I matched Ethernet, IP and TCP/UDP fields to their bytes and found readable plain-text traffic in unencrypted captures. → [Lab 05](labs/05-wireshark-packet-layers/)

![Examining a tablet SD card image in Autopsy](labs/07-mobile-sd-card-exam/screenshots/01-images.png)
*Camera images found on a tablet's SD card image in Autopsy (Lab 07)*

## Writing

- **[What went wrong: digital evidence lessons from two murder trials](writing/forensic-mistakes-in-court.md).** This piece looks at how untrained phone handling wiped evidence, how one tool reported 84 website visits when there was only 1, and how a timeline review would have caught an overlooked search.
- **[Physical, logical or sparse? Choosing how to acquire a 2 TB drive](writing/choosing-an-acquisition-method.md).** This piece explains why I would take a full physical image with a write blocker and hash verification when no files have been named.

## Skills and tools

| Area | What I've done |
|---|---|
| Disk image analysis | Autopsy, FTK Imager, E01/raw images, ingest modules, tagging, reports |
| Hex-level analysis | HxD, byte comparison, Data inspector, FILETIME decoding |
| Evidence integrity | MD5 hashing, comparing file structure, examiner notes for repeatability |
| Artifacts | Deleted records, unallocated space, file carving, EXIF, Dropbox and Google Drive |
| Network | Wireshark, PCAP analysis, protocol layers |
| Command line | Windows CMD: `fc`, `findstr`, saving output for documentation |
| Reporting | Findings memos, case reports, observation without conclusions |

## How I worked

For every lab I kept an examiner notes spreadsheet that recorded the tool, its version, each step and when I did it, so another examiner could repeat the work and get the same result. My write-ups report what the evidence shows, not conclusions about guilt or intent.

## About this repo

These labs were completed as graduate coursework in cybersecurity forensics at Webster University (Fall 2026) and rewritten for this portfolio. The write-ups and screenshots are my own work.

The lab scenarios and evidence files come from Nelson, B., Phillips, A., & Steuart, C. (2025). *Guide to Computer Forensics and Investigations* (7th ed.). Cengage. The evidence images, course materials and assignment instructions are **not** included. All people and companies in the scenarios are fictional. The Wireshark sample captures are publicly available from the Wireshark project.
