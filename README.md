# TB Genomics Training

## Course days

| Day | Topic |
|-----|-------|
| [Day 1](#day-1--basic-linux-syntax) | Basic Linux Syntax |
| [Day 2](#day-2--data-access-read-qc--variant-calling) | Data Access, Read QC & Variant Calling |
| [Day 3](#day-3--alignment-snp-distances--phylogeny) | Alignment, SNP Distances & Phylogeny |
| [Day 4](#day-4--lineage-assignment--drug-resistance-prediction) | Lineage Assignment & Drug-Resistance Prediction |
| [Day 5](#day-5--transmission-analysis-half-day) | Transmission Analysis (half day, 09:00 – 13:00) |

## Daily timetable

| Time | |
|------|------|
| 09:00 – 10:30 | Session 1 |
| 10:30 – 10:50 | Tea break |
| 10:50 – 13:00 | Practice |
| 13:00 – 14:00 | Lunch |
| 14:00 – 15:30 | Practice |
| 15:30 – 15:45 | Break |
| 15:45 – 16:45 | Practice |

Day 5 is a half day (09:00 – 13:00).

---


# Day 1 – Basic Linux Syntax

## Learning Objectives

By the end of this day you will be able to:

- Install Ubuntu on Windows (WSL)
- Navigate the Linux file system confidently
- Create, copy, move, rename and delete files/directories
- Inspect real FASTQ files
- Use pipes (`|`) and redirection (`>`, `>>`)
- Write simple `for` loops and bash scripts
- Install Miniforge/conda and create course environments
- Install the SRA Toolkit


## Schedule

| Time | Session | Content |
|------|---------|---------|
| 09:00 – 10:30 | Session 1 | Section 0–4: installing Ubuntu (WSL), the terminal, navigating, creating/copying/deleting files |
| 10:30 – 10:50 | *Tea break* | |
| 10:50 – 13:00 | Practice | Sections 5–8: viewing files, FASTQ files, pipes and redirection, loops |
| 13:00 – 14:00 | *Lunch* | |
| 14:00 – 15:30 | Practice | Sections 9–11: bash scripts, Miniforge/conda, SRA Toolkit |
| 15:30 – 15:45 | *Break* | |
| 15:45 – 16:45 | Practice | Section 12: final challenge and review |

---

## Current Data

You already have the following paired-end FASTQ files:

```text
~/TB_Genomics_training/raw_reads/
├── SRR001_1.fastq.gz
├── SRR001_2.fastq.gz
├── SRR002_1.fastq.gz
├── SRR002_2.fastq.gz
├── SRR003_1.fastq.gz
├── SRR003_2.fastq.gz
├── SRR004_1.fastq.gz
├── SRR004_2.fastq.gz
├── SRR005_1.fastq.gz
├── SRR005_2.fastq.gz
├── SRR006_1.fastq.gz
├── SRR006_2.fastq.gz
├── SRR007_1.fastq.gz
├── SRR007_2.fastq.gz
├── SRR008_1.fastq.gz
└── SRR008_2.fastq.gz
```

> **Note:** `SRR001` – `SRR008` are short course sample names, not real SRA accession numbers. You cannot download them from NCBI.
>
> `_1` = forward reads (R1), `_2` = reverse reads (R2). Each sample has one pair.

---

## Contents

0. [Installing Ubuntu on Windows (WSL)](#0-installing-ubuntu-on-windows-wsl)
1. [Before you start (Windows + WSL)](#1-before-you-start-windows--wsl)
2. [The terminal and getting help](#2-the-terminal-and-getting-help)
3. [Navigating the file system](#3-navigating-the-file-system)
4. [Creating, copying, moving and deleting](#4-creating-copying-moving-and-deleting)
5. [Viewing files](#5-viewing-files)
6. [Inspecting FASTQ files](#6-inspecting-fastq-files)
7. [Pipes and redirection](#7-pipes-and-redirection)
8. [Variables and `for` loops](#8-variables-and-for-loops)
9. [Writing bash scripts](#9-writing-bash-scripts)
10. [Installing Miniforge (conda)](#10-installing-miniforge-conda)
11. [Installing the SRA Toolkit](#11-installing-the-sra-toolkit)
12. [Final challenge](#12-final-challenge)
13. [Cheat sheet](#13-cheat-sheet)

---

## 0. Installing Ubuntu on Windows (WSL)

This course runs on **Ubuntu Linux inside Windows**, using the **Windows Subsystem for Linux (WSL)**. Do this **once**, before the first session. It takes 20–40 minutes and needs a **restart** of the computer and an internet connection.

> Already have Ubuntu in WSL? Go straight to [Step 0.6](#06-check-that-wsl-2-is-used).

### 0.1 Check your computer

| Requirement | How to check |
|-------------|--------------|
| Windows 10 or Windows 11, with the latest updates | **Start → Settings → Windows Update → Check for updates** |
| At least 8 GB RAM (16 GB recommended) | **Start → Settings → System → About → Installed RAM** |
| At least 30 GB free disk space | **File Explorer → This PC** |
| Virtualization switched on | see below |

**Check virtualization:**

1. Press **Ctrl + Shift + Esc** to open **Task Manager**.
2. Click **Performance**, then **CPU**.
3. Look for **Virtualization: Enabled** (bottom right).

> **If it says "Disabled":** virtualization must be switched on in the computer's **BIOS/UEFI** settings (often called *Intel VT-x*, *Intel Virtualization Technology*, *AMD-V* or *SVM Mode*). The key to enter the BIOS during start-up depends on the manufacturer (often F2, F10, F12, Del or Esc). Ask your IT support if you're unsure.

### 0.2 Turn on the Windows features

1. Click **Start**, type **Turn Windows features on or off**, and open it.
2. Tick these two boxes:
   - ☑ **Virtual Machine Platform**
   - ☑ **Windows Subsystem for Linux**
3. Click **OK**. Windows installs the features.
4. Click **Restart now**. **The restart is required.**

### 0.3 Install Ubuntu from the Microsoft Store

1. After the restart, click **Start** and open **Microsoft Store**.
2. Search for **Ubuntu**.
3. Choose the latest **LTS** version (for example **Ubuntu 24.04 LTS**). LTS = long-term support.
4. Click **Get** (or **Install**) and wait for the download to finish.
5. Click **Open**.

> **If you see an error asking you to update WSL:** open **PowerShell** (Start → type *PowerShell*), type `wsl --update`, press Enter, then open Ubuntu again.

### 0.4 First start: create your Linux user

The first start takes a few minutes (*"Installing, this may take a few minutes..."*). Then Ubuntu asks for:

1. **A username**: lowercase, no spaces (e.g. `betselotz`). It doesn't need to match your Windows name.
2. **A password**: when you type it, **nothing appears on the screen**. This is normal. Type it, press Enter, and type it again.

> **Remember this password.** You need it whenever a command starts with `sudo` (administrator rights).

When you see a prompt like this, Ubuntu is ready:

```text
betselotz@Betselot-EPHI:~$
```

### 0.5 Update Ubuntu

Copy these commands into the Ubuntu window (paste with **right-click** or **Ctrl+Shift+V**):

```bash
sudo apt update
sudo apt upgrade -y
```

- `sudo` runs the command as administrator; type your Linux password when asked.
- `apt update` refreshes the list of available software; `apt upgrade` installs the updates.

### 0.6 Check that WSL 2 is used

Open **PowerShell** (Start → type *PowerShell*) and type:

```text
wsl -l -v
```

```text
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

The **VERSION** column should be **2**. If it shows **1**, convert it (use the NAME shown on your computer):

```text
wsl --set-version Ubuntu-24.04 2
wsl --set-default-version 2
```

### 0.7 Optional: give WSL more memory

By default WSL only uses part of your computer's memory. Some tools (e.g. Qualimap, IQ-TREE) run better with more. To change this:

1. In **File Explorer**, go to `C:\Users\<your Windows name>\`.
2. Create a text file called `.wslconfig` (with Notepad: *File → Save as*, type `.wslconfig`, *Save as type: All files*).
3. Put this in it, adjusting the numbers to your computer (leave at least 2–4 GB for Windows):

   ```text
   [wsl2]
   memory=6GB
   processors=4
   ```

4. Apply the change: in **PowerShell**, type `wsl --shutdown`, then open Ubuntu again.

### 0.8 Create the course folder and add the data

In Ubuntu:

```bash
mkdir -p ~/TB_Genomics_training/raw_reads
cd ~/TB_Genomics_training
```

If the course FASTQ files are in your Windows **Downloads** folder, copy them into Linux (replace `YourWindowsName`):

```bash
cp /mnt/c/Users/YourWindowsName/Downloads/*.fastq.gz ~/TB_Genomics_training/raw_reads/
ls ~/TB_Genomics_training/raw_reads
```

Your Windows drives appear in Linux under `/mnt/` (`C:` is `/mnt/c`). Copy data **into** your Linux home and work there: it's much faster than working on `/mnt/c`.

### 0.9 Troubleshooting

| Problem | What to do |
|---------|------------|
| Ubuntu won't start; error mentions virtualization (for example `0x80370102`) | switch on virtualization in the BIOS (Step 0.1) and check both Windows features (Step 0.2) |
| Error asking to update the WSL kernel | in PowerShell: `wsl --update` |
| Forgot the Linux password | ask the trainer; it can be reset from PowerShell |
| Ubuntu is very slow | make sure your files are in `~/` (Linux), not in `/mnt/c/` |

More help: Ubuntu's official guide, <https://documentation.ubuntu.com/wsl/latest/howto/install-ubuntu-wsl2/>.

---

## 1. Before you start (Windows + WSL)

This course runs in **WSL** (Windows Subsystem for Linux) with Ubuntu. To open a Linux terminal:

- Press the **Windows key**, type **Ubuntu**, and press Enter, **or**
- Open **Windows Terminal** and choose the **Ubuntu** tab.

You should see a prompt that looks something like this:

```text
username@COMPUTERNAME:~$
```

### Important WSL rules

| Do | Don't |
|----|-------|
| Keep course files in your Linux home (`~`, for example `/home/username/`) | Work inside `/mnt/c/...` (your Windows C: drive). It is much slower and can cause permission problems |
| Open the current Linux folder in Windows Explorer with `explorer.exe .` | Edit Linux files with Windows tools that change line endings (use `nano`, or VS Code with the WSL extension) |

> **Tip:** Copy text in the terminal with **Ctrl+Shift+C** and paste with **Ctrl+Shift+V** (or right-click). On its own, **Ctrl+C** *stops* the running command.

---

## 2. The terminal and getting help

A command has three parts: the **command**, its **options** (flags), and its **arguments**:

```bash
ls -l -h raw_reads/
#  │   └─┴─ options   └── argument
#  └── command
```

Ways to get help:

```bash
man ls          # full manual (press q to quit, / to search)
ls --help       # short help for most commands
```

### Keyboard shortcuts that save time

| Key | Action |
|-----|--------|
| `Tab` | Auto-complete file and command names (press twice to list options) |
| `↑` / `↓` | Scroll through previous commands |
| `Ctrl+C` | Stop the running command |
| `Ctrl+L` or `clear` | Clear the screen |
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line |
| `history` | Show your previous commands |

> **Use Tab constantly.** It prevents typos, and if Tab does not complete a name, the file probably isn't where you think it is.

---

## 3. Navigating the file system

Linux organises files as a tree that starts at `/` (the **root**).

```text
/
├── home/
│   └── username/          ← your home directory (~)
│       └── TB_Genomics_training/
│           └── raw_reads/
├── usr/
└── tmp/
```

### Core commands

```bash
pwd                         # print working directory: where am I?
ls                          # list files here
ls -l                       # long listing (permissions, size, date)
ls -lh                      # long listing with human-readable sizes
ls -a                       # include hidden files (names starting with .)
cd TB_Genomics_training     # change directory
cd ..                       # go up one level
cd ~                        # go to your home directory (also just: cd)
cd -                        # go back to the previous directory
```

### Absolute vs relative paths

| Path type | Starts with | Example |
|-----------|-------------|---------|
| Absolute | `/` or `~` | `~/TB_Genomics_training/raw_reads` |
| Relative | anything else | `raw_reads` (relative to where you are now) |

Special symbols:

| Symbol | Meaning |
|--------|---------|
| `~` | your home directory |
| `.` | the current directory |
| `..` | the parent directory (one level up) |

### A real example session

Below is a real session on the course data, split into steps. Your username, computer name and dates will be different.

**Reading the prompt.** Before each command the terminal shows a **prompt**:

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training$
└─┬──┘ └───┬───┘ └─────┬────┘ └──────────┬─────────┘ └ ready for your command
  │        │           │                  └ current directory (~ = home)
  │        │           └ computer name
  │        └ username
  └ active conda environment (appears after installing conda in Section 10)
```

#### Step 1: move into `raw_reads` and check where you are

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training$ cd raw_reads/
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ pwd
/home/betselotz/TB_Genomics_training/raw_reads
```

- `cd raw_reads/` uses a **relative** path: `raw_reads` inside the current directory. The trailing `/` is optional; Tab completion adds it.
- The prompt changes to show the new location.
- `pwd` prints the **absolute** path. `~` is short for `/home/betselotz`.

#### Step 2: list the files

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ ls
SRR001_1.fastq.gz  SRR002_1.fastq.gz  SRR003_1.fastq.gz  SRR004_1.fastq.gz  SRR005_1.fastq.gz  SRR006_1.fastq.gz  SRR007_1.fastq.gz  SRR008_1.fastq.gz
SRR001_2.fastq.gz  SRR002_2.fastq.gz  SRR003_2.fastq.gz  SRR004_2.fastq.gz  SRR005_2.fastq.gz  SRR006_2.fastq.gz  SRR007_2.fastq.gz  SRR008_2.fastq.gz
```

`ls` shows names only, arranged in columns to fit the screen. There are 8 samples, each with a `_1` (forward) and `_2` (reverse) file.

#### Step 3: long listing with `ls -l`

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ ls -l
total 2614772
-rwxr-xr-x 1 betselotz betselotz 165136276 Dec 21  2024 SRR001_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 166561403 Dec 21  2024 SRR001_2.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 160085917 Dec 21  2024 SRR002_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 161794648 Dec 21  2024 SRR002_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 162351872 Dec 16  2025 SRR003_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 166354083 Dec 16  2025 SRR003_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 193845534 Dec 16  2025 SRR004_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 196835875 Dec 16  2025 SRR004_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 152983424 Dec 16  2025 SRR005_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 155841135 Dec 16  2025 SRR005_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz  92611699 Dec 16  2025 SRR006_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz  96104799 Dec 16  2025 SRR006_2.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 293472745 Dec 20  2024 SRR007_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 297365383 Dec 20  2024 SRR007_2.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 106559859 Dec 19  2025 SRR008_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 109528515 Dec 19  2025 SRR008_2.fastq.gz
```

How to read one line:

```text
-rwxr-xr-x  1  betselotz  betselotz  165136276  Dec 21  2024  SRR001_1.fastq.gz
└────┬───┘  │  └───┬───┘  └───┬───┘  └───┬───┘  └────┬────┘  └──────┬────────┘
 permissions│    owner      group    size (bytes) last modified     file name
            └ number of links
```

**Permissions** have 10 characters:

```text
-  rwx  r-x  r-x
│  └┬┘  └┬┘  └┬┘
│   │    │    └ everyone else
│   │    └ group
│   └ owner (you)
└ file type: - = file, d = directory
```

`r` = read, `w` = write, `x` = execute, `-` = not allowed. So:

- `-rwxr-xr-x`: you can read, write and execute; others can read and execute.
- `-rw-rw-r--`: you and your group can read and write; others can only read. Nobody can execute it.

FASTQ files are data, not programs, so they don't need `x`. The difference here comes from how the files were copied, and doesn't matter for the analysis. You could remove it with `chmod -x *.fastq.gz`.

`total 2614772` is the disk space used by the listed files, counted in blocks of 1 KB (about 2.5 GB).

#### Step 4: human-readable sizes, sorted by time: `ls -lth`

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ ls -lth
total 2.5G
-rwxr-xr-x 1 betselotz betselotz 102M Dec 19  2025 SRR008_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 105M Dec 19  2025 SRR008_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz  92M Dec 16  2025 SRR006_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz  89M Dec 16  2025 SRR006_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 159M Dec 16  2025 SRR003_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 155M Dec 16  2025 SRR003_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 188M Dec 16  2025 SRR004_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 185M Dec 16  2025 SRR004_1.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 149M Dec 16  2025 SRR005_2.fastq.gz
-rw-rw-r-- 1 betselotz betselotz 146M Dec 16  2025 SRR005_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 159M Dec 21  2024 SRR001_2.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 158M Dec 21  2024 SRR001_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 153M Dec 21  2024 SRR002_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 155M Dec 21  2024 SRR002_2.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 280M Dec 20  2024 SRR007_1.fastq.gz
-rwxr-xr-x 1 betselotz betselotz 284M Dec 20  2024 SRR007_2.fastq.gz
```

Options can be combined into one: `-lth` = `-l -t -h`.

| Option | Effect seen here |
|--------|------------------|
| `-l` | long listing |
| `-t` | sort by modification time, **newest first** (SRR008, Dec 2025, is at the top; SRR007, Dec 2024, at the bottom) |
| `-h` | human-readable sizes: `165136276` bytes becomes `158M`, and `total 2614772` becomes `2.5G` |

> **Bonus:** `ls -lSh` sorts by **size** (largest first) instead. Here that puts SRR007 (about 280 MB per file) at the top and SRR006 (about 90 MB) at the bottom. Larger files usually mean more reads, and so higher coverage, which you'll check on Day 2.

#### Step 5: show hidden entries with `ls -a`

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ ls -a
.   SRR001_1.fastq.gz  SRR002_1.fastq.gz  SRR003_1.fastq.gz  SRR004_1.fastq.gz  SRR005_1.fastq.gz  SRR006_1.fastq.gz  SRR007_1.fastq.gz  SRR008_1.fastq.gz
..  SRR001_2.fastq.gz  SRR002_2.fastq.gz  SRR003_2.fastq.gz  SRR004_2.fastq.gz  SRR005_2.fastq.gz  SRR006_2.fastq.gz  SRR007_2.fastq.gz  SRR008_2.fastq.gz
```

`-a` shows **all** entries, including hidden ones (names starting with `.`). Every directory contains two special entries:

- `.` = this directory
- `..` = the parent directory

There are no other hidden files here.

#### Step 6: a common mistake, and how to read the error

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ cd TB_Genomics_training
bash: cd: TB_Genomics_training: No such file or directory
```

`TB_Genomics_training` is a **relative** path, so bash looked for it *inside the current directory* (`raw_reads`). It isn't there: it's the **parent** of `raw_reads`. The error message tells you which program complained (`bash: cd:`), what it was looking for, and why it failed.

Two correct ways to get there:

```bash
cd ..                            # relative: one level up
cd ~/TB_Genomics_training        # absolute: works from anywhere
```

#### Step 7: `cd ..`, `cd ~` and `cd -`

```text
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training/raw_reads$ cd ..
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training$ cd ~
(base) betselotz@Betselot-EPHI:~$ cd -
/home/betselotz/TB_Genomics_training
(base) betselotz@Betselot-EPHI:~/TB_Genomics_training$
```

| Command | Result |
|---------|--------|
| `cd ..` | up one level, from `raw_reads` to `TB_Genomics_training` |
| `cd ~` | to the home directory; the prompt shows just `~` |
| `cd -` | back to the **previous** directory; it also prints that directory's path |

> **Tip:** `cd -` is useful for jumping back and forth between two folders, for example between `raw_reads` and `results`.

### Exercise 3.1

1. Go to your home directory and print where you are.
2. Move into `raw_reads` using **one** command.
3. List the FASTQ files with their sizes in human-readable form.
4. Return to `TB_Genomics_training` using a **relative** path.

<details>
<summary>Solution</summary>

```bash
cd ~
pwd
cd ~/TB_Genomics_training/raw_reads
ls -lh
cd ..
pwd     # should end in /TB_Genomics_training
```

</details>

---

## 4. Creating, copying, moving and deleting

### Create

```bash
mkdir results                     # make a directory
mkdir -p analysis/qc/fastqc       # -p creates parent folders too
touch notes.txt                   # create an empty file
```

### Copy

```bash
cp notes.txt notes_backup.txt     # copy a file
cp -r analysis analysis_copy      # -r copies a directory and its contents
```

### Move and rename

Linux has no separate rename command. `mv` does both:

```bash
mv notes_backup.txt results/      # move into a directory
mv notes.txt day1_notes.txt       # rename
```

### Delete

```bash
rm day1_notes.txt                 # delete a file
rm -r analysis_copy               # delete a directory and everything in it
rmdir empty_folder                # delete an *empty* directory
rm -i file.txt                    # ask before deleting
```

> ⚠️ **There is no Recycle Bin.** `rm` deletes permanently. Never run `rm -rf` unless you are certain of the path. **Never** delete files in `raw_reads/`: raw data is your only original copy.

### Wildcards

| Pattern | Matches |
|---------|---------|
| `*` | any number of characters |
| `?` | exactly one character |
| `[12]` | one character from the set |

```bash
ls raw_reads/*.fastq.gz           # all FASTQ files
ls raw_reads/*_1.fastq.gz         # only forward reads
ls raw_reads/SRR00[1-4]_*         # samples 1–4 only
```

### Exercise 4.1

Inside `~/TB_Genomics_training`, create this structure with as few commands as possible:

```text
TB_Genomics_training/
├── raw_reads/        (already exists)
├── scripts/
├── results/
│   └── read_counts/
└── logs/
```

Then create an empty file `logs/day1.log`, copy it to `logs/day1_backup.log`, rename the backup to `logs/old.log`, and finally delete `logs/old.log`.

<details>
<summary>Solution</summary>

```bash
cd ~/TB_Genomics_training
mkdir -p scripts results/read_counts logs
touch logs/day1.log
cp logs/day1.log logs/day1_backup.log
mv logs/day1_backup.log logs/old.log
rm logs/old.log
ls -R            # list everything recursively to check
```

</details>

### Exercise 4.2

List only the **reverse** reads (`_2`) for samples SRR005 to SRR008.

<details>
<summary>Solution</summary>

```bash
ls raw_reads/SRR00[5-8]_2.fastq.gz
```

</details>

---

## 5. Viewing files

| Command | What it does |
|---------|-------------|
| `cat file` | print the whole file |
| `less file` | scroll through a file (`q` quit, `/word` search, `Space` page down) |
| `head -n 10 file` | first 10 lines |
| `tail -n 10 file` | last 10 lines |
| `wc -l file` | count lines |
| `nano file` | simple text editor (`Ctrl+O` save, `Ctrl+X` exit) |

### Compressed (`.gz`) files

Our FASTQ files are **gzip-compressed**, so `cat`, `head` and `less` would show unreadable binary data. Use the `z` versions instead:

| Plain file | Gzipped file |
|-----------|-------------|
| `cat` | `zcat` |
| `less` | `zless` |
| `grep` | `zgrep` |

> You do **not** need to decompress FASTQ files. Almost every tool in this course reads `.fastq.gz` directly, and keeping them compressed saves a lot of disk space.

---

## 6. Inspecting FASTQ files

### The FASTQ format

Each read takes up **exactly 4 lines**:

```text
@SRR001.1 1/1                    ← 1. Header: starts with @, read ID
GATTTGGGGTTCAAAGCAGTATCGATCAAAT  ← 2. DNA sequence
+                                ← 3. Separator (+, sometimes repeats the ID)
!''*((((***+))%%%++)(%%%%).1***  ← 4. Quality scores (one character per base)
```

The quality characters encode **Phred scores** (Q). Higher Q means a more reliable base call:

| Phred Q | Error probability | Base-call accuracy |
|---------|-------------------|--------------------|
| 10 | 1 in 10 | 90% |
| 20 | 1 in 100 | 99% |
| 30 | 1 in 1,000 | 99.9% |

### Look at the first reads

```bash
cd ~/TB_Genomics_training/raw_reads
zcat SRR001_1.fastq.gz | head -n 8      # first 2 reads
zless SRR001_1.fastq.gz                 # scroll (q to quit)
```

### Count reads

Each read takes 4 lines, so: **number of reads = number of lines ÷ 4**.

Step 1: count the lines and save the number in a variable:

```bash
lines=$(zcat SRR001_1.fastq.gz | wc -l)
echo $lines
```

Step 2: divide by 4:

```bash
echo $((lines / 4))
```

- `lines=$( ... )` saves the output of a command in a variable called `lines`.
- `$(( ... ))` does arithmetic in bash.

> **Check:** `SRR001_1` and `SRR001_2` must contain the **same** number of reads. If they don't, the pair is corrupted or truncated.

### Look only at sequences

`paste - - - -` joins every **4 lines** (one read) into **one line**, separated by tabs. Then `cut` picks a column:

| Column | Contains |
|--------|----------|
| `cut -f1` | header |
| `cut -f2` | sequence |
| `cut -f4` | quality |

```bash
zcat SRR001_1.fastq.gz | paste - - - - | head -n 2          # see what paste does
zcat SRR001_1.fastq.gz | paste - - - - | cut -f2 | head -n 5   # first 5 sequences
```

Length of the first read: take line 2 (`head -n 2 | tail -n 1`), then count its characters:

```bash
zcat SRR001_1.fastq.gz | head -n 2 | tail -n 1 | wc -c
```

`wc -c` also counts the invisible end-of-line character, so subtract 1: an output of `151` means a 150 bp read.

### Exercise 6.1

1. Show the first 3 reads (12 lines) of `SRR003_2.fastq.gz`.
2. How many reads are in `SRR003_1.fastq.gz`? Does `SRR003_2.fastq.gz` have the same number?
3. Show the header lines only (line 1 of each read) for the first 5 reads.

<details>
<summary>Solution</summary>

```bash
zcat SRR003_2.fastq.gz | head -n 12

lines1=$(zcat SRR003_1.fastq.gz | wc -l)
lines2=$(zcat SRR003_2.fastq.gz | wc -l)
echo $((lines1 / 4)) $((lines2 / 4))

zcat SRR003_1.fastq.gz | paste - - - - | cut -f1 | head -n 5
```

Avoid `zgrep '^@'` for counting headers: quality lines can also start with `@`, so the count may be wrong.

</details>

---

## 7. Pipes and redirection

### Redirection: send output to a file

| Symbol | Meaning |
|--------|---------|
| `>` | write output to a file (**overwrites** it) |
| `>>` | **append** output to the end of a file |
| `2>` | write error messages to a file |
| `&>` | write both output and errors to a file |

```bash
ls raw_reads/ > file_list.txt          # create/overwrite
echo "Day 1 started" >> logs/day1.log  # add a line
echo "Day 1 continued" >> logs/day1.log
cat logs/day1.log
```

> ⚠️ `>` silently replaces whatever was in the file. Use `>>` when you want to keep the old content.

### Pipes: send output to another command

`|` passes the output of one command into the next, so you can chain small tools:

```bash
ls raw_reads/ | wc -l                  # how many files?
ls raw_reads/*_1.fastq.gz | wc -l      # how many samples?
```

### Useful pipe-friendly commands

| Command | Purpose |
|---------|---------|
| `grep pattern` | keep lines containing *pattern* |
| `grep -c pattern` | count matching lines |
| `grep -v pattern` | keep lines **not** containing *pattern* |
| `sort` | sort lines (`-n` numeric, `-r` reverse) |
| `uniq -c` | count repeated adjacent lines (use after `sort`) |
| `cut -f1` / `cut -d',' -f2` | extract columns (tab- / comma-separated) |
| `tr` | translate or delete characters |

### Example: the 5 most common first 10 bases in the first 10,000 reads

```bash
zcat raw_reads/SRR001_1.fastq.gz \
  | head -n 40000 \
  | paste - - - - \
  | cut -f2 \
  | cut -c1-10 \
  | sort \
  | uniq -c \
  | sort -nr \
  | head -n 5
```

(`\` at the end of a line continues the command on the next line.)

### Exercise 7.1

1. Save the names of all forward-read files into `results/forward_files.txt`.
2. Append the names of all reverse-read files to the same file.
3. Count the lines in that file. You should get 16.
4. Count how many of the first 1,000 sequences in `SRR002_1.fastq.gz` contain `GGGGGG`.

<details>
<summary>Solution</summary>

```bash
cd ~/TB_Genomics_training
ls raw_reads/*_1.fastq.gz > results/forward_files.txt
ls raw_reads/*_2.fastq.gz >> results/forward_files.txt
wc -l results/forward_files.txt

zcat raw_reads/SRR002_1.fastq.gz | head -n 4000 | paste - - - - | cut -f2 | grep -c GGGGGG
```

</details>

---

## 8. Variables and `for` loops

### Variables

```bash
sample="SRR001"
echo $sample
echo "Processing ${sample}_1.fastq.gz"
```

- No spaces around `=` (`sample = "SRR001"` is an error).
- Use `${var}` when the variable is immediately followed by other text.
- Put variables in double quotes (`"$var"`) to be safe.

Store the output of a command in a variable with `$( )`:

```bash
n_files=$(ls raw_reads/*.fastq.gz | wc -l)
echo "There are $n_files FASTQ files"
```

### `for` loops

Repeat a command for every item in a list:

```bash
for sample in SRR001 SRR002 SRR003
do
    echo "Sample: $sample"
done
```

Loop over files with a wildcard:

```bash
for file in raw_reads/*_1.fastq.gz
do
    echo "$file"
done
```

### A list of sample names

Instead of working with file names, we keep a simple text file with **one sample name per line**. Every loop in this course uses it.

```bash
cd ~/TB_Genomics_training/raw_reads
ls *_1.fastq.gz | cut -d_ -f1 > ../samples.txt
cd ..
cat samples.txt
```

```text
SRR001
SRR002
...
SRR008
```

`cut -d_ -f1` splits each name at the underscore (`_`) and keeps the first part: `SRR001_1.fastq.gz` becomes `SRR001`.

You can also loop over a list typed directly:

```bash
for sample in SRR001 SRR002 SRR003
do
    echo "Sample: $sample"
done
```

### Example: count reads in every sample

```bash
cd ~/TB_Genomics_training

for sample in $(cat samples.txt)
do
    lines1=$(zcat raw_reads/${sample}_1.fastq.gz | wc -l)
    lines2=$(zcat raw_reads/${sample}_2.fastq.gz | wc -l)
    echo $sample $((lines1 / 4)) $((lines2 / 4))
done
```

- `$(cat samples.txt)` gives the loop one sample name at a time.
- `${sample}_1.fastq.gz` builds the file name: `SRR001_1.fastq.gz`. The `{ }` show bash where the variable name ends.

### Exercise 8.1

Modify the loop above so that it:

1. Writes a header line `sample R1_reads R2_reads` first.
2. Saves everything to `results/read_counts/read_counts.txt`.

<details>
<summary>Solution</summary>

```bash
cd ~/TB_Genomics_training

echo "sample R1_reads R2_reads" > results/read_counts/read_counts.txt

for sample in $(cat samples.txt)
do
    lines1=$(zcat raw_reads/${sample}_1.fastq.gz | wc -l)
    lines2=$(zcat raw_reads/${sample}_2.fastq.gz | wc -l)
    echo $sample $((lines1 / 4)) $((lines2 / 4)) >> results/read_counts/read_counts.txt
done

cat results/read_counts/read_counts.txt
```

The header uses `>` (start a new file); every sample line uses `>>` (add to the end). Check that the two read counts are the **same** for every sample.

</details>

---

## 9. Writing bash scripts

A script is a text file of commands that you can run again whenever you need to. That makes your analysis **reproducible**.

### Create the script

```bash
cd ~/TB_Genomics_training/scripts
nano count_reads.sh
```

Paste this, then save (`Ctrl+O`, Enter) and exit (`Ctrl+X`):

```bash
#!/bin/bash
# count_reads.sh: count reads in every sample listed in samples.txt
# Run from ~/TB_Genomics_training:  bash scripts/count_reads.sh

echo "sample R1_reads R2_reads" > results/read_counts/read_counts.txt

for sample in $(cat samples.txt)
do
    lines1=$(zcat raw_reads/${sample}_1.fastq.gz | wc -l)
    lines2=$(zcat raw_reads/${sample}_2.fastq.gz | wc -l)
    echo $sample $((lines1 / 4)) $((lines2 / 4)) >> results/read_counts/read_counts.txt
    echo "Done: $sample"
done
```

| Line | Meaning |
|------|---------|
| `#!/bin/bash` | the "shebang": run this file with bash |
| `# ...` | a comment, ignored by bash |

### Run the script

```bash
cd ~/TB_Genomics_training
bash scripts/count_reads.sh
cat results/read_counts/read_counts.txt
```

Save everything the script prints in a log file:

```bash
bash scripts/count_reads.sh > logs/count_reads.log
cat logs/count_reads.log
```

### Exercise 9.1

Write a script `scripts/fastq_summary.sh` that prints, for **SRR004_1.fastq.gz**:

- the number of reads
- the first read (4 lines)

<details>
<summary>Solution</summary>

```bash
#!/bin/bash
# fastq_summary.sh: number of reads and first read of one file

lines=$(zcat raw_reads/SRR004_1.fastq.gz | wc -l)
echo "Reads: $((lines / 4))"

echo "First read:"
zcat raw_reads/SRR004_1.fastq.gz | head -n 4
```

```bash
bash scripts/fastq_summary.sh
```

</details>

---

## 10. Installing Miniforge (conda)

**Conda** installs bioinformatics software together with all of its dependencies, inside separate **environments**, so tools don't conflict with each other.

**Miniforge** is a minimal conda installer that uses the community **conda-forge** channel by default. It also includes **mamba**, a faster drop-in replacement for `conda`.

### 10.1 Download and install (inside WSL/Ubuntu)

```bash
cd ~
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

During installation:

1. Press **Enter** to scroll through the licence, then type `yes` to accept it.
2. Press **Enter** to accept the default location (`~/miniforge3`).
3. When asked whether to initialise conda, type **`yes`**.

Then **close and reopen** the Ubuntu terminal, or run:

```bash
source ~/.bashrc
```

Your prompt should now start with `(base)`.


### 10.2 Check the installation

```bash
conda --version
mamba --version
which conda          # should point inside ~/miniforge3
```

### 10.3 Configure channels (do this once)

Most bioinformatics tools come from the **bioconda** channel, which depends on conda-forge:

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --show channels
```

The expected order is `conda-forge` first, then `bioconda`.

### 10.4 Environments

> **Golden rule:** don't install tools into `(base)`. Create a separate environment for each project or tool set.

```bash
mamba create -n tb_day1 -y          # create an empty environment
conda activate tb_day1              # switch into it — prompt changes to (tb_day1)
conda deactivate                    # leave it
conda env list                      # list all environments
conda remove -n tb_day1 --all -y    # delete an environment
```

### 10.5 One environment per tool

In this course, **each tool gets its own environment**, named after the tool:

| Environment | Tool | Day |
|-------------|------|-----|
| `sra_env` | SRA Toolkit | 1–2 |
| `fastp_env` | fastp | 2 |
| `kraken2_env` | Kraken2 (demonstration) | 2 |
| `snippy_env` | Snippy | 2 |
| `samtools_env` | Samtools | 2, 4 |
| `qualimap_env` | Qualimap | 2 |
| `bedtools_env` | bedtools | 3 |
| `bcftools_env` | bcftools | 3 |
| `seqkit_env` | seqkit | 3 |
| `snpsites_env` | snp-sites | 3 |
| `snpdists_env` | snp-dists | 3 |
| `iqtree_env` | IQ-TREE | 3 |
| `tbprofiler_env` | TB-Profiler | 4 |
| `tbtamr_env` | tbtamr | 4 |

Why one environment per tool?

- Tools often need **different versions** of the same library. Kept apart, they can't break each other.
- If one tool fails to install or needs updating, the others are not affected.
- It's always clear which tool you are running: the prompt shows `(fastp_env)`, `(snippy_env)`, …

The pattern is always the same:

```bash
mamba create -n fastp_env -y fastp     # create once
conda activate fastp_env               # activate before using the tool
conda deactivate                       # leave when finished
```

You create the Day 2–5 environments at the start of each day.

---

## 11. Installing the SRA Toolkit

The **SRA Toolkit** from NCBI downloads sequencing data from the Sequence Read Archive (SRA) and converts it to FASTQ.

### 11.1 Install with mamba

```bash
mamba create -n sra_env -y "sra-tools>=3"
conda activate sra_env
```

> We ask for version 3 or newer because old versions sometimes get installed by mistake and `prefetch` may then fail. Check the latest version on the [bioconda sra-tools page](https://bioconda.github.io/recipes/sra-tools/README.html).

### 11.2 Check the installation

```bash
prefetch --version
fasterq-dump --version
```

### 11.3 Configure (first time only)

```bash
vdb-config --interactive
```

A text menu opens. The defaults are usually fine. Press **`s`** to save, then **`x`** to exit.

> If `fasterq-dump` fails or hangs the first time you use it, the toolkit has probably not been configured. Run `vdb-config --interactive` again.

### 11.4 How you would download a real run

The course files (`SRR001`…`SRR008`) are already on your machine. **Don't** try to download them; those names don't exist on NCBI. For a real accession:

```bash
conda activate sra_env
mkdir -p ~/TB_Genomics_training/sra_downloads
cd ~/TB_Genomics_training/sra_downloads

prefetch SRRxxxxxxx                          # download the .sra file
fasterq-dump --split-files SRRxxxxxxx        # convert to _1.fastq and _2.fastq
gzip SRRxxxxxxx_*.fastq                      # compress

cd ~/TB_Genomics_training
```

> **Easier option: SRA Explorer.** The website <https://sra-explorer.info/> finds SRA datasets and gives you ready-made download links for the reads **and** the metadata table, with no SRA Toolkit needed. We use it on Day 2 (Section 2.3).

---

## 12. Final challenge

Put everything together. Write **one** script, `scripts/day1_report.sh`, that for every sample in `samples.txt`:

1. Counts the reads in the `_1` and `_2` files.
2. Saves the sample name and both counts in `results/read_counts/day1_report.txt`.
3. Writes the start and end time in `logs/day1_report.log` (hint: the `date` command).

<details>
<summary>Solution</summary>

```bash
#!/bin/bash
# day1_report.sh: read counts for every sample
# Run from ~/TB_Genomics_training:  bash scripts/day1_report.sh

echo "Started: $(date)" > logs/day1_report.log

echo "sample R1_reads R2_reads" > results/read_counts/day1_report.txt

for sample in $(cat samples.txt)
do
    lines1=$(zcat raw_reads/${sample}_1.fastq.gz | wc -l)
    lines2=$(zcat raw_reads/${sample}_2.fastq.gz | wc -l)
    echo $sample $((lines1 / 4)) $((lines2 / 4)) >> results/read_counts/day1_report.txt
    echo "Done: $sample" >> logs/day1_report.log
done

echo "Finished: $(date)" >> logs/day1_report.log
```

```bash
cd ~/TB_Genomics_training
bash scripts/day1_report.sh
column -t results/read_counts/day1_report.txt     # print as an aligned table
cat logs/day1_report.log
```

If `column` is not found, install it with `sudo apt install bsdextrautils`, or just use `cat`.

</details>

---

## 13. Cheat sheet

| Task | Command |
|------|---------|
| Where am I? | `pwd` |
| List files (detailed) | `ls -lh` |
| Change directory | `cd path`, `cd ..`, `cd ~` |
| Make directories | `mkdir -p a/b/c` |
| Copy / copy folder | `cp a b` / `cp -r dirA dirB` |
| Move or rename | `mv old new` |
| Delete / delete folder | `rm file` / `rm -r dir` |
| View gzipped file | `zcat f.gz \| head`, `zless f.gz` |
| Count reads | `lines=$(zcat f.fastq.gz \| wc -l)` then `echo $((lines / 4))` |
| Sequence lines only | `zcat f.fastq.gz \| paste - - - - \| cut -f2` |
| Overwrite / append to file | `>` / `>>` |
| Chain commands | `cmd1 \| cmd2` |
| Search text | `grep`, `zgrep` |
| Loop over samples | `for sample in $(cat samples.txt); do ...; done` |
| Make a sample list | `ls *_1.fastq.gz \| cut -d_ -f1 > ../samples.txt` |
| Run a script | `bash script.sh` or `./script.sh` |
| Make executable | `chmod +x script.sh` |
| Create / activate env | `mamba create -n name` / `conda activate name` |
| Install a tool | `mamba install -y toolname` |
| List environments | `conda env list` |

---

**Next:** [Day 2 →](#day-2--data-access-read-qc--variant-calling)

# Day 2 – Data Access, Read QC & Variant Calling

## Learning Objectives

By the end of this day you will be able to:

- Download public TB WGS data and metadata from NCBI SRA
- Perform quality control and trimming with `fastp`
- Check for contamination with Kraken2
- Call variants with Snippy against H37Rv
- Assess coverage with Samtools / Qualimap


## Schedule

| Time | Session | Content |
|------|---------|---------|
| 09:00 – 10:30 | Session 1 | Sections 1–2: set-up, NCBI data access, SRA Explorer, H37Rv reference |
| 10:30 – 10:50 | *Tea break* | |
| 10:50 – 13:00 | Practice | Sections 3–4: fastp read QC; interpreting the Kraken2 report |
| 13:00 – 14:00 | *Lunch* | |
| 14:00 – 15:30 | Practice | Section 5: variant calling with Snippy |
| 15:30 – 15:45 | *Break* | |
| 15:45 – 16:45 | Practice | Sections 6–8: coverage (Samtools, Qualimap) and the QC table |

---

## The pipeline at a glance

```text
 raw_reads/<sample>_1.fastq.gz + _2.fastq.gz
        │
        ▼
     fastp ─────────────► results/fastp/        trimmed reads, HTML + JSON reports
        │
        ├──► Kraken2 ────► results/kraken2/      % reads from MTBC (example report)
        ▼
     Snippy ────────────► results/snippy/<sample>/   BAM, VCF, SNP table
        │ snps.bam
        ├──► Samtools ───► results/samtools/     coverage summaries
        └──► Qualimap ───► results/qualimap/<sample>/   coverage report (HTML)
                │
                ▼
          results/qc_summary/day2_qc_table.txt   one row per sample
```

**Every tool writes into its own folder inside `results/`.**

---

## Contents

1. [Set-up](#1-set-up)
2. [NCBI data access](#2-ncbi-data-access)
3. [Read processing with fastp](#3-read-processing-with-fastp)
4. [Kraken2: taxonomic classification](#4-kraken2-taxonomic-classification)
5. [Snippy: variant calling](#5-snippy-variant-calling)
6. [Coverage with Samtools](#6-coverage-with-samtools)
7. [Coverage with Qualimap](#7-coverage-with-qualimap)
8. [Wrap-up: per-sample QC table](#8-wrap-up-per-sample-qc-table)
9. [Cheat sheet](#9-cheat-sheet)

---

## 1. Set-up

### 1.1 Install the Day 2 tools (one environment per tool)

Each tool goes into its **own environment** (see Day 1, Section 10.5):

```bash
mamba create -n fastp_env    -y fastp
mamba create -n kraken2_env  -y kraken2
mamba create -n snippy_env   -y snippy
mamba create -n samtools_env -y samtools
mamba create -n qualimap_env -y qualimap
```

Check each one: activate the environment, run the tool, then deactivate.

```bash
conda activate fastp_env
fastp --version
conda deactivate

conda activate snippy_env
snippy --check
conda deactivate

conda activate samtools_env
samtools --version
conda deactivate

conda activate qualimap_env
qualimap --help
conda deactivate

conda env list
```

> **Remember:** each tool section starts with the `conda activate` line you need.

### 1.2 Create the results folders

```bash
cd ~/TB_Genomics_training
mkdir -p reference results/fastp results/kraken2 results/snippy results/samtools results/qualimap results/qc_summary
ls results
```

### 1.3 The sample list

All **batch** steps loop over `samples.txt` (one sample name per line), which you made on Day 1. If you don't have it yet:

```bash
cd ~/TB_Genomics_training/raw_reads
ls *_1.fastq.gz | cut -d_ -f1 > ../samples.txt
cd ..
cat samples.txt
```

Every batch loop today looks like this:

```bash
for sample in $(cat samples.txt)
do
    echo "Working on $sample"
done
```

### 1.4 Threads

```bash
nproc          # how many CPUs you have
THREADS=4      # use your nproc value, or a little less
```

### 1.5 Opening output files: a quick reference

| File type | Example | In the terminal | In Windows |
|-----------|---------|-----------------|------------|
| Plain text / log | `.txt`, `.log` | `cat file` or `less file` | Notepad |
| Tab-separated table | `.tsv`, `.tab`, `.txt` | `column -t file \| less -S` | Excel |
| Comma-separated table | `.csv` | `column -t -s, file \| less -S` | Excel (double-click) |
| Web report | `.html` | | browser (double-click) |
| JSON | `.json` | `python3 -m json.tool file \| less` | |
| Compressed FASTQ | `.fastq.gz` | `zcat file \| head -n 8` | |
| VCF | `.vcf` | `grep -v "##" file \| less -S` | |
| Compressed VCF | `.vcf.gz` | `zcat file \| grep -v "##" \| less -S` | |
| BAM | `.bam` | `samtools view file \| head` | |
| FASTA | `.fa`, `.fasta` | `head file`, `grep ">" file` | |

- `less -S` keeps long lines on one line. Scroll sideways with the arrow keys; press `q` to quit.
- `column -t` lines up the columns of a table.

**Opening files in Windows.** Go to the folder in the terminal and type `explorer.exe .` (note the dot). Windows Explorer opens that folder, and you can **double-click** any file: HTML opens in your browser, CSV opens in Excel.

```bash
cd ~/TB_Genomics_training/results/fastp
explorer.exe .
cd ~/TB_Genomics_training
```

---

## 2. NCBI data access

*Session led by Betselot.*

### 2.1 How NCBI organises sequencing data

| Level | Accession prefix | What it describes |
|-------|------------------|-------------------|
| **BioProject** | `PRJNA…` / `PRJEB…` | the study as a whole |
| **BioSample** | `SAMN…` / `SAMEA…` | one isolate, with metadata (country, date, host…) |
| **SRA Experiment** | `SRX…` / `ERX…` | how a sample was sequenced (library, platform) |
| **SRA Run** | `SRR…` / `ERR…` | the actual reads: **this is what you download** |

<details>
<summary><b>Science and parameters: SRA data and the H37Rv reference (click to expand)</b></summary>

**Paired-end sequencing.** In Illumina sequencing, DNA is broken into fragments (typically a few hundred bp). Each fragment is read from **both ends**: read 1 (`_1`) from one end and read 2 (`_2`) from the other. The two reads of a pair come from the same fragment, so they should map close together, facing each other. The full fragment length is the **insert size**.

**The SRA format.** NCBI stores reads in its own compressed `.sra` format, not FASTQ. That's why downloading takes two steps:

| Command | What it does | Key options |
|---------|--------------|-------------|
| `prefetch` | downloads the `.sra` file; can resume an interrupted download | accession(s) |
| `fasterq-dump` | converts `.sra` to FASTQ | `--split-files`: write read 1 and read 2 to separate files (`_1.fastq`, `_2.fastq`); `--threads` |
| `gzip` | compresses the FASTQ files (typically several times smaller) | |

In SRA terms, one **spot** = one read pair.

**Why metadata matters.** The BioSample record tells you where and when the isolate was collected. Without it, a genome is much less useful for epidemiology. Always save the Run Selector metadata table (*Metadata* button) together with your accession list.

**The H37Rv reference (`NC_000962.3`).** H37Rv is a laboratory strain of *M. tuberculosis* and the standard reference for TB genomics. Its genome is a single circular chromosome of **4,411,532 bp** with about 4,000 protein-coding genes and a high GC content (approximately 65–66%; check NCBI for the exact value). The `.3` in the accession is the **version**: always report which version you used, because coordinates and annotation can change between versions.

**FASTA vs GenBank.** FASTA holds only the sequence. GenBank also holds **features** (genes, CDS, products), which Snippy uses to say *which gene* a variant falls in and *what it does to the protein*.

</details>

### 2.2 Find datasets on NCBI

1. Go to <https://www.ncbi.nlm.nih.gov/sra>.
2. Search, for example:

   ```text
   "Mycobacterium tuberculosis"[Organism] AND Ethiopia AND "wgs"[Strategy] AND "paired"[Layout]
   ```

3. Note the **BioProject** (`PRJNA…`) or **run** (`SRR…`) accessions you want.

Check before downloading: **Platform** Illumina, **Layout** PAIRED, **Strategy** WGS.

### 2.3 Download reads and metadata with SRA Explorer (recommended)

**SRA Explorer** (<https://sra-explorer.info/>) is a website that finds SRA datasets and gives you **ready-made download links** for the reads, plus the **metadata** table. The read files come from ENA (the European copy of the SRA), as normal `.fastq.gz` files.

**Step 1: search.**

1. Open <https://sra-explorer.info/>.
2. In **Search for:**, type a BioProject (e.g. `PRJNA…`), a run accession (`SRR…`), or keywords such as `Mycobacterium tuberculosis Ethiopia`.
3. Increase **Max Results** if you expect many runs, then search.

**Step 2: select runs.**

1. Tick the runs you want.
2. Click **Add to collection**.
3. Click **View saved datasets** (top right).

**Step 3: download the reads (FASTQ).**

1. Open the **FastQ Downloads** tab.
2. Copy the list under **Raw FastQ Download URLs**.
3. In the terminal, save the links in a file and download them:

```bash
cd ~/TB_Genomics_training
mkdir -p sra_downloads
cd sra_downloads
nano fastq_urls.txt          # paste the links, save with Ctrl+O, exit with Ctrl+X
wget -i fastq_urls.txt       # download every link in the file
ls -lh
cd ~/TB_Genomics_training
```

- `wget -i file` downloads every link listed in the file, one after another.
- The files are named `<accession>_1.fastq.gz` and `<accession>_2.fastq.gz`, the same pattern as our course files.

> **Alternative:** the same tab also offers **Bash script for downloading FastQ files**. Copy it into a file (e.g. `download.sh`) and run `bash download.sh`. That script gives the files longer, more descriptive names.

**Step 4: download the metadata.**

1. Open the **Full Metadata** tab.
2. Download the **TSV** file and save it as `sra_downloads/metadata.tsv`.

Look at it in the terminal or in Excel:

```bash
head -n 3 sra_downloads/metadata.tsv
cd sra_downloads
explorer.exe .               # double-click metadata.tsv, or open it in Excel
cd ~/TB_Genomics_training
```

The metadata tells you, for example, the sequencing instrument, library layout, and sample information. Keep it together with the reads.

### 2.4 Download with the SRA Toolkit (alternative)

You installed the SRA Toolkit on Day 1 (`sra_env`).

**Single sample:**

```bash
conda activate sra_env
cd ~/TB_Genomics_training/sra_downloads

prefetch SRRxxxxxxx
fasterq-dump --split-files SRRxxxxxxx
gzip SRRxxxxxxx_*.fastq

cd ~/TB_Genomics_training
```

**Batch:** put one accession per line in `accessions.txt`, then:

```bash
cd ~/TB_Genomics_training/sra_downloads

for acc in $(cat accessions.txt)
do
    prefetch $acc
    fasterq-dump --split-files $acc
    gzip ${acc}_*.fastq
done

cd ~/TB_Genomics_training
```

Replace `SRRxxxxxxx` with a real run accession.

> **Reminder:** the course files `SRR001`…`SRR008` are already in `raw_reads/`. They are placeholder names and cannot be downloaded.

### 2.5 Download the H37Rv reference (`NC_000962.3`)

We need two formats:

- **FASTA**: the sequence only
- **GenBank**: sequence + gene annotation (Snippy uses it to name the gene for each variant)

```bash
cd ~/TB_Genomics_training/reference

curl -L -o H37Rv.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000962.3&rettype=fasta&retmode=text"

curl -L -o H37Rv.gbk "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000962.3&rettype=gbwithparts&retmode=text"

ls -lh
```

**Open and check the downloads:**

```bash
head -n 2 H37Rv.fasta            # FASTA: header line starts with >NC_000962.3
grep -c ">" H37Rv.fasta          # number of sequences: 1
less H37Rv.gbk                   # GenBank: scroll with Space, quit with q
grep -c "  CDS  " H37Rv.gbk      # number of annotated genes
cd ~/TB_Genomics_training
```

---

## 3. Read processing with fastp

`fastp` removes adapters, trims low-quality bases, drops poor reads, and writes an HTML report (for you) and a JSON report (for programs).

<details>
<summary><b>Science and parameters: read QC and trimming with fastp (click to expand)</b></summary>

**Base quality: the Phred score.** For every base, the sequencer estimates the chance that it is wrong, and stores it as a **Phred quality score**:

> Q = −10 × log₁₀(P<sub>error</sub>)

| Q | Error probability | Accuracy |
|---|-------------------|----------|
| 10 | 1 in 10 | 90% |
| 20 | 1 in 100 | 99% |
| 30 | 1 in 1,000 | 99.9% |
| 40 | 1 in 10,000 | 99.99% |

In the FASTQ file each Q is written as one character (ASCII code = Q + 33, "Phred+33"), so `I` = Q40 and `#` = Q2. The **Q30 rate** is the % of bases with Q ≥ 30, a standard measure of run quality.

**Why quality drops along the read.** On Illumina machines, millions of copies of each fragment are read in step. Over many cycles some copies fall behind or run ahead (*phasing*), so the signal gets noisier and quality usually drops towards the 3′ end of the read.

**Adapters.** Adapters are short synthetic sequences attached to every fragment so the sequencer can read it. If a fragment is **shorter than the read length**, the sequencer reads through the fragment and into the adapter. Adapter bases don't exist in the TB genome, so if they're left in, they cause mismatches, poor mapping and **false variants**.

- For paired-end data, fastp finds adapters by **overlap analysis**: when the insert is shorter than the reads, R1 and the reverse complement of R2 overlap, and anything beyond the overlap is adapter. The minimum overlap is 30 bp by default (`--overlap_len_require`).
- `--detect_adapter_for_pe` adds **sequence-based** detection on top, which finds slightly more adapters.

**Poly-G tails.** Two-colour Illumina instruments (NextSeq, NovaSeq) read "no signal" as G, so reads can end in runs of false Gs. fastp trims these automatically for data from those instruments (`-g` forces it).

**Read filtering.** fastp removes a read pair if a read fails any of these (defaults from `fastp --help`, version 1.4.0):

| Option | Meaning | Default |
|--------|---------|---------|
| `-q` | a base is "qualified" if its quality is at least this | 15 |
| `-u` | max % of unqualified bases allowed in a read | 40 |
| `-n` | max number of `N` bases in a read | 5 |
| `-l` | minimum read length after trimming | 15 |
| `-e` | minimum average quality of a read (0 = off) | 0 |

**Sliding-window trimming** (off by default). fastp moves a window (size `-W`, default 4) along the read and trims where the mean quality falls below `-M` (default 20):

| Option | Direction |
|--------|-----------|
| `-5` / `--cut_front` | from the 5′ end inwards |
| `-3` / `--cut_tail` | from the 3′ end inwards |
| `-r` / `--cut_right` | from 5′ to 3′; cut everything after the first bad window |

**Duplication.** PCR during library preparation can copy the same fragment many times. A high duplication rate means **low library complexity** (fewer unique fragments than the read count suggests). fastp reports the rate; `--dedup` would remove duplicates, but we keep the default (report only).

**Reading the report.** Good bacterial WGS data typically shows: most reads kept after filtering, a high Q30 rate, few adapters, and no major quality drop. Treat these as guidelines, not fixed rules.

**All options used today:**

| Option | Meaning |
|--------|---------|
| `-i`, `-I` | input R1, R2 |
| `-o`, `-O` | output R1, R2 |
| `-h`, `-j` | HTML and JSON reports |
| `--detect_adapter_for_pe` | sequence-based adapter detection for paired-end reads |
| `-w` | worker threads (default 3) |

</details>

### 3.1 Single sample

```bash
conda activate fastp_env
cd ~/TB_Genomics_training

fastp -i raw_reads/SRR001_1.fastq.gz \
      -I raw_reads/SRR001_2.fastq.gz \
      -o results/fastp/SRR001_1.trimmed.fastq.gz \
      -O results/fastp/SRR001_2.trimmed.fastq.gz \
      -h results/fastp/SRR001.fastp.html \
      -j results/fastp/SRR001.fastp.json \
      --detect_adapter_for_pe \
      -w $THREADS \
      2> results/fastp/SRR001.fastp.log
```

- `\` at the end of a line means "the command continues on the next line".
- `2> file` saves fastp's screen summary in a log file.

### 3.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "fastp: $sample"
    fastp -i raw_reads/${sample}_1.fastq.gz \
          -I raw_reads/${sample}_2.fastq.gz \
          -o results/fastp/${sample}_1.trimmed.fastq.gz \
          -O results/fastp/${sample}_2.trimmed.fastq.gz \
          -h results/fastp/${sample}.fastp.html \
          -j results/fastp/${sample}.fastp.json \
          --detect_adapter_for_pe \
          -w $THREADS \
          2> results/fastp/${sample}.fastp.log
done

ls results/fastp
```

### 3.3 Open the outputs

**HTML report (browser):**

```bash
cd results/fastp
explorer.exe .
cd ~/TB_Genomics_training
```

Double-click `SRR001.fastp.html`. Look at: reads before/after filtering, Q30 rate, adapters, quality along the read, duplication rate.

**Log file (text):**

```bash
cat results/fastp/SRR001.fastp.log
grep "reads passed filter" results/fastp/SRR001.fastp.log
```

**JSON report (text for programs):**

```bash
python3 -m json.tool results/fastp/SRR001.fastp.json | less
```

**Trimmed reads (`.fastq.gz`):**

```bash
zcat results/fastp/SRR001_1.trimmed.fastq.gz | head -n 8
```

**Batch: reads that passed the filter, for every sample:**

```bash
for sample in $(cat samples.txt)
do
    echo $sample $(grep "reads passed filter" results/fastp/${sample}.fastp.log)
done
```

---

## 4. Kraken2: taxonomic classification

Kraken2 assigns each read to a taxon (species, genus, …). We use it to check **what % of reads come from the *M. tuberculosis* complex (MTBC)**, and whether anything else (contamination) is present.

> **Kraken2 is not run during this course.** It needs a large reference database that is loaded into memory (RAM), more than a normal laptop has (see the science section below). Instead, we **read and interpret a real Kraken2 report** from an Ethiopian TB isolate, `ET-2`. The commands are shown so you know how the report was made.

<details>
<summary><b>Science and parameters: taxonomic classification with Kraken2 (click to expand)</b></summary>

### Why check the species at all?

Before calling variants, we must be sure the reads come from *M. tuberculosis*. A culture can be contaminated (skin or environmental bacteria, non-tuberculous mycobacteria, human DNA), or a laboratory can mix up samples. Contaminating reads can map to H37Rv by chance and create **false SNPs**, which in turn create false resistance calls and false transmission links.

### k-mers and minimizers

- A **k-mer** is a piece of sequence of length *k*. A 150 bp read contains 150 − *k* + 1 overlapping k-mers (116 of them when *k* = 35).
- To save memory, Kraken2 stores a shorter representative of each k-mer, called a **minimizer**, instead of the whole k-mer.

### How the database is built

1. Kraken2 takes a large set of reference genomes (bacteria, archaea, viruses, human, …).
2. Every minimizer is linked to the taxon it comes from.
3. If the same minimizer occurs in several taxa, it is linked to their **lowest common ancestor (LCA)**. For example, a minimizer found in every *Mycobacterium* species is linked to the genus *Mycobacterium*, not to any one species.

The result is a big table of minimizer → taxon, plus the NCBI taxonomy tree.

### How a read is classified

1. Kraken2 looks up every minimizer of the read in the table.
2. Each hit "votes" for a taxon in the tree.
3. Kraken2 follows the **root-to-leaf path** in the tree that collects the most votes, and assigns the read to the deepest taxon on that path.
4. With `--paired`, the minimizers of **both mates** are pooled, so the pair gets a single classification (one count in the report).
5. Reads with too few hits stay **unclassified**.

### Why reads stop at "Mycobacterium tuberculosis complex"

Members of the MTBC (*M. tuberculosis*, *M. africanum*, *M. bovis*, *M. canettii*, *M. orygis*, …) are over 99% identical at the DNA level. Most of their minimizers are shared, so they are linked to the **complex**, not to a species. That's why, in a clean TB sample, most reads are assigned **directly** to the MTBC node, and only a few reach "species" or "strain" level.

The species and strain lines underneath the MTBC are mostly **noise**: a handful of reads that happen to match a minimizer seen in only one database genome. They do **not** mean the patient has *M. bovis* BCG, *M. canettii* or 80 different strains. Always judge a TB sample at the **MTBC level** (the clade total).

### Databases and computer memory (RAM)

Kraken2 loads the whole database into RAM before classifying (unless `--memory-mapping` is used, which is much slower). The ready-made databases at <https://benlangmead.github.io/aws-indexes/k2> (October 2026 release) include:

| Database | Contains | Index size (≈ RAM needed) |
|----------|----------|---------------------------|
| Standard | archaea, bacteria, viruses, human, vector sequences | about 109 GB |
| Standard-16 | Standard, capped at 16 GB | about 15 GB |
| Standard-8 | Standard, capped at 8 GB | about 7.5 GB |
| PlusPF | Standard + protozoa + fungi | about 116 GB |

The capped databases ("-8", "-16") fit in less memory, but are smaller "at the expense of some sensitivity and accuracy" (from the database page). A typical training laptop (8–16 GB RAM, part of it used by Windows) can't run the Standard database, and even Standard-8 is borderline. That's why Kraken2 is run on a server and we only interpret the report.

### Parameters

| Option | Meaning | Default |
|--------|---------|---------|
| `--db` | database folder | required |
| `--threads` | number of CPU threads | 1 |
| `--paired` | the two files are mates of the same fragments | off |
| `--gzip-compressed` | input files are gzipped | off |
| `--confidence` | fraction of a read's minimizers that must support the assigned taxon (0–1). Higher = fewer, more reliable assignments | 0.0 |
| `--minimum-hit-groups` | minimum number of hit groups needed to classify a read | see `kraken2 --help` |
| `--memory-mapping` | don't load the database into RAM (slow, but needs less memory) | off |
| `--report` | write the per-taxon summary report: **the file we interpret** | |
| `--output` | per-read classification (one line per read; very large). `/dev/null` throws it away | |

### The report format

The report is a tab-separated table with one line per taxon, indented to show the tree:

| Column | Name | Meaning |
|--------|------|---------|
| 1 | percentage | % of **all** reads (including unclassified) in this clade |
| 2 | clade reads | reads assigned to this taxon **plus everything below it** |
| 3 | direct reads | reads assigned to **exactly** this taxon |
| 4 | rank code | `U` unclassified, `R` root, `D` domain, `K` kingdom, `P` phylum, `C` class, `O` order, `F` family, `G` genus, `S` species. A number means a rank in between, e.g. `G1` = one level below genus (MTBC is a "species group"), `S1` = strain level |
| 5 | taxonomy ID | NCBI Taxonomy ID; MTBC = **77643** |
| 6 | name | scientific name, indented by depth in the tree |

**Clade vs direct reads.** Column 2 always includes column 3 plus all the taxa below. For example, the MTBC line in ET-2 has 3,582,043 clade reads but 3,499,421 direct reads: the other 82,622 were placed on lines below the MTBC (species and strains).

### How to judge a TB sample

| What you see | Interpretation |
|--------------|----------------|
| MTBC is by far the largest clade; other bacteria are tiny (< 1%) | clean TB sample |
| Unclassified 5–20% with a high MTBC % | common: database gaps and low-quality reads. Not contamination by itself |
| A non-MTBC species with a large % (e.g. > 5–10% of reads) | likely contamination or a mixed culture. Check the coverage (Day 2) and SNPs carefully |
| Many human reads (*Homo sapiens*) | DNA from the patient sample (common when sequencing directly from sputum) |
| MTBC far below expectations, mostly unclassified | poor-quality run or very unusual organism; investigate |

There is no single official cut-off. Agree one for your laboratory (see Section 8.1), and apply it consistently.

### Related tools

- **Bracken** re-estimates species abundances from a Kraken2 report.
- **KrakenTools** (e.g. `extract_kraken_reads.py`) can pull out the reads of one taxon, for example to remove contamination.

</details>

### 4.1 How the report was made (reference only, not run in the course)

**Single sample:**

```bash
conda activate kraken2_env

kraken2 --db /path/to/kraken2_db \
        --threads $THREADS \
        --paired \
        --gzip-compressed \
        --report results/kraken2/SRR001.k2report \
        --output /dev/null \
        results/fastp/SRR001_1.trimmed.fastq.gz results/fastp/SRR001_2.trimmed.fastq.gz
```

**Batch:**

```bash
for sample in $(cat samples.txt)
do
    kraken2 --db /path/to/kraken2_db \
            --threads $THREADS \
            --paired \
            --gzip-compressed \
            --report results/kraken2/${sample}.k2report \
            --output /dev/null \
            results/fastp/${sample}_1.trimmed.fastq.gz results/fastp/${sample}_2.trimmed.fastq.gz
done
```

### 4.2 The example report: ET-2

The example report is in the course repository at `example_data/kraken2/ET-2.kraken2.report.txt`. Copy it into your results folder:

```bash
cd ~/TB_Genomics_training
cp example_data/kraken2/ET-2.kraken2.report.txt results/kraken2/
```

Here are the most important lines (the full file has more than 1,300 lines, one per taxon; `...` marks lines left out):

```text
 11.06   463526   463526   U   0        unclassified
 88.94  3727918       48   R   1        root
 88.94  3727870      124   R1  131567     cellular organisms
 88.93  3727638     8144   D   2            Bacteria
 ...
 88.23  3698048    19655   F   1762                   Mycobacteriaceae
 87.75  3678147    94598   G   1763                     Mycobacterium
 85.46  3582043  3499421   G1  77643                      Mycobacterium tuberculosis complex
  1.83    76514    68494   S   1773                         Mycobacterium tuberculosis
  0.02      981      717   S1  1765                           Mycobacterium tuberculosis variant bovis
  0.01      264      251   S2  33892                            Mycobacterium tuberculosis variant bovis BCG
 ...
  0.14     6060     4836   S   78331                        Mycobacterium canetti
  0.00       27       27   S   1305738                      Mycobacterium orygis
 ...
  0.00      207      101   G1  2993898                    Mycobacterium ulcerans group
  0.00      176      176   S   1778                       Mycobacterium gordonae
 ...
  0.01      372        0   O   85011                Kitasatosporales
  0.01      351       45   G   1883                     Streptomyces
 ...
  0.01      307        6   P   1224           Pseudomonadota
 ...
  0.00       53        0   D   2759       Eukaryota
  0.00       53       53   S   9606         ...  Homo sapiens
```

### 4.3 Reading the ET-2 report step by step

**1. How many reads were classified?**

- Unclassified: 463,526 reads (11.06%)
- Classified (root): 3,727,918 reads (88.94%)
- Total: 463,526 + 3,727,918 = **4,191,444** read pairs

**2. How much is MTBC?**

- The MTBC clade has 3,582,043 reads = **85.46% of all reads**.
- As a share of the **classified** reads: 3,582,043 ÷ 3,727,918 = **96.1%**.

**3. Where do the MTBC reads sit?**

- 3,499,421 reads (97.7% of the MTBC reads) are assigned **directly** to the MTBC node. As explained in the science section, this is normal: MTBC members are too similar to separate.
- The species/strain lines below (*M. tuberculosis* 1.83%, *M. bovis* 0.02%, BCG 0.01%, *M. canettii* 0.14%, *M. orygis* < 0.01%, and dozens of named strains) are **noise from shared k-mers**, not evidence of several organisms.

**4. Is there contamination?**

| Other taxon | Reads | Interpretation |
|-------------|-------|----------------|
| Other mycobacteria (e.g. *M. ulcerans* group, *M. gordonae*) | a few hundred | tiny; shared mycobacterial k-mers |
| *Streptomyces* (Actinomycetota) | 351 | tiny; related high-GC bacteria share k-mers |
| Pseudomonadota (all) | 307 | tiny |
| *Homo sapiens* | 53 | trace of human DNA |

All non-MTBC taxa together are well below 1% of the reads.

**5. Conclusion:** ET-2 is a **clean MTBC sample**. The 11% unclassified reads are typical and don't indicate contamination.

### 4.4 Open the outputs

The report is a **tab-separated text file**.

**Scroll through the whole report:**

```bash
less results/kraken2/ET-2.kraken2.report.txt
```

**The key lines:**

```bash
grep "Mycobacterium tuberculosis complex" results/kraken2/ET-2.kraken2.report.txt
grep "unclassified" results/kraken2/ET-2.kraken2.report.txt
grep "Homo sapiens" results/kraken2/ET-2.kraken2.report.txt
```

**The 15 largest groups (sorted by column 1, the %):**

```bash
sort -nr results/kraken2/ET-2.kraken2.report.txt | head -n 15
```

**Species-level lines only, largest first:**

```bash
grep -P "\tS\t" results/kraken2/ET-2.kraken2.report.txt | sort -nr | head -n 10
```

`grep -P "\tS\t"` keeps lines where a column is exactly `S` (the rank code for species).

**Open in Excel:** Excel can read the tab-separated report directly (Data → From Text/CSV):

```bash
cd results/kraken2
explorer.exe .
cd ~/TB_Genomics_training
```

**Batch: if you have reports for all your samples** (named `<sample>.k2report`), print the MTBC % for each:

```bash
for sample in $(cat samples.txt)
do
    echo $sample $(grep "Mycobacterium tuberculosis complex" results/kraken2/${sample}.k2report | cut -f1)
done
```

### Exercise 4.1

Using the ET-2 report:

1. What % of reads are unclassified? Is this a problem?
2. Which non-MTBC **genus** has the most reads? (Hint: `grep -P "\tG\t"`.)
3. Would you continue the analysis with this sample? Why?

<details>
<summary>Solution</summary>

```bash
grep "unclassified" results/kraken2/ET-2.kraken2.report.txt
grep -P "\tG\t" results/kraken2/ET-2.kraken2.report.txt | sort -nr | head -n 5
```

1. 11.06%. On its own this is not a problem: with 85% MTBC, the unclassified reads are mostly database gaps and low-quality reads.
2. Apart from *Mycobacterium* itself, the largest genus is *Streptomyces* (351 reads, 0.01%), far too few to matter.
3. Yes: 85% MTBC (96% of classified reads) and only traces of other organisms. The sample is clean.

</details>

---

## 5. Snippy: variant calling

Snippy maps reads to the reference, calls variants and annotates them, all in one command.

<details>
<summary><b>Science and parameters: mapping and variant calling with Snippy (click to expand)</b></summary>

Snippy runs a chain of tools. The `snps.log` file shows every command it ran.

**Step 1: read mapping with BWA-MEM.** Each read is placed on the H37Rv genome where it fits best. BWA-MEM finds short exact matches (**seeds**) between the read and the reference, then **extends** them into a full alignment that allows a few mismatches and small gaps. For each read it records:

- the **position** on the reference
- the **CIGAR** string (how the read aligns, e.g. `150M` = 150 matching positions, `S` = soft-clipped bases)
- the **mapping quality (MAPQ)**: how confident the aligner is that the position is correct (see the Qualimap section)

Snippy then removes reads with too much **soft clipping** (`samclip`, `--maxsoft`). Heavily clipped reads often come from structural differences or contamination, and they cause false variants.

**Step 2: variant calling with FreeBayes.** At every position, FreeBayes looks at the bases of all reads covering it and calculates the probability of each possible genotype. Bacteria are **haploid** (one chromosome copy), so Snippy calls one allele per position, not heterozygous genotypes as in humans.

**Step 3: filtering.** A variant is kept only if it passes these filters (defaults from `snippy --help`, version 4.6.0):

| Option | Meaning | Default |
|--------|---------|---------|
| `--mapqual` | minimum read mapping quality used | 60 |
| `--basequal` | minimum base quality used | 13 |
| `--mincov` | minimum depth at the site | 10 |
| `--minfrac` | minimum fraction of reads supporting the variant (0 = automatic) | 0 |
| `--minqual` | minimum variant QUAL score (VCF column 6) | 100 |
| `--maxsoft` | maximum soft-clipping allowed per read | 10 |

`--mapqual 60` is strict on purpose. Reads in **repetitive regions** (e.g. the PE/PPE gene families and IS*6110* copies) map equally well to several places and get a low MAPQ. They are excluded, which avoids many false SNPs, but it also means variants inside repeats are **not detected**.

**Step 4: annotation with snpEff.** Using the genes in the GenBank file, each variant is described by its effect: `missense_variant c.1349C>T p.Ser450Leu` means DNA position 1349 of the gene changed C→T, so amino acid 450 changed from serine to leucine.

**Variant types in `snps.tab`:**

| Type | Meaning | Example |
|------|---------|---------|
| `snp` | one base changed | A → G |
| `mnp` | several neighbouring bases changed | AT → GC |
| `complex` | a mix of changes close together | |
| `ins` / `del` | bases inserted / deleted | |

**Limitations of reference-based mapping.** Genes **absent** from H37Rv can't be found. Large deletions in the sample (e.g. lineage-specific regions of difference) appear as **zero coverage**, not as variants.

**Other options used today:**

| Option | Meaning |
|--------|---------|
| `--cpus` | threads |
| `--outdir` | output folder |
| `--ref` | reference (FASTA or GenBank) |
| `--R1`, `--R2` | reads |
| `--force` | overwrite an existing output folder |
| `--quiet` | less screen output |

</details>

### 5.1 Single sample

```bash
conda activate snippy_env
cd ~/TB_Genomics_training

snippy --cpus $THREADS \
       --outdir results/snippy/SRR001 \
       --ref reference/H37Rv.gbk \
       --R1 results/fastp/SRR001_1.trimmed.fastq.gz \
       --R2 results/fastp/SRR001_2.trimmed.fastq.gz
```

> If the output folder already exists, Snippy stops. Add `--force` to overwrite it.

### 5.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "snippy: $sample"
    snippy --cpus $THREADS \
           --force \
           --outdir results/snippy/${sample} \
           --ref reference/H37Rv.gbk \
           --R1 results/fastp/${sample}_1.trimmed.fastq.gz \
           --R2 results/fastp/${sample}_2.trimmed.fastq.gz
done
```

Snippy takes a few minutes per sample. While it runs, look at the fastp reports.

### 5.3 Output files

```bash
ls results/snippy/SRR001
```

| File | Type | What it contains |
|------|------|-----------------|
| `snps.tab` | tab-separated table | **main table**: one variant per row, with gene and effect |
| `snps.csv` | comma-separated table | the same table, for Excel |
| `snps.html` | web page | the same table, for the browser |
| `snps.txt` | text | summary counts |
| `snps.vcf` | VCF | variants in standard format |
| `snps.bam` | BAM | reads aligned to H37Rv (used for coverage) |
| `snps.aligned.fa` | FASTA | reference with this sample's SNPs |
| `snps.log` | text | every command Snippy ran |

### 5.4 Open the outputs

**Summary counts (`.txt`):**

```bash
cat results/snippy/SRR001/snps.txt
```

`Variant-SNP` is the number of single-base SNPs. Lines such as `Variant-COMPLEX` or `Variant-DEL` appear only if found. `VariantTotal` is the sum of all of them.

**Variant table (`.tab`) in the terminal:**

```bash
column -t results/snippy/SRR001/snps.tab | less -S
```

**Variant table (`.csv`) in Excel and (`.html`) in the browser:**

```bash
cd results/snippy/SRR001
explorer.exe .               # double-click snps.csv or snps.html
cd ~/TB_Genomics_training
```

**VCF:**

```bash
grep -v "##" results/snippy/SRR001/snps.vcf | less -S
```

**BAM (binary: always open it with samtools).** Samtools is also installed inside `snippy_env`:

```bash
samtools view results/snippy/SRR001/snps.bam | head -n 3
samtools flagstat results/snippy/SRR001/snps.bam
```

**FASTA:**

```bash
grep ">" results/snippy/SRR001/snps.aligned.fa
head -n 3 results/snippy/SRR001/snps.aligned.fa
```

**Search the table**, for example for *rpoB* (the rifampicin resistance gene):

```bash
grep rpoB results/snippy/SRR001/snps.tab
```

> A variant in a resistance gene is **not** automatically a resistance call: many are harmless lineage markers. Resistance prediction is on Day 4.

**Batch: number of SNPs for every sample:**

```bash
for sample in $(cat samples.txt)
do
    echo $sample $(grep "Variant-SNP" results/snippy/${sample}/snps.txt)
done
```

---

## 6. Coverage with Samtools

- **Depth:** the average number of reads covering each base (e.g. 80×)
- **Breadth:** the % of the genome that is covered

<details>
<summary><b>Science and parameters: depth and breadth of coverage (click to expand)</b></summary>

**Expected depth.** The average depth can be estimated before mapping:

> mean depth ≈ (number of reads × read length) ÷ genome size

For example, 1,000,000 read pairs × 2 × 150 bp ÷ 4,411,532 bp ≈ **68×**.

**Why breadth matters as much as depth.** Reads don't land perfectly evenly. Under a simple random (Poisson) model, the fraction of the genome with **zero** reads is about e<sup>−depth</sup>, so it is tiny at 30× and above. In practice coverage is less even (GC bias, repeats, deletions in the sample), so we measure breadth directly: the % of the genome at ≥ 10×.

**Why 10×?** Snippy needs at least 10 reads (`--mincov 10`) to call a variant. Positions below 10× can't be called confidently and are masked on Day 3. The "% genome ≥ 10×" therefore tells you how much of the genome is **usable**.

**What samtools counts.** By default, `samtools depth` and `samtools coverage` ignore unmapped, secondary, QC-failed and duplicate-flagged reads. Useful options:

| Command / option | Meaning | Default |
|------------------|---------|---------|
| `samtools coverage` | one summary line per chromosome | |
| `samtools depth` | depth at each position | |
| `-a` | also print positions with 0 depth (**needed for a correct mean**) | off |
| `-q` | minimum base quality to count a base | 0 |
| `-Q` | minimum mapping quality to count a read | 0 |

> The BAM file from Snippy contains reads of all mapping qualities, but Snippy only *uses* MAPQ ≥ 60 for calling. Add `-Q 60` to `samtools depth` to see the depth that Snippy actually used. Try both and compare.

**`samtools coverage` columns:** `numreads` (reads mapped), `covbases` (bases with ≥ 1 read), `coverage` (% of bases with ≥ 1 read), `meandepth`, `meanbaseq` (mean base quality), `meanmapq` (mean mapping quality).

</details>

### 6.1 Single sample

```bash
conda activate samtools_env
cd ~/TB_Genomics_training

samtools coverage results/snippy/SRR001/snps.bam > results/samtools/SRR001.coverage.txt
```

### 6.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "samtools: $sample"
    samtools coverage results/snippy/${sample}/snps.bam > results/samtools/${sample}.coverage.txt
done
```

### 6.3 Open the outputs

**The coverage table (tab-separated text):**

```bash
column -t results/samtools/SRR001.coverage.txt
```

```text
#rname     startpos  endpos   numreads  covbases  coverage  meandepth  meanbaseq  meanmapq
NC_000962  1         4411532  ...       ...       99.1      85.3       ...        ...
```

| Column | Meaning |
|--------|---------|
| `coverage` (column 6) | % of bases covered by at least one read |
| `meandepth` (column 7) | average depth |
| `meanmapq` (column 9) | average mapping quality |

**Depth at each position** (first 10 positions):

```bash
samtools depth -a results/snippy/SRR001/snps.bam | head
```

**Batch: % covered and mean depth for every sample:**

```bash
for sample in $(cat samples.txt)
do
    echo $sample $(tail -n 1 results/samtools/${sample}.coverage.txt | cut -f6,7)
done
```

`tail -n 1` skips the header line; `cut -f6,7` keeps columns 6 and 7.

---

## 7. Coverage with Qualimap

Qualimap makes a graphical coverage report from a BAM file.

<details>
<summary><b>Science and parameters: mapping quality and Qualimap (click to expand)</b></summary>

**Mapping quality (MAPQ).** For every aligned read, the aligner estimates the probability that the read is placed in the **wrong** position, and stores it as a Phred-scaled score:

> MAPQ = −10 × log₁₀(P<sub>wrong position</sub>)

| MAPQ | Probability the position is wrong | Meaning |
|------|-----------------------------------|---------|
| 0 | ≥ 50% | the read fits **equally well in two or more places** (a multi-mapper) |
| 10 | 10% | uncertain |
| 20 | 1% | fairly confident |
| 30 | 0.1% | confident |
| 60 | the maximum BWA-MEM reports | unique, confident placement |

Different aligners use the scale differently: BWA-MEM's maximum is 60, other aligners use other maxima.

**Why some regions have low MAPQ in TB.** The *M. tuberculosis* genome contains **repetitive DNA**:

- **IS*6110*:** an insertion sequence present in many copies (the number varies between strains)
- **PE/PPE gene families:** large families of similar, GC-rich genes that make up a substantial part of the genome's coding capacity
- other repeated elements, such as rRNA and other insertion sequences

A read from one copy of a repeat matches all copies equally, so it gets MAPQ ≈ 0. This is why many TB pipelines filter on MAPQ and mask repetitive regions.

**What Qualimap measures.** Qualimap `bamqc` reads the BAM file and reports:

| Section of the report | What it tells you | What to look for |
|-----------------------|-------------------|------------------|
| Reads / mapped reads | how many reads aligned to H37Rv | low % mapped → contamination or wrong organism |
| Duplication rate | % of reads at identical start positions | high → low library complexity |
| Insert size | distribution of fragment lengths (from read pairs) | one clear peak is normal |
| Mean / std coverage | average depth and its variability | high std → uneven coverage |
| Coverage across reference | depth along the genome, in windows | big dips or zero regions |
| Coverage histogram | how many bases have each depth | one peak around the mean |
| Genome fraction coverage | % of genome at ≥ 1×, 5×, 10×, … | breadth |
| Mapping quality histogram | distribution of MAPQ | most reads at MAPQ 60, a small peak at 0 (repeats) |
| GC content | GC distribution of the reads | should centre near the genome's GC (~65% for TB) |

**Regions of zero coverage can be biology, not a failure.** Many strains have **deletions relative to H37Rv** (regions of difference, RDs), some of them lineage-specific. These show up as sharp zero-coverage gaps in the coverage plot.

**Parameters:**

| Option | Meaning | Default |
|--------|---------|---------|
| `-bam` | input BAM | required |
| `-outdir` | output folder | |
| `-nt` | threads | 2 |
| `--java-mem-size` | memory for Java (e.g. `4G`) | |
| `-nw` | number of windows the genome is divided into for the coverage plot (4.4 Mb ÷ 400 ≈ 11 kb per window) | 400 |
| `-c` | mark chromosome limits on the plots | off |
| `-gff` | only analyse regions in this feature file (e.g. resistance genes) | off |
| `-sd` | skip duplicate reads | off |
| `-outformat` | `HTML` or `PDF` | HTML |

</details>

### 7.1 Single sample

```bash
conda activate qualimap_env
cd ~/TB_Genomics_training

qualimap bamqc \
    -bam results/snippy/SRR001/snps.bam \
    -outdir results/qualimap/SRR001 \
    -nt $THREADS \
    --java-mem-size=4G
```

### 7.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "qualimap: $sample"
    qualimap bamqc \
        -bam results/snippy/${sample}/snps.bam \
        -outdir results/qualimap/${sample} \
        -nt $THREADS \
        --java-mem-size=4G
done
```

> **If Qualimap fails:** with an out-of-memory error, use a smaller `--java-mem-size` (e.g. `2G`). With an error about a display or X11, type `unset DISPLAY` and try again.

### 7.3 Open the outputs

```bash
ls results/qualimap/SRR001
```

**HTML report (browser):**

```bash
cd results/qualimap/SRR001
explorer.exe .               # double-click qualimapReport.html
cd ~/TB_Genomics_training
```

Look at **Coverage across reference** (even, or big drops?), the **coverage histogram**, and the **mapping quality histogram**.

**Text summary:**

```bash
less results/qualimap/SRR001/genome_results.txt
grep "mean coverageData" results/qualimap/SRR001/genome_results.txt
grep ">= 10X" results/qualimap/SRR001/genome_results.txt
```

```text
     mean coverageData = 85.3X
     There is a 98.9% of reference with a coverageData >= 10X
```

**Batch: mean coverage and % at ≥ 10× for every sample:**

```bash
for sample in $(cat samples.txt)
do
    echo $sample
    grep "mean coverageData" results/qualimap/${sample}/genome_results.txt
    grep ">= 10X" results/qualimap/${sample}/genome_results.txt
done
```

---

## 8. Wrap-up: per-sample QC table

<details>
<summary><b>Science: why these QC metrics? (click to expand)</b></summary>

| Metric | Why it matters | What failure suggests |
|--------|----------------|-----------------------|
| Reads after trimming | enough data to cover the genome | failed library or run |
| Mean depth | enough reads per position to call variants confidently | needs more sequencing |
| % genome ≥ 10× | how much of the genome is usable for SNP calling | uneven coverage, deletions, or too little data |
| % reads MTBC | sample purity | contamination or mixed culture |
| Number of SNPs | depends on **lineage** (distance from H37Rv), so it is reported, not used to pass/fail | an extreme value can still flag contamination or a mixed sample |

**Why QC before downstream analysis?** Poor samples cause errors later: low coverage hides variants (missed resistance), contamination creates false variants (false clusters or false resistance), and on Day 3 a single poor sample removes positions from the alignment for **every** sample.

</details>

### 8.1 Pass/fail criteria

Agree on the cut-offs in class and fill them in:

| Metric | Source | PASS if |
|--------|--------|---------|
| Reads after trimming | fastp log | ≥ `____` |
| Mean depth | samtools | ≥ `____` × |
| % genome ≥ 10× | Qualimap | ≥ `____` % |
| % reads MTBC | Kraken2 report (when available) | ≥ `____` % |
| Number of SNPs | Snippy | *reported only* |

> **Discussion:** why is the SNP count not a pass/fail criterion? (Hint: H37Rv is lineage 4. How many SNPs would you expect for a lineage 4 strain compared with a lineage 3 or 7 strain? What might a *very* high count suggest?)

### 8.2 Build the table

Kraken2 was not run on the course samples, so the % MTBC is not in this table. When you have Kraken2 reports, check the MTBC % separately (Section 4).

This step only uses basic commands (`grep`, `cut`, `tail`, `tr`), so **no conda environment is needed**:

```bash
conda deactivate
cd ~/TB_Genomics_training

echo "sample reads_after_trim mean_depth pct_10x n_snps" > results/qc_summary/day2_qc_table.txt

for sample in $(cat samples.txt)
do
    reads=$(grep "reads passed filter" results/fastp/${sample}.fastp.log | cut -d' ' -f4)
    depth=$(tail -n 1 results/samtools/${sample}.coverage.txt | cut -f7)
    pct10=$(grep ">= 10X" results/qualimap/${sample}/genome_results.txt | tr -s ' ' | cut -d' ' -f5 | tr -d '%')
    snps=$(grep "Variant-SNP" results/snippy/${sample}/snps.txt | cut -f2)

    echo $sample $reads $depth $pct10 $snps >> results/qc_summary/day2_qc_table.txt
done
```

What each line does:

| Line | Takes from | How |
|------|------------|-----|
| `reads` | fastp log | the line "reads passed filter: 882306" → 4th word |
| `depth` | samtools coverage | last line, column 7 |
| `pct10` | Qualimap | the "≥ 10X" line, 5th word after squeezing spaces (`tr -s ' '`), without the `%` sign (`tr -d '%'`) |
| `snps` | Snippy | the "Variant-SNP" line, column 2 |

### 8.3 Open the outputs

**Terminal:**

```bash
column -t results/qc_summary/day2_qc_table.txt
```

**Excel:** make a CSV copy (replace spaces with commas), then open the folder:

```bash
tr ' ' ',' < results/qc_summary/day2_qc_table.txt > results/qc_summary/day2_qc_table.csv
cd results/qc_summary
explorer.exe .               # double-click day2_qc_table.csv
cd ~/TB_Genomics_training
```

### Exercise 8.1

1. In Excel, add a column **Status** and mark each sample **PASS** or **FAIL** using the cut-offs agreed in class (Section 8.1). Save it as `results/qc_summary/day2_qc_table_status.csv`.
2. Which samples FAIL, and why?
3. For each failing sample, decide: **re-sequence**, **re-culture**, or **use with caution**?

<details>
<summary>Discussion</summary>

- **Low depth or breadth, but high % MTBC:** usually not enough sequencing. **Re-sequence** the same library.
- **Low % MTBC:** contamination or the wrong organism. **Re-culture** or go back to the original sample.
- **Borderline:** may be fine for lineage typing, but not for transmission analysis, where every SNP counts.

</details>

---

## 9. Cheat sheet

| Task | Command |
|------|---------|
| Activate a tool's environment | `conda activate fastp_env` (or `snippy_env`, `samtools_env`, `qualimap_env`, `sra_env`) |
| List environments | `conda env list` |
| Batch loop | `for sample in $(cat samples.txt); do ...; done` |
| Download links from a file | `wget -i fastq_urls.txt` |
| Trim and QC | `fastp -i R1 -I R2 -o out1 -O out2 -h x.html -j x.json` |
| % MTBC | `grep "Mycobacterium tuberculosis complex" x.k2report` |
| Call variants | `snippy --cpus 4 --outdir out --ref H37Rv.gbk --R1 r1 --R2 r2` |
| Coverage summary | `samtools coverage snps.bam` |
| Qualimap report | `qualimap bamqc -bam snps.bam -outdir dir` |
| Open a folder in Windows | `explorer.exe .` |
| View a table | `column -t file \| less -S` |
| View a CSV | `column -t -s, file.csv \| less -S` |
| View JSON | `python3 -m json.tool file.json \| less` |
| View a BAM | `samtools view file.bam \| head` |

---

**Previous:** [← Day 1](#day-1--basic-linux-syntax) | **Next:** [Day 3 →](#day-3--alignment-snp-distances--phylogeny)

# Day 3 – Alignment, SNP Distances & Phylogeny

## Learning Objectives

By the end of this day you will be able to:

- Generate consensus genomes
- Create a whole-genome alignment of variable sites
- Calculate pairwise SNP distances
- Build a maximum-likelihood phylogeny with IQ-TREE
- Visualise the tree


## Schedule

| Time | Session | Content |
|------|---------|---------|
| 09:00 – 10:30 | Session 1 | Sections 1–4: set-up, low-coverage masking, consensus genomes |
| 10:30 – 10:50 | *Tea break* | |
| 10:50 – 13:00 | Practice | Sections 5–6: SNP alignment (snp-sites) and SNP distances (snp-dists) |
| 13:00 – 14:00 | *Lunch* | |
| 14:00 – 15:30 | Practice | Section 7: phylogeny with IQ-TREE |
| 15:30 – 15:45 | *Break* | |
| 15:45 – 16:45 | Practice | Sections 8–9: viewing the tree; exercises |

---

## The pipeline at a glance

```text
 results/snippy/<sample>/snps.bam + snps.vcf.gz          (from Day 2)
        │
        ├──► bedtools ──► results/bedtools/<sample>.lowcov.bed   (positions to mask)
        ▼
     bcftools ─────────► results/bcftools/<sample>.consensus.fasta
        │  join all genomes + H37Rv
        ▼
     snp-sites ────────► results/snp-sites/core.aln        (variable sites only)
        │
        ├──► snp-dists ─► results/snp-dists/snp_distances.tsv
        ▼
     IQ-TREE ──────────► results/iqtree/core.treefile
        │
        ▼
     iTOL / FigTree       view, root and annotate the tree

 seqkit: checks the FASTA files at each step  ──► results/seqkit/
```

---

## Contents

1. [Set-up](#1-set-up-1)
2. [Why consensus genomes?](#2-why-consensus-genomes)
3. [bedtools: finding low-coverage positions](#3-bedtools-finding-low-coverage-positions)
4. [bcftools: consensus genomes](#4-bcftools-consensus-genomes)
5. [snp-sites: whole-genome SNP alignment](#5-snp-sites-whole-genome-snp-alignment)
6. [snp-dists: SNP distance matrix](#6-snp-dists-snp-distance-matrix)
7. [IQ-TREE: maximum-likelihood phylogeny](#7-iq-tree-maximum-likelihood-phylogeny)
8. [Visualising the tree](#8-visualising-the-tree)
9. [Day 3 exercises](#9-day-3-exercises)
10. [Cheat sheet](#10-cheat-sheet)

---

## 1. Set-up

### 1.1 Install the Day 3 tools (one environment per tool)

```bash
mamba create -n bedtools_env -y bedtools
mamba create -n bcftools_env -y bcftools
mamba create -n seqkit_env   -y seqkit
mamba create -n snpsites_env -y snp-sites
mamba create -n snpdists_env -y snp-dists
mamba create -n iqtree_env   -y iqtree
```

Check:

```bash
conda activate bedtools_env
bedtools --version
conda deactivate

conda activate bcftools_env
bcftools --version
conda deactivate

conda activate seqkit_env
seqkit version
conda deactivate

conda activate snpsites_env
snp-sites -V
conda deactivate

conda activate snpdists_env
snp-dists -v
conda deactivate

conda activate iqtree_env
iqtree3 --version
conda deactivate
```

> **IQ-TREE version note:** the bioconda `iqtree` package now installs **IQ-TREE 3**, and the command is `iqtree3`. Older tutorials use `iqtree2` or `iqtree`, and some older options (e.g. `-bb` instead of `-B`).
>
> **Why no MAFFT?** Our consensus genomes are all built on H37Rv coordinates, so they are **already aligned** position by position. MAFFT is for sequences with different coordinates and would be slow and unnecessary here.

### 1.2 Results folders

```bash
cd ~/TB_Genomics_training
mkdir -p results/bedtools results/bcftools results/seqkit results/snp-sites results/snp-dists results/iqtree
THREADS=4
cat samples.txt          # the sample list from Day 1
```

---

## 2. Why consensus genomes?

Snippy gave us, per sample, a **list of differences** from H37Rv. To compare samples with each other, we need each sample as a **full genome**, so that, for example, position 761,155 can be compared across all samples.

A **consensus genome** is H37Rv with the sample's SNPs applied, and with **unreliable positions replaced by `N`**. If we left the H37Rv base at a position with too few reads, the sample would look like the reference there, which could hide a real difference.

---

## 3. bedtools: finding low-coverage positions

We make a BED file listing every region with depth **below 10** for each sample.

<details>
<summary><b>Science and parameters: why and how we mask low-coverage positions (click to expand)</b></summary>

**The problem.** A consensus genome starts as a copy of H37Rv, and the sample's variants are written into it. At a position with **no or too few reads**, there's no evidence for any base. If we left the H37Rv base there, the sample would *look* identical to H37Rv at that position, which we can't support.

**The consequence for transmission analysis.** Imagine two samples that really differ at a position, but one has only 2 reads there. Without masking, the low-depth sample shows the reference base and the difference may be lost. Masking with `N` ("unknown") is the honest answer, and unknown positions are left out of the comparison in the next steps.

**Why depth < 10?** It's the same threshold Snippy uses for calling variants (`--mincov 10`). Snippy could not call a variant at a position below 10×, so we don't trust the reference base there either.

**What `bedtools genomecov -bga` does.** It reads the BAM file and writes the depth for **every** stretch of the genome, joining neighbouring positions with the same depth into one line (a *bedGraph* file):

```text
NC_000962   0     2     3
NC_000962   2     8     4
NC_000962   8     15    5
```

This means: positions 1–2 have depth 3, positions 3–8 depth 4, and so on. `-bga` also includes regions with **zero** reads, which is important because those must be masked too.

**The BED format.** A BED file lists regions as `chromosome  start  end`. Starts are **0-based** and ends are 1-based, so the first base of a chromosome is written `chr 0 1`. bedtools already writes coordinates this way, so no conversion is needed.

**Options used:**

| Command / option | Meaning |
|------------------|---------|
| `bedtools genomecov` | calculate genome coverage |
| `-ibam` | input BAM file |
| `-bga` | report depth for every region in bedGraph format, including zero-depth regions |
| `grep -P "\t[0-9]$"` | keep lines ending in a tab followed by one digit (depth 0–9) |
| `cut -f1-3` | keep columns 1–3 (chromosome, start, end) |

</details>

### 3.1 Single sample

```bash
conda activate bedtools_env
cd ~/TB_Genomics_training

bedtools genomecov -ibam results/snippy/SRR001/snps.bam -bga > results/bedtools/SRR001.coverage.bedgraph

grep -P "\t[0-9]$" results/bedtools/SRR001.coverage.bedgraph | cut -f1-3 > results/bedtools/SRR001.lowcov.bed
```

1. `bedtools genomecov -bga` writes every region of the genome with its depth: chromosome, start, end, depth.
2. `grep -P "\t[0-9]$"` keeps the lines whose last column (the depth) is a **single digit, 0–9**, which means depth **below 10**.
3. `cut -f1-3` keeps the first three columns (chromosome, start, end): a BED file.

### 3.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "low-coverage regions: $sample"
    bedtools genomecov -ibam results/snippy/${sample}/snps.bam -bga > results/bedtools/${sample}.coverage.bedgraph
    grep -P "\t[0-9]$" results/bedtools/${sample}.coverage.bedgraph | cut -f1-3 > results/bedtools/${sample}.lowcov.bed
done
```

### 3.3 Open the outputs

Both files are **tab-separated text**.

```bash
head results/bedtools/SRR001.coverage.bedgraph     # chromosome, start, end, depth
head results/bedtools/SRR001.lowcov.bed            # chromosome, start, end
wc -l results/bedtools/SRR001.lowcov.bed           # number of low-coverage regions
```

**Batch: number of low-coverage regions per sample:**

```bash
wc -l results/bedtools/*.lowcov.bed
```

> **Optional: masking repetitive regions.** Many TB pipelines also mask regions where short reads map unreliably (PE/PPE genes, mobile elements). If you have such a BED file, add it to each sample's mask with `cat`. Its first column must use the **same chromosome name** as the BAM (`samtools view -H snps.bam | grep SQ` shows it).

---

## 4. bcftools: consensus genomes

<details>
<summary><b>Science and parameters: VCF files and consensus genomes (click to expand)</b></summary>

**The VCF format.** A VCF (Variant Call Format) file has header lines starting with `##`, one column-header line starting with `#CHROM`, and then one line per variant:

| Column | Meaning | Example |
|--------|---------|---------|
| CHROM | chromosome | `NC_000962` |
| POS | position (1-based) | `761155` |
| ID | variant ID (often `.`) | `.` |
| REF | reference base(s) | `C` |
| ALT | alternative base(s) in the sample | `T` |
| QUAL | Phred-scaled confidence in the variant | `950.3` |
| FILTER | whether it passed filters | `PASS` |
| INFO | extra information (depth, annotation, …) | `DP=31;...` |
| FORMAT + sample | per-sample values (genotype `GT`, depth `DP`, …) | `GT:DP 1:31` |

**Compressed and indexed VCFs.** `bcftools consensus` needs a VCF compressed with **bgzip** (`-Oz`, a block-wise gzip that allows jumping to a position) and an **index** (`bcftools index`, `.csi` file). The index lets tools find variants in a region without reading the whole file.

**Why remove insertions and deletions?** Every consensus genome must keep exactly the **same length and coordinates** as H37Rv, so that position *n* means the same thing in every genome. An insertion or deletion would shift every position after it. `strlen(REF)==strlen(ALT)` keeps SNPs and same-length multi-base substitutions (`mnp`, many `complex` variants) and drops length-changing ones. Indels can still be important (for example in some resistance genes), but they are analysed separately, not in the SNP alignment.

**How `bcftools consensus` works.** It reads the reference, replaces each position listed in the VCF with the ALT allele, and replaces every position in the mask BED with `N`. Because Snippy calls haploid genotypes, each variant has a single allele and no choice between alleles is needed.

**Options used:**

| Option | Meaning |
|--------|---------|
| `bcftools view -i EXPR` | keep records where EXPR is true |
| `-Oz -o file` | write bgzip-compressed VCF to file |
| `bcftools index -f` | create (or overwrite, `-f`) the index |
| `bcftools consensus -f ref.fa` | reference FASTA to start from |
| `-m mask.bed` | positions to replace with `N` |

</details>

### 4.1 Single sample

```bash
conda activate bcftools_env
cd ~/TB_Genomics_training
```

**Step 1: keep only variants that don't change the genome length.**

```bash
bcftools view -i 'strlen(REF)==strlen(ALT)' results/snippy/SRR001/snps.vcf.gz -Oz -o results/bcftools/SRR001.subs.vcf.gz
bcftools index -f results/bcftools/SRR001.subs.vcf.gz
```

`-i 'strlen(REF)==strlen(ALT)'` means "include a variant only if the REF and ALT alleles have the same length". This keeps SNPs and same-length substitutions, and removes insertions and deletions.

**Step 2: build the consensus genome.**

```bash
echo ">SRR001" > results/bcftools/SRR001.consensus.fasta

bcftools consensus -f results/snippy/SRR001/ref.fa -m results/bedtools/SRR001.lowcov.bed results/bcftools/SRR001.subs.vcf.gz | grep -v ">" >> results/bcftools/SRR001.consensus.fasta
```

- `echo ">SRR001"` writes the header line, so the genome is named after the sample.
- `-f` = reference, `-m` = mask (these positions become `N`).
- `grep -v ">"` drops the reference's own header, and `>>` adds the sequence below our header.

### 4.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "consensus: $sample"

    bcftools view -i 'strlen(REF)==strlen(ALT)' results/snippy/${sample}/snps.vcf.gz -Oz -o results/bcftools/${sample}.subs.vcf.gz
    bcftools index -f results/bcftools/${sample}.subs.vcf.gz

    echo ">${sample}" > results/bcftools/${sample}.consensus.fasta
    bcftools consensus -f results/snippy/${sample}/ref.fa -m results/bedtools/${sample}.lowcov.bed results/bcftools/${sample}.subs.vcf.gz | grep -v ">" >> results/bcftools/${sample}.consensus.fasta
done
```

### 4.3 Open the outputs

**Filtered VCF (`.vcf.gz`, compressed):**

```bash
zcat results/bcftools/SRR001.subs.vcf.gz | grep -v "##" | less -S
```

**Consensus genome (FASTA):**

```bash
head -n 3 results/bcftools/SRR001.consensus.fasta
```

**Check every consensus genome with seqkit:** name, length (must be 4,411,532) and number of `N` bases:

```bash
conda activate seqkit_env
seqkit fx2tab -n -l -B N results/bcftools/*.consensus.fasta > results/seqkit/consensus_check.txt
column -t results/seqkit/consensus_check.txt
```

| seqkit option | Meaning |
|---------------|---------|
| `fx2tab` | write one line per sequence |
| `-n` | print the sequence name |
| `-l` | print the length |
| `-B N` | print the % of `N` bases |

> **Alternative:** Snippy already writes a masked genome per sample (`snps.aligned.fa`), and `snippy-core` can combine them. Building the consensus ourselves shows each step and lets you choose the depth cut-off and masks.

---

## 5. snp-sites: whole-genome SNP alignment

snp-sites works on **all samples at once**: its input is one file with every genome.

<details>
<summary><b>Science and parameters: from whole genomes to a SNP alignment (click to expand)</b></summary>

**An alignment** is a set of sequences arranged so that each **column** contains homologous positions (positions that descend from the same ancestral position). Because all our consensus genomes use H37Rv coordinates and the same length, simply stacking them already gives a valid alignment, called a **reference-based** or **pseudo-** alignment.

**Why keep only variable sites?** Of 4.4 million columns, only a few hundred or thousand differ between samples. Constant columns don't change the SNP distances, and leaving them out makes every later step much faster and the files much smaller.

**What `-c` removes.** A column is dropped if **any** sample has something other than A/C/G/T there (`N` from masking, or `-`). This gives a "core" alignment: positions confidently called in every sample. The cost: one poor sample removes its masked positions for everyone.

**Constant sites and tree building.** Phylogenetic models estimate how fast sites change. If the model only sees variable sites, it thinks every site changes and **overestimates** branch lengths. Two common fixes:

- tell IQ-TREE how many constant A, C, G and T sites were removed (`-fconst`, using `snp-sites -C`), or
- use an **ascertainment bias correction** (`+ASC`), which accounts for the fact that only variable sites were included.

**Options used:**

| Option | Meaning |
|--------|---------|
| `-c` | only columns with exclusively A, C, G, T |
| `-o` | output file |
| `-C` | only print the counts of constant A, C, G, T sites |
| `-v` / `-p` | write VCF / PHYLIP instead of FASTA (not used today) |

</details>

### 5.1 Join all genomes (plus H37Rv)

We add H37Rv so it can be used as a reference point on the tree:

```bash
cd ~/TB_Genomics_training

echo ">H37Rv" > results/snp-sites/all_consensus.fasta
grep -v ">" results/snippy/SRR001/ref.fa >> results/snp-sites/all_consensus.fasta

cat results/bcftools/*.consensus.fasta >> results/snp-sites/all_consensus.fasta

grep ">" results/snp-sites/all_consensus.fasta
```

### 5.2 Keep only variable sites

```bash
conda activate snpsites_env

snp-sites -c -o results/snp-sites/core.aln results/snp-sites/all_consensus.fasta
```

### 5.3 Count constant sites (for IQ-TREE)

```bash
snp-sites -C results/snp-sites/all_consensus.fasta > results/snp-sites/constant_sites.txt
cat results/snp-sites/constant_sites.txt
```

Four numbers: the constant A, C, G and T sites that were removed. IQ-TREE needs them.

### 5.4 Open the outputs

**Check both alignments with seqkit:** every sequence in an alignment must have the **same length**:

```bash
conda activate seqkit_env
seqkit stats results/snp-sites/all_consensus.fasta results/snp-sites/core.aln > results/seqkit/alignment_stats.txt
column -t results/seqkit/alignment_stats.txt
```

- For `all_consensus.fasta`, `min_len` and `max_len` should both be 4,411,532.
- For `core.aln`, the length is the number of **variable sites**.

**Look at the SNP alignment:**

```bash
head -n 4 results/snp-sites/core.aln | cut -c1-80
```

---

## 6. snp-dists: SNP distance matrix

snp-dists also uses the whole alignment at once.

<details>
<summary><b>Science and parameters: pairwise SNP distances (click to expand)</b></summary>

**What is counted.** For every pair of sequences, snp-dists counts the alignment columns where the two sequences have **different** bases. This is the *Hamming distance*. By default it only counts differences between A, C, G and T (`-a` would also count other characters). Because we built `core.aln` with `snp-sites -c`, there are no `N`s left anyway.

**Why SNP distances are useful for TB.** *M. tuberculosis* changes slowly and has very little recombination, so the number of SNPs between two isolates is a good measure of how closely related they are. A small distance suggests a **recent common ancestor**, which is the basis of transmission analysis on Day 5.

**Important caveats:**

- The distance depends on the **pipeline**: masking, depth thresholds, and filters all change which positions are compared.
- Masked positions are excluded, so samples with a lot of missing data can look **closer** than they really are.
- The distance to H37Rv mainly reflects **lineage**, not recent transmission.

**Options used:**

| Option | Meaning |
|--------|---------|
| *(none)* | tab-separated matrix |
| `-m` | molten (long) format: one pair per line |
| `-c` | comma-separated output |
| `-a` | count all differences, not only A/C/G/T |
| `-b` | leave the top-left corner cell blank |
| `-j` | threads |

</details>

### 6.1 Run snp-dists

```bash
conda activate snpdists_env
cd ~/TB_Genomics_training

snp-dists results/snp-sites/core.aln > results/snp-dists/snp_distances.tsv
snp-dists -c results/snp-sites/core.aln > results/snp-dists/snp_distances.csv
snp-dists -m results/snp-sites/core.aln > results/snp-dists/snp_distances_long.tsv
```

| Option | Output |
|--------|--------|
| *(none)* | table (matrix), tab-separated |
| `-c` | the same table, comma-separated (for Excel) |
| `-m` | "long" format: one pair per line (sample1, sample2, distance) |

### 6.2 Open the outputs

**Matrix in the terminal:**

```bash
column -t results/snp-dists/snp_distances.tsv
```

```text
snp-dists 1.2.0  H37Rv  SRR001  SRR002  SRR003  ...
H37Rv            0      383     385     386
SRR001           383    0       2       3
SRR002           385    2       0       5
...
```

- Each cell = number of SNPs between two genomes.
- The diagonal is 0, and the matrix is symmetric.

**Matrix in Excel:**

```bash
cd results/snp-dists
explorer.exe .               # double-click snp_distances.csv
cd ~/TB_Genomics_training
```

> In Excel, try **Home → Conditional Formatting → Color Scales** to make close pairs stand out.

**Long format, sorted from closest to most distant pair:**

```bash
sort -n -k3 results/snp-dists/snp_distances_long.tsv | grep -v H37Rv | less
```

- `sort -n -k3` sorts by column 3 (the distance), smallest first.
- Each pair appears twice (A–B and B–A), and each sample is also compared with itself (distance 0).

---

## 7. IQ-TREE: maximum-likelihood phylogeny

IQ-TREE also uses the whole alignment at once.

<details>
<summary><b>Science and parameters: maximum-likelihood phylogenetics (click to expand)</b></summary>

**A phylogenetic tree** shows how samples are related through common ancestors. **Tips** are the samples, **internal nodes** are inferred ancestors, and **branch lengths** show the amount of change (here, in substitutions per site).

**Maximum likelihood (ML).** For a given tree and model of DNA change, we can calculate the probability (**likelihood**) of seeing the alignment we have. IQ-TREE searches for the tree and model parameters with the **highest likelihood**.

**Substitution models** describe how bases change over time:

| Model | Assumption |
|-------|------------|
| JC | all changes equally likely; equal base frequencies |
| HKY / K2P | transitions (A↔G, C↔T) and transversions occur at different rates |
| GTR | each of the six types of change has its own rate |
| `+F` | use the observed base frequencies |
| `+I` | a proportion of sites never change |
| `+G` / `+R` | rates vary between sites (Gamma / FreeRate distribution) |

**ModelFinder (`-m MFP`)** fits many models and picks the best using the **Bayesian Information Criterion (BIC)**, which rewards a good fit but penalises extra parameters. The chosen model is in `core.iqtree` ("Best-fit model according to BIC").

**Branch support.** How much should we trust each clade?

- **Ultrafast bootstrap (UFBoot, `-B`):** the alignment columns are resampled many times and a tree is estimated for each resample. The support value is the % of resampled trees that contain the clade.
- **SH-aLRT (`--alrt`):** a fast likelihood-based test of whether each branch is better than the alternatives.

Values are shown as `SH-aLRT/UFBoot`, for example `98.5/100`.

**Low support inside clusters is normal.** When samples differ by 0–3 SNPs, there is almost no information to decide their branching order, so support *within* a tight cluster is often low.

**Outgroup and rooting.** An ML tree has no root by itself. `-o H37Rv` only decides how the tree is **drawn**; it doesn't change the relationships. See the rooting note below.

**All options used:**

| Option | Meaning |
|--------|---------|
| `-s` | alignment file |
| `-fconst a,c,g,t` | counts of constant sites removed from the alignment |
| `-m MFP` | ModelFinder Plus (choose model, then build the tree) |
| `-m MFP+ASC` | alternative: ascertainment bias correction instead of `-fconst` |
| `-B 1000` | ultrafast bootstrap replicates (minimum 1000) |
| `--alrt 1000` | SH-aLRT replicates |
| `-o` | outgroup for drawing the tree |
| `-T AUTO` | choose the number of threads automatically |
| `--prefix` | output file prefix |
| `--redo` | overwrite a previous run with the same prefix |

</details>

### 7.1 Run IQ-TREE

```bash
conda activate iqtree_env
cd ~/TB_Genomics_training

CONST=$(cat results/snp-sites/constant_sites.txt)

iqtree3 -s results/snp-sites/core.aln \
        -fconst $CONST \
        -m MFP \
        -B 1000 \
        --alrt 1000 \
        -o H37Rv \
        -T AUTO \
        --prefix results/iqtree/core
```

`CONST=$(cat ...)` saves the four constant-site numbers in a variable called `CONST`.

> To run IQ-TREE again with the same prefix, add `--redo`.

### 7.2 Output files

| File | Type | Contents |
|------|------|----------|
| `core.treefile` | Newick text | **the final tree**: open this in iTOL/FigTree |
| `core.iqtree` | text report | chosen model, likelihood, tree drawn in text |
| `core.log` | text | everything printed on screen |
| `core.contree` | Newick text | bootstrap consensus tree |

### 7.3 Open the outputs

**The report:**

```bash
less results/iqtree/core.iqtree
grep "Best-fit model" results/iqtree/core.iqtree
```

Scroll down in `core.iqtree` to see the tree drawn as text.

**The tree (Newick format):**

```bash
cat results/iqtree/core.treefile
```

```text
(H37Rv:0.0000000227,(((SRR001:0.0000000227,SRR002:0.0000004534)0/45:...
```

**The log:**

```bash
tail -n 20 results/iqtree/core.log
```

**Open the folder in Windows** (to upload the tree to iTOL):

```bash
cd results/iqtree
explorer.exe .
cd ~/TB_Genomics_training
```

### 7.4 Branch support and rooting

The IQ-TREE documentation suggests trusting a clade when **SH-aLRT ≥ 80%** and **UFBoot ≥ 95%**.

> **About rooting with H37Rv:** H37Rv is a lineage 4 laboratory strain, not the true root of the MTBC. It gives a convenient, consistent picture. For deep evolutionary questions, trees are often rooted on a lineage 1 or 7 strain, *M. canettii*, or by midpoint rooting. For finding transmission clusters, the rooting doesn't change which samples group together.

---

## 8. Visualising the tree

<details>
<summary><b>Science: reading a tree file (click to expand)</b></summary>

**Newick format.** Trees are stored as text with brackets:

```text
((A:0.1,B:0.2)95/100:0.05,C:0.3);
```

- `(A,B)` means A and B share a common ancestor not shared with C
- `:0.1` is a branch length
- `95/100` after a closing bracket is the support for that clade
- `;` ends the tree

**How to read the tree.** What matters is the **branching pattern** and **branch lengths**, not the vertical order of tips: rotating branches around a node doesn't change the tree. Two tips are closely related if the path between them is **short**, not just if they're drawn next to each other.

**Rooting.** The root is the common ancestor of all samples, and it sets the direction of evolution. Options are an **outgroup** (a sample known to be outside the group of interest) or **midpoint rooting** (the root is placed halfway along the longest tip-to-tip path).

</details>

### Option A: iTOL (browser, recommended)

Today, look at the plain tree:

1. Go to <https://itol.embl.de> → **Upload**. Choose `results/iqtree/core.treefile` (open the folder with `cd results/iqtree` and `explorer.exe .`), or paste its contents, then click **Upload**.
2. In the **Control panel**: **Basic → Mode** (Normal or Circular); click the H37Rv branch → **Tree structure** → **Reroot the tree here**; **Advanced → Bootstraps / metadata → Display** to show support values.

> **Full step-by-step iTOL guide:** on **Day 4, Section 5**, you'll add **lineage and resistance** from TB-Profiler to this tree, and export the figure. On Day 5 you'll add the **transmission clusters**.

### Option B: FigTree (desktop)

1. Download from <https://github.com/rambaut/figtree/releases> (Windows `.zip`, needs Java).
2. Open `core.treefile`. When asked, name the node labels `support`.
3. **Reroot:** select a branch → *Reroot*. **Node Labels:** tick and choose `support`.

---

## 9. Day 3 exercises

### Exercise 9.1: Interpret the SNP distance matrix

Open `results/snp-dists/snp_distances.csv` in Excel (or use `column -t` on the `.tsv`):

1. Which two samples are **most similar**? How many SNPs apart?
2. Which sample is **most distant** from the others?
3. How many SNPs separate each sample from H37Rv? Why are some much further than others?

<details>
<summary>Solution</summary>

```bash
# closest pairs first (ignore the 0s, which are each sample compared with itself)
sort -n -k3 results/snp-dists/snp_distances_long.tsv | grep -v H37Rv | head -n 20

# distance from H37Rv to every sample
grep "^H37Rv" results/snp-dists/snp_distances_long.tsv
```

H37Rv is lineage 4. Samples from other lineages (e.g. lineage 3, or the "ancient" lineage 7) differ from it at many more positions. You'll confirm the lineages on Day 4.

</details>

### Exercise 9.2: Identify possible clusters

Using the matrix, list pairs of samples within **5 SNPs**, then within **12 SNPs**.

<details>
<summary>Solution</summary>

Look at the sorted pairs from Exercise 9.1 and write down the pairs with a distance of 1–5, and then 1–12 (each pair appears twice; count it once).

If A–B and B–C are within the threshold, A, B and C usually form **one** cluster, even if A–C is above it (*single-linkage*). On Day 5 a script does this automatically.

</details>

### Exercise 9.3: Root the tree and annotate tips

In iTOL or FigTree: root on H37Rv, show support values, check whether the close pairs from Exercise 9.2 form their own clades, and colour each possible cluster by hand.

<details>
<summary>Discussion</summary>

- Clusters appear as **tight clades with very short branches**.
- Support *inside* a cluster is often **low**: with only 0–3 SNPs there's little information to resolve the order. That doesn't make the cluster itself doubtful.
- On Day 5 you'll replace hand-colouring with annotation files.

</details>

---

## 10. Cheat sheet

| Task | Command |
|------|---------|
| Activate a tool's environment | `conda activate bedtools_env` / `bcftools_env` / `seqkit_env` / `snpsites_env` / `snpdists_env` / `iqtree_env` |
| Depth per region | `bedtools genomecov -ibam snps.bam -bga` |
| Keep depth below 10 | `grep -P "\t[0-9]$" file.bedgraph \| cut -f1-3` |
| Keep same-length variants | `bcftools view -i 'strlen(REF)==strlen(ALT)' in.vcf.gz -Oz -o out.vcf.gz` |
| Index a VCF | `bcftools index -f out.vcf.gz` |
| Consensus | `bcftools consensus -f ref.fa -m lowcov.bed out.vcf.gz` |
| Sequence names, lengths, % N | `seqkit fx2tab -n -l -B N file.fasta` |
| Alignment summary | `seqkit stats file.fasta` |
| Variable sites | `snp-sites -c -o core.aln all.fasta` |
| Constant sites | `snp-sites -C all.fasta` |
| SNP matrix (TSV / CSV / long) | `snp-dists core.aln` / `snp-dists -c core.aln` / `snp-dists -m core.aln` |
| ML tree | `iqtree3 -s core.aln -fconst $CONST -m MFP -B 1000 --alrt 1000 -o H37Rv -T AUTO --prefix core` |
| Best model | `grep "Best-fit model" core.iqtree` |

---

**Previous:** [← Day 2](#day-2--data-access-read-qc--variant-calling) | **Next:** [Day 4 →](#day-4--lineage-assignment--drug-resistance-prediction)

# Day 4 – Lineage Assignment & Drug-Resistance Prediction

## Learning Objectives

By the end of this day you will be able to:

- Understand major MTBC lineages (focus on lineages common in Ethiopia)
- Run TB-Profiler and tbtamr
- Compare results between tools
- Collate lineage + resistance predictions into a summary table
- Visualise the IQ-TREE tree with lineage and resistance in iTOL


## Schedule

| Time | Session | Content |
|------|---------|---------|
| 09:00 – 10:30 | Session 1 | Section 1: background lecture (lineages, Ethiopia, WHO catalogue) |
| 10:30 – 10:50 | *Tea break* | |
| 10:50 – 13:00 | Practice | Sections 2–3: set-up and TB-Profiler |
| 13:00 – 14:00 | *Lunch* | |
| 14:00 – 15:30 | Practice | Sections 4–5: tbtamr; tree visualisation in iTOL |
| 15:30 – 15:45 | *Break* | |
| 15:45 – 16:45 | Practice | Sections 6–7: comparing tools; group exercise |

---

## The pipeline at a glance

```text
 results/fastp/<sample>_1/_2.trimmed.fastq.gz          (from Day 2)
        │
        ├──► TB-Profiler ──► results/tbprofiler/      lineage + resistance (WHO catalogue)
        │         └── collate --itol ──► tbprofiler.txt + iTOL files
        │                                      │
        │      results/iqtree/core.treefile ───┴──► iTOL: tree + lineage + resistance
        │      (from Day 3)                         (results/itol/)
        │
        └──► tbtamr ───────► results/tbtamr/<sample>/  resistance (WHO catalogue)
                    │
                    ▼
        results/comparison/tool_comparison.txt        TB-Profiler vs tbtamr
```

---

## Contents

1. [Background](#1-background)
2. [Set-up](#2-set-up)
3. [TB-Profiler](#3-tb-profiler)
4. [tbtamr](#4-tbtamr)
5. [Visualising the tree in iTOL (IQ-TREE + TB-Profiler)](#5-visualising-the-tree-in-itol-iq-tree--tb-profiler)
6. [Comparing the two tools](#6-comparing-the-two-tools)
7. [Group exercise: final summary table](#7-group-exercise-final-summary-table)
8. [Cheat sheet](#8-cheat-sheet)
9. [References](#9-references)

---

## 1. Background

*Lecture session. Key points for trainees to keep in mind during the practical:*

### 1.1 MTBC lineages

- Human-adapted *M. tuberculosis* is divided into lineages **1–7**: Indo-Oceanic (L1), East-Asian (L2), East-African-Indian (L3), Euro-American (L4), West-Africa 1 and 2 (L5, L6, also called *M. africanum*) and Ethiopian (L7). **Lineages 8 and 9** have more recently been described from Central and Eastern Africa.
- There are also **animal-adapted** members of the complex, such as *M. bovis*.
- Lineages 2, 3 and 4 are often called "modern" lineages; 1, 5, 6 and 7 are "ancient" lineages.

### 1.2 Lineages in Ethiopia

- Ethiopia's TB population is diverse but dominated by **lineage 4** and **lineage 3**.
- A 2024 pooled analysis of Ethiopian studies reported approximately **lineage 4 (70.6%)**, **lineage 3 (25.9%)**, **lineage 1 (1.8%)** and **lineage 7 (1.6%)**, with regional differences (for example more lineage 3 in Gambella and Tigray). Check the original paper for exact figures before quoting them.
- **Lineage 7** was first discovered in Ethiopia.

### 1.3 The WHO mutation catalogue

- The WHO *Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance* is the global reference for interpreting resistance mutations.
- 1st edition 2021, 2nd edition 2023, and a **3rd edition** has now been published, with more data on newer drugs such as bedaquiline, linezolid, delamanid, pretomanid and cycloserine.
- Different tools (and different versions of the same tool) may use **different editions** of the catalogue. This is one reason tools can disagree.

### 1.4 Limitations of genotypic prediction

- A mutation **not in the catalogue** gives no prediction, even if it causes resistance.
- **Low coverage** at a resistance position can hide a mutation.
- **Heteroresistance** (a mix of resistant and susceptible bacteria) may be below a tool's detection threshold.
- Evidence is **weaker for newer drugs**.
- Genotypic predictions complement, but do not fully replace, phenotypic drug susceptibility testing (DST).

---

## 2. Set-up

### 2.1 Install the tools (two separate environments)

Each tool gets its own environment. For these two it is essential: installed together, the solver picks a very old TB-Profiler version.

```bash
mamba create -n tbprofiler_env -y "tb-profiler>=6"
mamba create -n tbtamr_env -y tbtamr mutamr
```

- `"tb-profiler>=6"`: without this version pin, the solver may pick an old version (we saw 4.0.3).
- `mutamr`: needed for tbtamr to work **from reads** (the `tbtamr full` command).

Check:

```bash
conda activate tbprofiler_env
tb-profiler version
tb-profiler list_db

conda activate tbtamr_env
tbtamr --version
tbtamr -h          # the list must include "full"
```

> `tb-profiler list_db` shows the mutation database that is installed (TB-Profiler 7.0.1 comes with `who_v3`). `tb-profiler update_tbdb` downloads the latest database.
>
> **Lineage with tbtamr:** tbtamr does **not** call lineage by default. Its `--call_lineage` option needs an extra package (pathogen-profiler) that we could not install alongside tbtamr's reads pipeline from bioconda. In this course, **lineage comes from TB-Profiler**, and tbtamr is used for **resistance**.

### 2.2 Results folders

```bash
cd ~/TB_Genomics_training
mkdir -p results/tbprofiler results/tbtamr results/comparison
THREADS=4
cat samples.txt
```

---

## 3. TB-Profiler

TB-Profiler maps reads to H37Rv, calls variants, and compares them with its mutation database to predict **lineage** and **drug resistance**.

```bash
conda activate tbprofiler_env
cd ~/TB_Genomics_training
```

<details>
<summary><b>Science and parameters: how TB-Profiler works (click to expand)</b></summary>

TB-Profiler runs a full pipeline per sample: (optional trimming) → mapping to H37Rv → variant calling → lineage assignment → resistance prediction → report.

**1. Lineage assignment with SNP barcodes.** Every lineage and sub-lineage is defined by **lineage-specific SNPs**: positions where all strains of that lineage carry the same allele, inherited from their common ancestor. TB-Profiler's database contains a **barcode** of such SNPs for each lineage (the file `barcode.bed` in its database folder). If a sample carries the markers for lineage 3 and lineage 3.1.1, it is assigned lineage3.1.1.

The **Fraction** column in the lineage report is the proportion of reads supporting the markers. Values near 100% are expected. Two different lineages with intermediate fractions (e.g. 70% and 30%) suggest a **mixed infection** (or contamination).

**2. Resistance prediction.** TB-Profiler looks up every variant in resistance-associated genes in its **mutation database**, which is based on the WHO mutation catalogue (`who_v3` in the version tested). It also considers some structural changes, for example large deletions that knock out a gene such as *katG*.

**3. Resistance categories (`drtype`).** TB-Profiler summarises the predictions using the WHO definitions:

| Category | Meaning |
|----------|---------|
| Susceptible | no resistance mutations found |
| HR-TB | isoniazid-resistant, rifampicin-susceptible |
| RR-TB | rifampicin-resistant |
| MDR-TB | resistant to **both** rifampicin and isoniazid |
| Pre-XDR-TB | MDR/RR-TB **plus** resistance to a fluoroquinolone |
| XDR-TB | Pre-XDR-TB **plus** resistance to bedaquiline and/or linezolid |
| Other | resistance that doesn't fit the categories above |

**4. Depth and frequency thresholds.** Each threshold is given as two values, `hard,soft`. Variants failing the **hard** cut-off are removed. Variants failing the **soft** cut-off are kept but flagged as lower confidence (check `tb-profiler profile -h` for the exact behaviour in your version).

| Option | Meaning | Default |
|--------|---------|---------|
| `--depth` | minimum depth | `0,10` |
| `--af` | minimum allele frequency (fraction of reads with the variant) | `0,0.1` |
| `--strand` | minimum reads on each strand | `0,3` |

An allele frequency between 0.1 and ~0.9 for a resistance mutation suggests **heteroresistance**: a mix of resistant and susceptible bacteria in the sample.

**Other options used:**

| Option | Meaning | Default |
|--------|---------|---------|
| `-1`, `-2` | read files | |
| `-p` | sample prefix | |
| `-d` | output folder | `.` |
| `-t` | threads | |
| `--no_trim` | skip Trimmomatic (reads already trimmed with fastp) | off |
| `--txt` | add a text report | off |
| `--db` | mutation database | `who_v3` (in 7.0.1) |
| `--spoligotype` | add in-silico spoligotyping | off |
| `--mapper` / `--caller` | choose the aligner / variant caller | bwa / freebayes |

</details>

### 3.1 Single sample

```bash
tb-profiler profile \
    -1 results/fastp/SRR001_1.trimmed.fastq.gz \
    -2 results/fastp/SRR001_2.trimmed.fastq.gz \
    -p SRR001 \
    -d results/tbprofiler \
    -t "$THREADS" \
    --no_trim \
    --txt
```

| Option | Meaning |
|--------|---------|
| `-1` / `-2` | read 1 / read 2 |
| `-p` | sample name (prefix of the output files) |
| `-d` | output folder |
| `-t` | threads |
| `--no_trim` | skip TB-Profiler's own trimming: our reads were already trimmed with fastp |
| `--txt` | also write a text report |

> **Why `--no_trim`?** Besides avoiding trimming twice, it skips the Trimmomatic step, which failed in our test environment because of a Java version mismatch.

### 3.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "tb-profiler: $sample"
    tb-profiler profile \
        -1 results/fastp/${sample}_1.trimmed.fastq.gz \
        -2 results/fastp/${sample}_2.trimmed.fastq.gz \
        -p ${sample} \
        -d results/tbprofiler \
        -t "$THREADS" \
        --no_trim \
        --txt \
        > results/tbprofiler/${sample}.log 2>&1
done
```

### 3.3 Collate all samples into one table

```bash
tb-profiler collate \
    -d results/tbprofiler/results \
    -p results/tbprofiler/tbprofiler \
    --itol
```

| Option | Meaning |
|--------|---------|
| `-d` | folder with the per-sample results |
| `-p` | prefix of the collated output files |
| `--itol` | also write the iTOL annotation files (lineage, resistance type, resistance per drug), used in [Section 5](#5-visualising-the-tree-in-itol-iq-tree--tb-profiler) |

### 3.4 Output files

```bash
ls results/tbprofiler results/tbprofiler/results
```

| File | Type | Contents |
|------|------|----------|
| `results/SRR001.results.txt` | text report | **human-readable report for one sample** |
| `results/SRR001.results.json` | JSON | all results for one sample (for scripts) |
| `bam/SRR001.bam`, `vcf/SRR001.vcf.gz` | BAM / VCF | TB-Profiler's alignment and variants |
| `tbprofiler.txt` | tab-separated table | **one row per sample**: lineage, drug-resistance type, mutations per drug |
| `tbprofiler.variants.csv` / `.txt` | CSV / TSV | every variant in every sample |
| `tbprofiler.lineage.itol.txt`, `tbprofiler.dr.itol.txt`, … | iTOL dataset | drag onto the tree in iTOL |

### 3.5 Open the outputs

**Single-sample text report:**

```bash
less results/tbprofiler/results/SRR001.results.txt
```

```text
Summary
-------
ID: SRR001
Strain: lineage3.1.1
Drug-resistance: MDR-TB
Median Depth: 30.0

Lineage report
--------------
Lineage        Fraction  Family               Rd
lineage3       100.000   East-African-Indian  RD750
...

Resistance report
-----------------
Drug        Interpretation  Resistance Mechanisms
rifampicin  R               rpoB:p.Ser450Leu
isoniazid   R (high)        katG:p.Ser315Thr
...
```

(Example from the test data used to prepare this course; your results will differ.)

**Single-sample JSON:**

```bash
python3 -m json.tool results/tbprofiler/results/SRR001.results.json | less
```

**Collated table (terminal):**

```bash
cut -f1-5 results/tbprofiler/tbprofiler.txt | column -t -s$'\t'
```

`cut -f1-5` shows only the first five columns (sample, main lineage, sub-lineage, spoligotype, drug-resistance type). Remove it to see everything with `less -S`:

```bash
column -t -s$'\t' results/tbprofiler/tbprofiler.txt | less -S
```

**Variants table (Excel):**

```bash
cd results/tbprofiler
explorer.exe .               # double-click tbprofiler.variants.csv
cd ~/TB_Genomics_training
```

**iTOL file (text):**

```bash
head -n 15 results/tbprofiler/tbprofiler.lineage.itol.txt
```

**Batch: lineage and resistance type for all samples:**

```bash
for sample in $(cat samples.txt)
do
    echo $sample
    grep "Strain" results/tbprofiler/results/${sample}.results.txt
    grep "Drug-resistance" results/tbprofiler/results/${sample}.results.txt
done
```

### Exercise 3.1

1. Which lineages are present among your samples? Are they typical for Ethiopia?
2. Which samples are predicted MDR-TB? Which mutations cause this?

<details>
<summary>Solution</summary>

```bash
# 1. lineages
cut -f1-3 results/tbprofiler/tbprofiler.txt | column -t

# 2. MDR-TB samples
grep "MDR-TB" results/tbprofiler/tbprofiler.txt | cut -f1,3,5

# the mutations: open the single-sample report
less results/tbprofiler/results/SRR001.results.txt
```

Look at the **Resistance report** section of each MDR-TB sample's report for the rifampicin and isoniazid mutations.

</details>

---

## 4. tbtamr

tbtamr (from MDU, Australia) predicts resistance using the WHO catalogue and produces a **report-style** output.

```bash
conda activate tbtamr_env
```

> tbtamr creates its output folder (named after the sample) **in the current directory**, so we run it from inside `results/tbtamr`.

<details>
<summary><b>Science and parameters: how tbtamr works (click to expand)</b></summary>

**The pipeline (`tbtamr full`)** (from tbtamr's own log, version 1.0.4):

1. **mutAMR** maps the reads to H37Rv with BWA.
2. **FreeBayes** calls variants, keeping alleles seen in at least 10% of reads (`-F 0.1`).
3. Variants are **filtered**: depth below 20 is removed, and the variant must be seen on **both strands** (forward and reverse reads). Variants seen on only one strand are often sequencing artefacts.
4. **snpEff** annotates each variant (gene, amino-acid change).
5. tbtamr looks up each variant in its **WHO-based catalogue** and applies **interpretation rules** to produce a per-drug result and an overall report.

**WHO catalogue confidence grading.** In the WHO catalogue (1st and 2nd editions), each mutation–drug pair is graded into one of five groups:

| Group | Grading |
|-------|---------|
| 1 | Associated with resistance |
| 2 | Associated with resistance – interim |
| 3 | Uncertain significance |
| 4 | Not associated with resistance – interim |
| 5 | Not associated with resistance |

Groups 1 and 2 count as resistance. The 3rd edition introduced an enhanced interpretation framework; check which version your tool uses (`Db version` column in the tbtamr report).

**The linelist report.** For each drug, tbtamr gives:

- **mechanisms:** the mutation(s) found
- **interpretation:** Resistant / Susceptible (or another category)
- **confidence:** based on the catalogue grading (e.g. High)

**Parameters:**

| Option | Meaning | Default |
|--------|---------|---------|
| `full` | reads → variants → prediction | |
| `predict` | VCF → prediction | |
| `-1`, `-2` | read files | |
| `-s` | sample name / output folder | `tbtamr` |
| `-t` | threads | |
| `--min_depth` / `-md` | minimum depth to call a variant | 20 |
| `--min_frac` / `-mf` | minimum fraction of reads supporting a variant | 0.1 |
| `--force` | overwrite an existing output folder | off |
| `--keep` | keep alignment files | off |
| `-c` | use a custom catalogue CSV | built-in WHO catalogue |

</details>

### 4.1 Single sample

```bash
cd ~/TB_Genomics_training/results/tbtamr

tbtamr full \
    -1 ../fastp/SRR001_1.trimmed.fastq.gz \
    -2 ../fastp/SRR001_2.trimmed.fastq.gz \
    -s SRR001 \
    -t "$THREADS"

cd ~/TB_Genomics_training
```

| Option | Meaning |
|--------|---------|
| `full` | run everything: align reads, call variants, predict resistance |
| `-1` / `-2` | read 1 / read 2 (relative to `results/tbtamr`) |
| `-s` | sample name (also the output folder name) |
| `-t` | threads |
| `--force` | add this to overwrite an existing output folder |

> **Option: start from a VCF.** `tbtamr predict --vcf file.vcf.gz -s SRR001` predicts from an existing VCF instead of reads. The VCF must be made against the same H37Rv reference version that tbtamr uses.

### 4.2 Batch: all samples

```bash
cd ~/TB_Genomics_training/results/tbtamr

for sample in $(cat ../../samples.txt)
do
    echo "tbtamr: $sample"
    tbtamr full \
        -1 ../fastp/${sample}_1.trimmed.fastq.gz \
        -2 ../fastp/${sample}_2.trimmed.fastq.gz \
        -s ${sample} \
        -t "$THREADS" \
        --force \
        > ${sample}.log 2>&1
done

cd ~/TB_Genomics_training
```

### 4.3 Output files

```bash
ls results/tbtamr/SRR001
```

| File | Type | Contents |
|------|------|----------|
| `tbtamr_linelist_report.csv` | CSV | **the report**: overall prediction + mechanism, interpretation and confidence per drug |
| `tbtamr_results.csv` | CSV | full interpretation, including non-reportable results (not always written) |
| `SRR001_variants.csv` | CSV | annotated variants |
| `SRR001_stats.txt` | text | coverage summary (`samtools coverage` format) |
| `SRR001.annot.vcf.gz` | VCF | annotated variants |
| `tbtamr.log` | text | log |

### 4.4 Open the outputs

**Report in Excel** (best for wide CSVs):

```bash
cd results/tbtamr/SRR001
explorer.exe .               # double-click tbtamr_linelist_report.csv
cd ~/TB_Genomics_training
```

**Report in the terminal:** the file has one header row and one data row with many columns. Show the column names with numbers, then pick columns with `cut`:

```bash
head -n 1 results/tbtamr/SRR001/tbtamr_linelist_report.csv | tr ',' '\n' | cat -n | head -n 10
cut -d, -f1,2 results/tbtamr/SRR001/tbtamr_linelist_report.csv
```

- `tr ',' '\n'` puts each column name on its own line; `cat -n` numbers the lines.
- `cut -d, -f1,2` keeps columns 1 and 2 (sample and overall prediction), using the comma (`-d,`) as separator.

**Variants (CSV) in the terminal:**

```bash
column -t -s, results/tbtamr/SRR001/SRR001_variants.csv | less -S
```

**Coverage stats (text):**

```bash
column -t results/tbtamr/SRR001/SRR001_stats.txt
```

**Batch: overall prediction for all samples:**

```bash
for sample in $(cat samples.txt)
do
    tail -n 1 results/tbtamr/${sample}/tbtamr_linelist_report.csv | cut -d, -f1,2
done
```

`tail -n 1` takes the last line (the data row).

---

## 5. Visualising the tree in iTOL (IQ-TREE + TB-Profiler)

Now we combine the **tree** from Day 3 (IQ-TREE) with the **lineage and resistance** results from TB-Profiler, in one figure.

<details>
<summary><b>Science: reading an annotated tree (click to expand)</b></summary>

**What iTOL does.** iTOL (*Interactive Tree Of Life*) is a free website that draws phylogenetic trees and adds **annotation datasets** next to the tips: coloured strips, symbols, bar charts, heatmaps. Each dataset is a small text file. The first line says what kind of dataset it is; then come a few settings; then, after the word `DATA`, one line per sample.

**The three TB-Profiler files:**

| File | iTOL dataset type | What it shows |
|------|-------------------|---------------|
| `tbprofiler.lineage.itol.txt` | `DATASET_COLORSTRIP` | one coloured box per sample = **main lineage** |
| `tbprofiler.dr.itol.txt` | `DATASET_COLORSTRIP` | one coloured box per sample = **resistance type** (Susceptible, HR-TB, MDR-TB, …) |
| `tbprofiler.dr.indiv.itol.txt` | `DATASET_BINARY` | one column per **drug**; a filled symbol = a resistance mutation for that drug |

**How iTOL matches annotations to the tree.** The first column of each `DATA` line is the sample name. It must be **exactly** the same as the tip name in the tree (e.g. `SRR001` in both). H37Rv has no line in the TB-Profiler files, so it gets no colour; that's expected.

**What to look for:**

- **Lineages should form their own clades.** A sample whose lineage colour sits inside another lineage's clade points to a problem (sample mix-up, contamination, mixed infection).
- **Resistance on the tree.** If several closely related samples share the same resistance mutation, the resistance was probably **transmitted**. If the same mutation appears in unrelated clades, it arose **independently** several times.
- **Distances.** Long branches mean many SNPs; samples on very short branches next to each other are candidates for recent transmission (Day 5).

**Rooting.** We root on H37Rv for a consistent picture (see Day 3, Section 7.4). For publication-quality trees of deep relationships, a more distant root (e.g. lineage 1 or 7, or midpoint rooting) is often preferred.

</details>

### 5.1 Collect the files in one folder

You need the tree from Day 3 and the three TB-Profiler iTOL files from [Section 3.3](#33-collate-all-samples-into-one-table) (made by `tb-profiler collate --itol`).

```bash
cd ~/TB_Genomics_training
mkdir -p results/itol
```

**Single file (the tree):**

```bash
cp results/iqtree/core.treefile results/itol/
```

**All TB-Profiler iTOL files at once:**

```bash
cp results/tbprofiler/*itol.txt results/itol/
ls results/itol
```

```text
core.treefile
tbprofiler.dr.indiv.itol.txt
tbprofiler.dr.itol.txt
tbprofiler.lineage.itol.txt
```

### 5.2 Look inside the files

All four are **plain text**:

```bash
cat results/itol/core.treefile
head -n 15 results/itol/tbprofiler.lineage.itol.txt
head -n 15 results/itol/tbprofiler.dr.itol.txt
```

```text
DATASET_COLORSTRIP
SEPARATOR TAB
DATASET_LABEL   Main Lineage
COLOR           #ff0000

LEGEND_TITLE    Main Lineage
LEGEND_SHAPES   1        1        1
LEGEND_LABELS   lineage3 lineage4 lineage7
LEGEND_COLORS   #18a68c  #f68e51  #bc94b7

DATA
SRR004  #18a68c
...
```

(Example from the test data used to prepare this course.)

Check that the sample names in the files match the tree:

```bash
grep -o "SRR[0-9]*" results/itol/core.treefile
grep "^SRR" results/itol/tbprofiler.lineage.itol.txt
```

Open the folder in Windows, so you can drag the files into your browser later:

```bash
cd results/itol
explorer.exe .
cd ~/TB_Genomics_training
```

### 5.3 Step 1: upload the tree

1. Open <https://itol.embl.de> in your web browser.
2. Click **Upload** (top menu).
3. Give the tree a name, e.g. `TB_course_tree`.
4. Under **Tree file**, click **Choose file** and select `core.treefile` from `results/itol` (or open the file in Notepad, copy everything, and paste it into the **Tree text** box).
5. Click **Upload**. The tree opens on the screen.

> Uploading without an account works, but the tree is temporary. A free account lets you save trees and come back to them.

### 5.4 Step 2: arrange the tree

Use the **Control panel** on the right:

1. **Basic → Mode:** choose **Normal** (rectangular) or **Circular**.
2. **Root on H37Rv:** click the branch leading to **H37Rv** → **Tree structure** → **Reroot the tree here**.
3. **Show support values:** **Advanced** tab → **Bootstraps / metadata** → **Display**. The values are `SH-aLRT/UFBoot` from IQ-TREE.
4. Optional: **Basic → Labels** to change the font size of the sample names.

### 5.5 Step 3: add lineage and resistance

**Drag and drop** each file from the Windows Explorer window onto the tree in your browser, one at a time:

1. `tbprofiler.lineage.itol.txt` → a coloured strip appears next to each sample: the **lineage**.
2. `tbprofiler.dr.itol.txt` → a second strip: the **resistance type**.
3. `tbprofiler.dr.indiv.itol.txt` → a grid of symbols: one column per **drug**.

Each dataset appears in the **Datasets** tab of the Control panel, where you can switch it on/off, reorder it, and edit its legend.

> If nothing appears, check the sample names (Section 5.2): they must match the tree exactly.

### 5.6 Step 4: export the figure

1. Click the **Export** tab in the Control panel.
2. Choose a format: **PNG** (for slides), **SVG** or **PDF** (for publication; can be edited).
3. Click **Export** and save the file in `results/itol/`, e.g. `results/itol/tree_lineage_resistance.png`.

> Menu names in iTOL can change slightly between versions. If a button has moved, look in the same tab of the Control panel.

### Exercise 5.1

Looking at your annotated tree:

1. Do the lineages form separate clades?
2. Which clade contains the MDR-TB samples? Are they closely related?
3. Is any resistance mutation found in more than one, unrelated clade?

<details>
<summary>Discussion</summary>

1. Each lineage should form its own clade. If not, check that sample for a mix-up or contamination.
2. MDR-TB samples sitting together on very short branches are candidates for **transmitted** MDR-TB: you'll test this with SNP thresholds on Day 5.
3. The same mutation in unrelated clades means it arose **independently**, for example under treatment pressure.

</details>

---

## 6. Comparing the two tools

<details>
<summary><b>Science: why compare tools? (click to expand)</b></summary>

Genotypic resistance prediction is a chain of decisions: which reads to keep, how to call variants, which thresholds to apply, which catalogue version to use, and how to turn mutations into a drug call. Two well-designed tools can make **different choices at any step**, so comparing them shows you where a result is robust and where it depends on settings.

- **Agreement** between independent tools increases confidence.
- **Disagreement** is a signal to investigate: look at depth, allele frequency, strand support and catalogue version at that position.
- Neither tool is a "gold standard". The reference for resistance is **phenotypic DST**, and published comparisons measure each tool's sensitivity and specificity against it.

**Why we compare rifampicin and isoniazid.** These two drugs define MDR-TB, the most important clinical category, and their main resistance mutations (e.g. *rpoB* S450L, *katG* S315T) are well characterised.

</details>

### 6.1 Find the columns you need

Both tools write many columns. First show the column names with numbers:

```bash
head -n 1 results/tbprofiler/tbprofiler.txt | tr '\t' '\n' | cat -n | head -n 14
head -n 1 results/tbtamr/SRR001/tbtamr_linelist_report.csv | tr ',' '\n' | cat -n | head -n 8
```

In the versions used for this course:

| Tool | Column | Contents |
|------|--------|----------|
| TB-Profiler (`tbprofiler.txt`, tab-separated) | 1 | sample |
| | 3 | sub-lineage |
| | 5 | resistance type (`drtype`) |
| | 11 | rifampicin mutation (`-` = none) |
| | 13 | isoniazid mutation (`-` = none) |
| tbtamr (`tbtamr_linelist_report.csv`, comma-separated) | 2 | overall prediction |
| | 4 | rifampicin interpretation |
| | 7 | isoniazid interpretation |

> If your numbers are different (a different tool version), change the column numbers below.

### 6.2 Build the comparison table

```bash
cd ~/TB_Genomics_training

for sample in $(cat samples.txt)
do
    echo "== $sample"
    echo "TB-Profiler: $(grep -w $sample results/tbprofiler/tbprofiler.txt | cut -f3,5,11,13)"
    echo "tbtamr:      $(tail -n 1 results/tbtamr/${sample}/tbtamr_linelist_report.csv | cut -d, -f2,4,7)"
done > results/comparison/tool_comparison.txt
```

- `grep -w $sample` finds the sample's row (`-w` = whole word only).
- `> file` after `done` saves the output of the **whole loop** in one file.

### 6.3 Open the outputs

**Terminal:**

```bash
cat results/comparison/tool_comparison.txt
```

```text
== SRR001
TB-Profiler: lineage3.1.1   MDR-TB   rpoB p.Ser450Leu (1.00)   katG p.Ser315Thr (1.00)
tbtamr:      Multi-drug resistance predicted (MDR-TB),Resistant,Resistant
== SRR002
TB-Profiler: lineage3.1.1   MDR-TB   rpoB p.Ser450Leu (1.00)   katG p.Ser315Thr (1.00)
tbtamr:      Mono-resistance predicted (Hr-TB),Susceptible,Resistant
...
```

(Example from the test data used to prepare this course.)

For each sample, compare rifampicin and isoniazid between the two lines: **do the tools agree?**

**Excel:** fill in the comparison table in Section 7 (Group exercise) using this file.

### 6.4 Investigating a disagreement
When the tools disagree, find out **why** before trusting either one. A common reason is **depth**. The defaults in the versions used for this course were:

| Tool | Minimum depth to report a variant | Option to change it |
|------|-----------------------------------|---------------------|
| TB-Profiler | hard cut-off 0, soft cut-off 10 (`--depth 0,10`) | `--depth` |
| tbtamr | 20 | `--min_depth` |

So a resistance mutation covered by, say, 17 reads is reported by TB-Profiler but **filtered out** by tbtamr. That's exactly what happened in the test data used to prepare this course.

Check the depth at a resistance position with samtools (in `samtools_env`). *rpoB* S450L is at H37Rv position **761155** and *katG* S315T at **2155168**:

```bash
conda activate samtools_env
samtools view -H results/snippy/SRR002/snps.bam | grep "@SQ"         # find the chromosome name
samtools depth -a -r NC_000962:761155-761155 results/snippy/SRR002/snps.bam
samtools depth -a -r NC_000962:2155168-2155168 results/snippy/SRR002/snps.bam
```

Use the chromosome name printed by the first command in the `-r` option.

Other reasons tools can disagree:

- **Different catalogue versions:** check `tb-profiler list_db` and the `Db version` column in tbtamr's report.
- **Different interpretation rules**, for example how "uncertain" mutations or mutations in promoters are handled.
- **Different variant callers** and filters.

### Exercise 6.1

1. For how many samples do the tools agree?
2. For each disagreement, check the depth at the relevant position. Does depth explain it?
3. Which tool's result would you report, and what would you recommend to the laboratory?

<details>
<summary>Discussion</summary>

- If a disagreement is explained by **low depth** at the position, neither tool is "wrong": they apply different evidence thresholds. The safest action is to flag the sample: **report the possible resistance, note the low depth, and recommend phenotypic DST or re-sequencing at higher depth**.
- Disagreements caused by **catalogue versions** should be resolved by checking the mutation in the current WHO catalogue (`tbtamr search -q rpoB_p.Ser450Leu` looks up a mutation in tbtamr's catalogue).

</details>

---

## 7. Group exercise: final summary table

In groups, produce a final table of lineage and predicted resistance for all samples:

| Sample | Lineage | Resistance type | Key mutations | Tools agree? | Comment |
|--------|---------|-----------------|---------------|--------------|---------|
| SRR001 | | | | | |
| … | | | | | |

Start from `results/comparison/tool_comparison.tsv` and the TB-Profiler variant table. Use the **Comment** column for samples that need follow-up (disagreement, low depth, QC concerns from Day 2). Save your table as `results/comparison/final_summary.tsv` (or `.csv`).

---

## 8. Cheat sheet

| Task | Command |
|------|---------|
| Activate | `conda activate tbprofiler_env` / `conda activate tbtamr_env` |
| TB-Profiler, one sample | `tb-profiler profile -1 R1 -2 R2 -p NAME -d results/tbprofiler -t 4 --no_trim --txt` |
| TB-Profiler, collate | `tb-profiler collate -d results/tbprofiler/results -p results/tbprofiler/tbprofiler --itol` |
| TB-Profiler database | `tb-profiler list_db` |
| tbtamr, one sample | `cd results/tbtamr && tbtamr full -1 R1 -2 R2 -s NAME -t 4` |
| tbtamr, look up a mutation | `tbtamr search -q rpoB_p.Ser450Leu` |
| Depth at one position | `samtools depth -a -r CHROM:POS-POS snps.bam` |
| View JSON | `python3 -m json.tool file.json \| less` |
| Open a folder in Windows | `explorer.exe .` |
| Number the columns of a table | `head -n 1 file \| tr '\t' '\n' \| cat -n` |

---

## 9. References

- Population structure and spatial distribution of *Mycobacterium tuberculosis* in Ethiopia. *Scientific Reports* (2024). doi:10.1038/s41598-024-59435-3
- Mycobacterial lineages causing pulmonary and extrapulmonary tuberculosis, Ethiopia. *Emerging Infectious Diseases* 19(3) (2013). doi:10.3201/eid1903.120256
- WHO. Catalogue of mutations in *Mycobacterium tuberculosis* complex and their association with drug resistance, 3rd ed. <https://www.who.int/publications/i/item/9789240124653>
- TB-Profiler documentation: <https://jodyphelan.gitbook.io/tb-profiler/>
- tbtamr documentation: <https://mdu-phl.github.io/tbtamr/>

---

**Previous:** [← Day 3](#day-3--alignment-snp-distances--phylogeny) | **Next:** [Day 5 →](#day-5--transmission-analysis-half-day)

# Day 5 – Transmission Analysis (Half day)

## Learning Objectives

By the end of this session you will be able to:

- Understand SNP thresholds used for recent transmission
- Identify genomic clusters from the SNP matrix
- Annotate the phylogenetic tree with lineage and resistance
- Discuss integration with epidemiological data
- Present group findings

---

## Schedule

| Time | Session | Content |
|------|---------|---------|
| 09:00 – 10:30 | Concepts | Section 1: recent transmission, SNP thresholds, limitations |
| 10:30 – 10:50 | *Tea break* | |
| 10:50 – 13:00 | Practice | Sections 2–7: clustering, iTOL annotation, network (optional), epidemiological data, group presentations |
| 13:00 | *Lunch and close* | |

---

## The pipeline at a glance

```text
 results/snp-dists/snp_distances_long.tsv     (Day 3)
        │
        ▼
 python3 scripts/cluster_snps.py 12
        ├──► results/clusters/clusters_12snp.tsv     sample → cluster
        ├──► results/clusters/edges_12snp.tsv        close pairs → network (optional)
        └──► results/itol/clusters_12snp.itol.txt    ┐
 results/tbprofiler/*itol.txt (Day 4) ──────────────► ├─► drag onto core.treefile in iTOL
                                                      ┘
```

---

## Contents

1. [Concepts](#1-concepts)
2. [Set-up](#2-set-up-1)
3. [Clustering samples from the SNP matrix](#3-clustering-samples-from-the-snp-matrix)
4. [Annotating the tree in iTOL](#4-annotating-the-tree-in-itol)
5. [Optional: a simple transmission network](#5-optional-a-simple-transmission-network)
6. [Integrating epidemiological data](#6-integrating-epidemiological-data)
7. [Group presentations](#7-group-presentations)
8. [References](#8-references)

---

## 1. Concepts

*09:00 – 10:30*

### 1.1 Recent transmission vs reactivation

- **Recent transmission:** a person was infected recently by another case. Their isolates should be **genetically almost identical**, because there has been little time for mutations to build up.
- **Reactivation:** disease from an infection acquired years ago. Even if two people were infected from the same source long ago, their isolates have had **more time to diverge**.

*M. tuberculosis* accumulates mutations slowly. Walker *et al.* (2013) estimated about **0.5 SNPs per genome per year** (95% CI 0.3–0.7), and found that divergence was rarely more than **5 SNPs in 3 years**.

### 1.2 Common SNP thresholds

| Threshold | Typical interpretation |
|-----------|------------------------|
| **≤ 5 SNPs** | consistent with **recent** transmission |
| **≤ 12 SNPs** | **possible** transmission; worth epidemiological investigation |
| **> 12 SNPs** | recent direct transmission unlikely |

These values come from Walker *et al.* (2013) and are among the most widely used. Published studies have used thresholds from 0 to 50 SNPs, and some researchers question whether a single fixed threshold is appropriate at all.

> **Important:** SNP counts depend on the **pipeline**: masking, depth cut-offs, and whether low-coverage positions are excluded. A threshold from a paper is only directly comparable if your pipeline is similar.

### 1.3 Limitations

- **Mixed infections:** a patient infected with two strains can give a confusing consensus genome.
- **Laboratory contamination / cross-contamination:** two samples processed together can look like a "cluster" with 0 SNPs.
- **Missing data:** unsampled cases mean that two "linked" patients may both have been infected by someone who wasn't sequenced. A cluster doesn't tell you **who infected whom**.
- **Within-host diversity:** a single colony or culture may not represent all the bacteria in a patient.
- **Low coverage:** masked positions (`N`) are excluded, which can make samples look more similar than they really are.

---

## 2. Set-up

Today we only use `python3`, which comes with Ubuntu, so **no conda environment is needed**:

```bash
conda deactivate
cd ~/TB_Genomics_training
mkdir -p results/clusters results/itol scripts
ls results/snp-dists results/iqtree results/tbprofiler
```

You need these files from earlier days:

| File | Made on |
|------|---------|
| `results/snp-dists/snp_distances_long.tsv` | Day 3 |
| `results/iqtree/core.treefile` | Day 3 |
| `results/tbprofiler/tbprofiler.lineage.itol.txt` and `tbprofiler.dr.itol.txt` | Day 4 |

---

## 3. Clustering samples from the SNP matrix

*10:50 onwards*

We use **single-linkage** clustering: two samples are in the same cluster if they are within the threshold of **each other, or of any other sample in the cluster**. So if A–B = 3 and B–C = 4, then A, B and C form one cluster, even if A–C = 7.

<details>
<summary><b>Science and parameters: SNP thresholds and single-linkage clustering (click to expand)</b></summary>

**The molecular clock idea.** If *M. tuberculosis* gains about 0.5 SNPs per genome per year (Walker *et al.*, 2013), two isolates from a direct transmission event that happened a few years ago should differ by only a few SNPs. Mutations happen randomly, so the number varies. That's why thresholds are set somewhat **above** the expected average: 5 SNPs covers most links within about 3 years, and 12 SNPs is a more generous upper limit.

**What the threshold does.** A threshold turns a matrix of numbers into a yes/no decision for every pair: "close enough to be possibly linked" or "not". A lower threshold gives fewer, tighter clusters (more specific, but may miss real links). A higher threshold gives more and bigger clusters (more sensitive, but includes more unrelated pairs).

**Single-linkage clustering.** Clusters are formed by **chaining**: if A–B and B–C are both within the threshold, A, B and C are in one cluster, even if A–C is above it. This matches how transmission works (A may have infected B, and B infected C), but it also means clusters can grow long chains through intermediate samples.

**How the script works:**

1. Read every pair from `snp_distances_long.tsv` (skipping H37Rv), and remember the pairs within the threshold.
2. Put each sample in its own group.
3. For every pair within the threshold, **merge** the two samples' groups.
4. Groups with two or more samples become clusters `C1`, `C2`, …; the rest are `unclustered`.
5. Write the cluster table, the list of close pairs, and the iTOL file.

**Running it.** The script takes one argument, the SNP threshold: `python3 scripts/cluster_snps.py 12` links pairs with distance ≤ 12. It always reads `results/snp-dists/snp_distances_long.tsv`.

**Outputs:**

| File | Columns |
|------|---------|
| `clusters_<N>snp.tsv` | `sample`, `cluster` (C1, C2, … or `unclustered`), `cluster_size` |
| `edges_<N>snp.tsv` | `source`, `target`, `snps` (each close pair once) |
| `clusters_<N>snp.itol.txt` | iTOL colour strip: sample, colour, cluster name |

</details>

### 3.1 The clustering script

You don't need to understand every line of this script, only how to run it. Copy it into a file:

```bash
nano scripts/cluster_snps.py
```

Paste the code below, save with `Ctrl+O`, and exit with `Ctrl+X`:

```python
# cluster_snps.py: find clusters of samples within a SNP threshold
# Usage (from ~/TB_Genomics_training):  python3 scripts/cluster_snps.py 12
#
# Input:   results/snp-dists/snp_distances_long.tsv   (from Day 3)
# Outputs: results/clusters/clusters_<N>snp.tsv        sample, cluster, cluster size
#          results/clusters/edges_<N>snp.tsv           close pairs (for a network)
#          results/itol/clusters_<N>snp.itol.txt       colour strip for iTOL
import sys

threshold = int(sys.argv[1])
colours = ["#e41a1c", "#377eb8", "#4daf4a", "#984ea3", "#ff7f00", "#a65628", "#f781bf", "#999999"]

# 1. read all pairs of samples (skip H37Rv)
samples = set()
close_pairs = []
for line in open("results/snp-dists/snp_distances_long.tsv"):
    a, b, dist = line.split()
    if a == "H37Rv" or b == "H37Rv":
        continue
    samples.add(a)
    samples.add(b)
    if a < b and int(dist) <= threshold:
        close_pairs.append((a, b, dist))

# 2. every sample starts in its own group; join the groups of close pairs
group = {s: {s} for s in samples}
for a, b, dist in close_pairs:
    joined = group[a] | group[b]
    for s in joined:
        group[s] = joined

# 3. groups with 2 or more samples are clusters: C1, C2, ...
clusters = []
for g in group.values():
    if len(g) > 1 and g not in clusters:
        clusters.append(g)
clusters.sort(key=min)      # number clusters in the order of their first sample

# 4. write the cluster table
with open(f"results/clusters/clusters_{threshold}snp.tsv", "w") as out:
    out.write("sample\tcluster\tcluster_size\n")
    for s in sorted(samples):
        if group[s] in clusters:
            name = "C" + str(clusters.index(group[s]) + 1)
        else:
            name = "unclustered"
        out.write(f"{s}\t{name}\t{len(group[s])}\n")

# 5. write the close pairs (edges of a network)
with open(f"results/clusters/edges_{threshold}snp.tsv", "w") as out:
    out.write("source\ttarget\tsnps\n")
    for a, b, dist in close_pairs:
        out.write(f"{a}\t{b}\t{dist}\n")

# 6. write an iTOL colour strip: one colour per cluster
with open(f"results/itol/clusters_{threshold}snp.itol.txt", "w") as out:
    out.write("DATASET_COLORSTRIP\nSEPARATOR TAB\n")
    out.write(f"DATASET_LABEL\tClusters (<={threshold} SNPs)\nCOLOR\t#000000\nDATA\n")
    for i, cluster in enumerate(clusters):
        for s in sorted(cluster):
            out.write(f"{s}\t{colours[i % len(colours)]}\tC{i + 1}\n")

print(f"{len(clusters)} cluster(s) at <= {threshold} SNPs")
```

### 3.2 Single threshold

```bash
cd ~/TB_Genomics_training
python3 scripts/cluster_snps.py 5
```

### 3.3 Batch: several thresholds

```bash
for t in 5 12
do
    python3 scripts/cluster_snps.py $t
done
```

### 3.4 Open the outputs

Each run makes three files:

| File | Contents |
|------|----------|
| `results/clusters/clusters_<N>snp.tsv` | each sample and its cluster (`C1`, `C2`, … or `unclustered`) |
| `results/clusters/edges_<N>snp.tsv` | every pair of samples within the threshold |
| `results/itol/clusters_<N>snp.itol.txt` | iTOL colour strip (Section 4) |

**Cluster tables (terminal):**

```bash
column -t results/clusters/clusters_5snp.tsv
column -t results/clusters/clusters_12snp.tsv
```

**Only the clustered samples:**

```bash
grep -v unclustered results/clusters/clusters_12snp.tsv | column -t
```

**Close pairs:**

```bash
column -t results/clusters/edges_12snp.tsv
```

**Excel:** make a CSV copy, then open the folder:

```bash
tr '\t' ',' < results/clusters/clusters_12snp.tsv > results/clusters/clusters_12snp.csv
cd results/clusters
explorer.exe .               # double-click clusters_12snp.csv
cd ~/TB_Genomics_training
```

### Exercise 3.1

1. How many clusters are there at ≤ 5 SNPs and at ≤ 12 SNPs?
2. Which samples join a cluster at 12 SNPs but not at 5 SNPs? How would you interpret them?
3. Look at `edges_12snp.tsv`: what is the largest distance **within** each cluster?

<details>
<summary>Solution</summary>

```bash
# 1. the script prints the number of clusters; or list the cluster names:
cut -f2 results/clusters/clusters_5snp.tsv | sort | uniq -c
cut -f2 results/clusters/clusters_12snp.tsv | sort | uniq -c

# 2. compare the two tables side by side
paste results/clusters/clusters_5snp.tsv results/clusters/clusters_12snp.tsv | cut -f1,2,5 | column -t

# 3. all close pairs, sorted by distance
sort -n -k3 results/clusters/edges_12snp.tsv | column -t
```

`uniq -c` counts how many samples are in each cluster.

Samples that cluster at 12 but not at 5 SNPs are **possibly** linked: the link may be older, or indirect (through cases that weren't sampled). These need epidemiological information before drawing conclusions.

</details>

---

## 4. Annotating the tree in iTOL

We put three coloured strips next to the tree: **lineage**, **drug resistance** and **cluster**.

<details>
<summary><b>Science: what tree annotation reveals (click to expand)</b></summary>

Putting lineage, resistance and cluster information **on the tree** lets you check that the results are consistent, and see patterns that no single table shows.

**Consistency checks:**

- Each lineage should form its **own clade**. A sample with a lineage label in the "wrong" clade suggests a labelling error, contamination or a mixed sample.
- Cluster members should sit together in a **tight clade with short branches**.

**Transmitted vs acquired resistance:**

| Pattern on the tree | Likely explanation |
|---------------------|--------------------|
| All members of a cluster share the same resistance mutation | resistance was present in the common ancestor and was **transmitted** |
| One cluster member has an extra mutation the others lack | resistance **acquired** in that patient (e.g. during treatment) |
| The same resistance mutation appears in unrelated clades | resistance arose **independently** several times (convergent evolution) |

**iTOL dataset files.** iTOL reads plain-text "dataset" files. A **colour strip** (`DATASET_COLORSTRIP`) adds one coloured box per tip. After the keyword `DATA`, each line is `tip-ID  colour  label`. Tip IDs must **exactly match** the names in the tree.

</details>

### 4.1 Collect the annotation files

On Day 4 (Section 5) you already put the tree and the TB-Profiler files in `results/itol/`. The clustering script (Section 3) added the cluster files to the same folder:

```bash
ls results/itol
```

```text
clusters_12snp.itol.txt
clusters_5snp.itol.txt
core.treefile
tbprofiler.dr.indiv.itol.txt
tbprofiler.dr.itol.txt
tbprofiler.lineage.itol.txt
```

If the tree or the TB-Profiler files are missing, copy them again:

```bash
cp results/iqtree/core.treefile results/itol/
cp results/tbprofiler/*itol.txt results/itol/
```

### 4.2 Open the outputs

**The cluster file is plain text:**

```bash
cat results/itol/clusters_12snp.itol.txt
```

```text
DATASET_COLORSTRIP
SEPARATOR TAB
DATASET_LABEL   Clusters (<=12 SNPs)
COLOR           #000000
DATA
SRR001          #e41a1c   C1
...
```

**Open the folder in Windows** so you can drag the files into iTOL:

```bash
cd results/itol
explorer.exe .
cd ~/TB_Genomics_training
```

### 4.3 Put it together in iTOL

Follow the same steps as **Day 4, Section 5**:

1. **Upload** `core.treefile` at <https://itol.embl.de> (or open your saved tree from Day 4).
2. **Root** on H37Rv and **show support values**.
3. **Drag and drop**, one at a time:
   - `tbprofiler.lineage.itol.txt` (lineage)
   - `tbprofiler.dr.itol.txt` (resistance type)
   - `clusters_12snp.itol.txt` (clusters at ≤ 12 SNPs; add `clusters_5snp.itol.txt` too if you like)
4. **Export** the figure (PNG, SVG or PDF) and save it in `results/itol/`, e.g. `tree_clusters.png`.

> **Sample names must match exactly** between the tree and the annotation files (e.g. `SRR001` in both). If a strip doesn't appear, check the names.

### Exercise 4.1

Looking at the annotated tree:

1. Do the clusters share the same lineage? (They should, if they're real.)
2. Do the samples in a cluster share the same resistance profile? What would it mean if one member had an extra resistance mutation?
3. Are there resistant samples that are **not** in any cluster? What does that suggest?

<details>
<summary>Discussion</summary>

1. Members of a genuine transmission cluster must be the **same lineage**. Mixed lineages in one "cluster" point to a problem in the analysis.
2. Shared resistance mutations within a cluster suggest **transmitted** resistance. An extra mutation in one member suggests resistance **acquired** in that patient (for example during treatment).
3. Resistant, unclustered samples suggest resistance **acquired** independently, or transmission from **unsampled** cases.

</details>

---

## 5. Optional: a simple transmission network

A network shows samples as **nodes** and close pairs as **edges** (lines). The edge list was already written by the clustering script: `results/clusters/edges_<N>snp.tsv`.

<details>
<summary><b>Science: networks vs trees (click to expand)</b></summary>

A **tree** shows inferred common ancestors. A **network** (graph) shows only the **samples** (nodes) and the **pairs** that are close (edges). Networks are easy to read for outbreak investigations: each connected group is a cluster, and the edge labels show how close each pair is.

**What an edge does *not* mean:** it doesn't show **who infected whom**. Two linked samples may both have been infected by a third person who was never sampled. Direction of transmission needs more information (dates, epidemiology) or specialised methods that combine genomic and time data.

**The edge list** is a simple table: `source`, `target`, `snps`. Most network tools (Cytoscape, Gephi, R/igraph, Python/networkx) can import this format.

</details>

### 5.1 Open the outputs

**Terminal:**

```bash
column -t results/clusters/edges_5snp.tsv
column -t results/clusters/edges_12snp.tsv
```

**Network view (Cytoscape, free desktop software):**

1. Install Cytoscape from <https://cytoscape.org>.
2. **File → Import → Network from File** → choose `edges_12snp.tsv` (open the folder with `cd results/clusters` and `explorer.exe .` to see where it is).
3. Set `source` as *Source Node*, `target` as *Target Node*, and `snps` as an edge attribute.
4. Use **Style → Edge → Label** = `snps` to show the SNP distance on each line.

> **Remember:** an edge means "genetically close", **not** "A infected B". The direction of transmission can't be read from SNP distances alone.

---

## 6. Integrating epidemiological data

Genomic clusters are a **starting point**. Before concluding that transmission happened, combine them with epidemiological data:

| Information | Question it answers |
|-------------|---------------------|
| Place of residence, workplace, school, health facility | Could these patients have met? |
| Dates (symptom onset, diagnosis, sample collection) | Is the timing plausible? |
| Contact tracing / household information | Is there a known link? |
| Laboratory batch and processing date | Could this be **cross-contamination**? |
| Treatment history | Is this relapse/reactivation rather than new infection? |

**Discussion questions:**

1. Two samples are 0 SNPs apart, but processed on the same day in the same laboratory batch, and the patients live 500 km apart with no known contact. What are the possible explanations?
2. Two household members are 9 SNPs apart. Is this consistent with transmission between them?
3. Why might a cluster of MDR-TB cases be a public-health priority?

---

## 7. Group presentations

Each group presents (about 5 minutes):

1. **QC:** which samples passed/failed (Day 2), and why
2. **Lineages** found (Day 4) and how they compare with what is known for Ethiopia
3. **Resistance:** predicted profiles and any tool disagreements (Day 4)
4. **Clusters:** at ≤ 5 and ≤ 12 SNPs, with the annotated tree (Day 5)
5. **Interpretation and limitations:** what further information would you need to confirm transmission?

Save your figures and tables in `results/` so they can be found later.

---

## 8. References

- Walker TM, *et al.* Whole-genome sequencing to delineate *Mycobacterium tuberculosis* outbreaks: a retrospective observational study. *Lancet Infectious Diseases* (2013).
- Hatherell H-A, *et al.* Interpreting whole genome sequencing for investigating tuberculosis transmission: a systematic review. *BMC Medicine* 14:21 (2016). doi:10.1186/s12916-016-0566-x
- iTOL dataset templates: <https://itol.embl.de/help.cgi>

---

**Previous:** [← Day 4](#day-4--lineage-assignment--drug-resistance-prediction)
