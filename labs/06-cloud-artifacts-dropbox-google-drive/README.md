# Lab 06: Cloud Storage Artifacts on a Local Disk (Dropbox and Google Drive)

**Tool:** FTK Imager 4.3.0.18
**Skills:** navigating an NTFS image, user profile artifacts, exporting files from an image, reading application logs in AppData

> Scenario and disk image from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Hands-On Projects 11-1 and 11-2. The image is not included. The user in the scenario ("Denise") is fictional.

## Objective

Using a forensic image of a user's old computer:
1. Find files that may have been uploaded to Dropbox.
2. Find which email account was used to access Google Drive.

## What I did

**Dropbox:** I added the image to FTK Imager as an evidence item and expanded the NTFS partition down to `Users`. There were six user folders: Admin, Default, Default User, Denise, jfriday and Public. In Denise's profile I found the `Dropbox` folder, which held `.dropbox.cache`, `.dropbox`, `desktop.ini`, `Dropbox.zip` and `Getting Started.pdf`. I exported `Dropbox.zip` and `Getting Started.pdf` with **Export Files** and unzipped the archive.

**Google Drive:** In the same profile I went to `AppData\Local\Google\Drive`. It had three folders (`cloud_graph`, `CrashReports`, `UsageStatistics`) and a `sync_log.log` file. I opened the log in FTK Imager's viewer pane.

## Findings

- `Dropbox.zip` contained a `Dropbox` folder with **23 image files** that could not be seen from the File List before unzipping.
- `sync_log.log` (date modified 8/24/2014) showed:
  - the email account used to sign in to Google Drive
  - the sync root `C:\Users\Denise\Google Drive`
  - Google Drive build `1.16.7009.9618`
  - log entries starting on 2014-08-02

## What I learned

Files kept in a cloud service like Dropbox can still leave evidence on the local computer, because the Dropbox folder in the user's profile is where files are synchronized. I could see what it contained without needing access to the cloud account. The File List pane also showed the size and date modified of each file, which helps show when the files were on the computer. Unzipping `Dropbox.zip` showed why it is important to look inside compressed files during an examination.

Applications like Google Drive keep log files on the local computer. Even without access to the Google account, `sync_log.log` showed the email address used, the folder being synced, and the installed version. Each line in the log has its own date and time, which helps show when the application was running. Log files in `AppData` are worth checking because they can connect a user account on the computer to an online account.

## Screenshots

| | |
|---|---|
| ![Dropbox folder in FTK Imager](screenshots/01-dropbox-folder.png) | ![sync_log.log in FTK Imager](screenshots/02-sync-log.png) |
| Dropbox folder in the user profile | `sync_log.log` contents in FTK Imager |
