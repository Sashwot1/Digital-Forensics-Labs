# Lab 07: Examining a Tablet's SD Card Image

**Tool:** Autopsy 4.23.1
**Skills:** E01 images, ingest modules (Picture Analyzer, Encryption Detection, PhotoRec Carver, Android Analyzer), EXIF metadata, file carving, tagging, Excel reporting

> Scenario and E01 image from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Hands-On Project 12-1. The image is not included.

## Objective

Examine an image of an SD card from a Samsung Galaxy tablet and produce a report listing the contents of the card.

## What I did

I created a new case in Autopsy, added the `.E01` file as a disk image, and ran the Picture Analyzer, Encryption Detection, PhotoRec Carver and Android Analyzer ingest modules. Under File Views, I went through each file type. I tagged every relevant file as **Notable Item**, then added a **Bookmark** tag with a comment to each one. Finally, I generated an Excel report with all results and recorded the steps in my examiner notes.

## Findings

| File | Location | Notes |
|---|---|---|
| `20230310_114514.jpg` | `DCIM/Camera` | EXIF: Samsung, model SM-T560NU |
| `20230310_115004.jpg` | `DCIM/Camera` | EXIF: Samsung, model SM-T560NU |
| `f0040512.mp4` | Unallocated (carved) | No file name or timestamps; listed under both Videos and Audio |
| `sample.xlsx` | `Bck` | Spreadsheet with names, phone numbers, bets, win/loss amounts and Bitcoin account values |
| `SuperiorIndustries_TimeSheet_lb.pdf` | `Bck` | Timesheet document |

The Excel report listed the tagged files under both tags and included the EXIF metadata for the two photos.

## What I learned

An SD card from a mobile device can hold many types of evidence, such as photos, videos and documents, and Autopsy groups them by file type so they are easier to find. The EXIF metadata in the photos showed the device manufacturer and model, which can connect a photo to the device that took it.

The video file `f0040512.mp4` had no real file name or timestamps and was listed as unallocated. This showed me that the PhotoRec Carver module can recover files that are no longer part of the file system. Opening `sample.xlsx` in the Text tab showed how much information can be stored in one document on a card. Tagging the files and generating an Excel report made it much more practical to organize everything into one file that can be shared and reviewed.

## Screenshots

| | |
|---|---|
| ![Images with EXIF](screenshots/01-images.png) | ![Tags and report module](screenshots/02-tags.png) |
| The two camera images found by file type | Bookmark and Notable tags, choosing the Excel report |
| ![Report complete](screenshots/03-report.png) | |
| Excel report generated | |
