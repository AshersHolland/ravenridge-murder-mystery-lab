# Ravenridge Murder Mystery: Mobile Forensics Lab

**Case RPD-2026-11-0743: "The Maple Avenue Party"**

A hands-on digital forensics investigation. You are given the police paperwork and a forensic image of five people's phones. Your job is to work out what the evidence actually supports, and what it doesn't.

> ⚠️ **Read the police documents before you begin.** Before you run a single command against the phone images, read every document in `case_files/`. The statements tell you what each person *claims*; your job is to test those claims against the evidence. See **Step 1** below.

> Everything in this lab is fictional: the Ravenridge Police Department, every person, place and phone number. Phone numbers use the reserved `555-01XX` range.

---

## Case briefing

On Saturday, November 7, 2026, Evan Brooks (24) was found dead in the upstairs spare bedroom of 1428 Maple Ave during a house party. Four friends were in the house when police arrived. Each gave a written statement the next morning and voluntarily surrendered their phone. Evan's phone was collected at the scene.

The Ravenridge Police Department's Digital Evidence Unit extracted all five phones. **Each phone is a separate disk image**, so you always know whose data you are looking at.

| Item | Image | Owner |
|---|---|---|
| E01 | `evidence_images/Evan_Phone.dd` | Evan Brooks (victim) |
| E03 | `evidence_images/Amy_Phone.dd` | Amy Carter (homeowner) |
| E04 | `evidence_images/Tom_Phone.dd` | Tom Whitaker |
| E05 | `evidence_images/Hunter_Phone.dd` | Hunter Reyes |
| E06 | `evidence_images/Denise_Phone.dd` | Denise Holloway |

Police paperwork is in `case_files/`. It contains the incident report, the medical examiner's report, four written statements, and the evidence log with chain of custody. Each document is a PDF with a `.txt` copy.

---

## What you need

An **Ubuntu** (or other Debian-based Linux) machine or VM.

```bash
sudo apt update
sudo apt install sleuthkit python3
mmls -V && fls -V && icat -V      # verify the install
```

## Getting the evidence

```bash
git clone https://github.com/AshersHolland/ravenridge-murder-mystery-lab.git
cd ravenridge-murder-mystery-lab
```
Or click **Code → Download ZIP** and extract it.

## Step 1: Read the police documents first (required)

**Do not start the technical analysis until you have read all seven documents.** Read them in this order:

| # | Document | Why it matters |
|---|---|---|
| 1 | `01_Incident_Report` | Scene, timeline of the police response, and what was collected |
| 2 | `02_Medical_Examiner_Report` | Cause of death and the time-of-death window |
| 3 | `03_Statement_Amy_Carter` | Amy's account of the night |
| 4 | `04_Statement_Tom_Whitaker` | Tom's account of the night |
| 5 | `05_Statement_Hunter_Reyes` | Hunter's account of the night |
| 6 | `06_Statement_Denise_Holloway` | Denise's account of the night |
| 7 | `07_Evidence_Log_Chain_of_Custody` | Which image belongs to whom, and how evidence was handled |

As you read, write down every specific claim, such as times, locations, who was with whom, and calls or texts, so you can test each one against the phones later.

**How to open them on Ubuntu:**
- **GUI:** open `case_files/` in the Files app and double-click a PDF. It opens in Ubuntu's built-in Document Viewer.
- **Terminal:** `xdg-open case_files/01_Incident_Report.pdf`
- **Text only:** `less case_files/0{3,4,5,6}_Statement_*.txt`. When several files are open, `:n` goes to the next file, `:p` to the previous one, and `q` quits.

Only after you have read all seven documents, move on to Step 2.

---

## Step 2: Rules of evidence handling

1. **Read the police documents first** (Step 1).
2. **Verify before you analyze.** Check every image against its published SHA-256:
   ```bash
   cd evidence_images && sha256sum -c *.sha256 && cd ..
   ```
3. **Work on a copy, never the original.** Never mount an image read-write.
4. **Hash everything you recover** and record its inode number.
5. Every figure in your report must come from a command you ran yourself.

## Step 3: Analysis starting points (not a procedure)

```bash
mmls  <image>                         # find the partition and its start sector
fsstat -o OFFSET <image>              # describe the filesystem
fls  -r -p -o OFFSET <image>          # list files
fls  -r -d -p -o OFFSET <image>       # list deleted files
istat -o OFFSET <image> INODE         # inode metadata and timestamps
icat  -o OFFSET <image> INODE > file  # extract content (works on deleted files too)
tsk_recover -a -o OFFSET <image> dir/ # export all allocated files
fls -r -m / -o OFFSET <image> > body.txt
mactime -b body.txt -z America/Denver -d > timeline.csv
```

What you look at, in what order, and what it means is up to you.

---

## Step 4: Your report must answer
1. **Cause of death.** What killed Evan, and what did not?
2. **Time of death.** Narrow the medical examiner's window using the digital evidence.
3. **Statements.** For each suspect, which parts of the statement are supported, contradicted, or untested by the phones? Cite artifacts.
4. **Deleted evidence.** What was deleted, from which phone, when, and by whom? Was it recoverable? How do you know when it was deleted?
5. **Timestamps.** Identify at least one file whose timestamps contradict each other, and explain which timestamp you trust and why.
6. **Who killed Evan Brooks?** Support your conclusion with at least **three independent artifacts**, and name the **weakest link** in your argument.
7. **Alternatives.** For each of the other three suspects, state what evidence supports, weakens or eliminates them.
8. **Limitations.** What can't this evidence establish? What would you request next, and what question would each request answer?

Use these confidence labels: **Confirmed** (multiple independent sources), **Probable** (strong circumstantial evidence, nothing contradicting), **Possible** (consistent with the claim but equally consistent with others), **Unsupported**.

> At least one thing in this case cannot be proven from the evidence you have. Saying so, with reasons, earns credit. Over-claiming loses it.

## Known limitations of the images
- The filesystems are ext2, which records no file creation (birth) time.
- **atime and mtime** reflect the case. **ctime, deletion time and the filesystem's "last written" date** reflect when the images were built. Disclose this and reason around it.
- Times inside the files are local Mountain Standard Time (UTC−07:00).
