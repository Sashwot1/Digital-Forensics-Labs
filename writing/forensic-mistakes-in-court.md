# What Went Wrong: Digital Evidence Lessons From Two Murder Trials

*Based on courtroom testimony clips from the State of North Carolina v. Bradley Cooper and the State of Florida v. Casey Anthony trials, reviewed as part of graduate coursework. This review covers only what the clips showed; it does not judge the outcome of either case.*

Both trials show the same point from different angles: a forensic result is only as good as the handling, tools and documentation behind it.

---

## Case 1: Bradley Cooper trial, mobile phone handling

### What the first investigator should have done differently

In the first clip, a detective was questioned about how he handled Nancy Cooper's BlackBerry. He said he had no forensic training on cell phones and limited knowledge of what a phone can store. Because of this, he did not think anything he did to the phone could cause data to be lost. A phone that is evidence in a murder case should have gone to a trained mobile forensic examiner.

**Documentation.** On July 30, 2008, he called AT&T's subpoena compliance center and was told to enter wrong passwords until the phone asked for a PUK code. He did not write down the representative's name or the steps he was given. About 10 days later he tried to unlock the phone from memory, and the phone was wiped. He should have written down the exact steps, and who gave them, before touching the phone. In my own labs I kept an examiner notes spreadsheet with every step and its time, for exactly this reason.

**Stopping at a warning.** He kept going when the phone showed a warning that the data would be destroyed, because he thought the PUK screen was coming next. At that point he should have stopped and asked for help.

**Isolation and copies.** He did not know what a SIM card was, so the SIM was never handled as its own piece of evidence. Before any unlock attempt, the phone should have been isolated from the network in a Faraday bag and a forensic copy taken, so testing happens on the copy and not the original.

**Reporting the loss.** The defense was not told that the phone was wiped until June 5, 2009, about 10 months later. Loss of evidence should be reported right away.

### What the first investigator did right

He went through AT&T's subpoena compliance center and got a court order for the PUK code, so he used the proper legal process. He had already received and reviewed the phone records from AT&T, so some call information was available from another source. He recorded in his handwritten notes that the unlock process wiped the BlackBerry, so the loss was not hidden. And he was honest in court about his lack of training and what happened to the phone.

### What the second investigator should have done differently

In another clip, a second detective was questioned about his examination of Brad Cooper's old phone and Nancy Cooper's BlackBerry. He also had no expert training in phone forensics. He used a Data Pilot kit and later Cellebrite, but:

- He only noted that no data was found, had no notes for the Cellebrite test, did not remember the date, and took no photographs. He should have recorded the tool, date and time, whether the phone was on or locked, every step, and the results, with photos of the device and its screens.
- He turned the phones on to connect them to the Data Pilot, which can change data on the device. The phone should have been isolated from the network first, and this should have been written down.
- He did not know the BlackBerry had been examined before, and could not remember whether it was locked. With that much uncertainty, he should have checked how the phone was handled before starting.
- When his tools found no data, he did not check the phone for contacts, photos, voicemails, texts or emails, because he felt that was the investigating officer's job. He should have confirmed the result another way, such as a manual review with photos of each screen.
- He knew a SIM card can be examined separately but did not do it for the BlackBerry.

In the same clip, the defense expert showed that a BlackBerry gives clear warnings before it wipes: after the ninth wrong password it warns that this is the last attempt, asks the user to type "blackberry", and the wipe takes about a minute. He also explained that the SIM and the phone are erased by two separate processes, so the steps described could not have erased both at once.

---

## Case 2: Casey Anthony trial, tool validation and overlooked evidence

### The tool that reported 84 visits

In one clip, the prosecutor asked a software expert how many times a chloroform webpage was visited. He answered that, according to the history produced by the forensic software, it was visited 84 times. In a later clip, it was reported that the owner of the company that made the software said the software was faulty and there was only one visit, not 84. The jury had also heard testimony from another source that it was searched only once. The tool's result was used in court before the tool was properly checked.

**What should have been done:** tool **validation** and **verification**.
- *Validation* means testing the tool on data where the correct answer is already known, to make sure it reports correctly before it is trusted in a real case.
- *Verification* means checking the result another way. The same history could be examined in another tool such as Autopsy to see if it gives the same number. The examiner could also open the history file in a hex editor like HxD and look at the actual stored records instead of trusting the number the software displayed. In my labs, HxD showed differences between files that looked identical when read normally, and the same idea applies here.

Two results, 84 and 1, should have been investigated before anyone testified. The tool name, version and results should also be recorded in the examiner notes so another examiner can repeat the test and get the same result.

### The search that was overlooked

According to the clips, the overlooked evidence was a Google search for "foolproof suffocation" made on June 16, 2008. The browser started under the defendant's password-protected account at 2:50 PM, the search was made at 2:51, and five seconds later an article about suffocation was opened. The sheriff's office held these records for three years without noticing. The examiner said she was never asked to search for "suffocation", and the sheriff's office admitted it tried and failed to decode the browser that was used. As a result, the state did not know about most of the computer activity on that day.

Two procedures, with two tools, that could have prevented this:

**1. A timeline review of all internet activity on the key date (Autopsy).**
Autopsy can pull web history from the browsers in a disk image and show it by date and time. If the examiner had reviewed everything on June 16, 2008, the search would have appeared without anyone needing to ask for the word "suffocation". An attorney in the clip said that would take only 15 to 20 minutes.
- *Strength:* it does not depend on guessing the right keyword, and it shows which user account was logged in.
- *Weakness:* the examiner still depends on the tool decoding the browser correctly, so the result should be verified with a second tool, the same lesson as the 84-visits problem.

**2. Locating and searching every browser's history files directly (FTK Imager + HxD).**
The history files from the user's profile could be exported from the image with FTK Imager, then opened in HxD and searched for text such as "suffocation" or "google". Even if a tool cannot decode the browser, the text of a search or URL can still be found in the raw data.
- *Strength:* it works around the exact problem the sheriff's office had, which was not being able to decode the browser.
- *Weakness:* searching raw data takes more time, and the examiner needs to know which words to look for. It works best together with the timeline review.

The clips also showed that this kind of examination was possible: a defense-side expert extracted more than 35,000 browser records in about two hours.

---

## Takeaways

1. **Train before you touch.** Untrained handling destroyed evidence in the Cooper case.
2. **Write everything down, as you do it.** Missing notes made the work impossible to check or repeat.
3. **Work on copies, isolate devices.** Faraday bags and forensic images protect the original.
4. **Never trust one tool's number.** Validate tools and verify results with a second method.
5. **Review by time, not only by keyword.** A timeline catches what a keyword list misses.
