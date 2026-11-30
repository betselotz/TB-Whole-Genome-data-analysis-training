# Day 1 – Basic Linux Syntax

## Learning Objectives

By the end of this day you will be able to:

- Navigate the Linux file system confidently
- Create, copy, move, rename and delete files/directories
- Inspect real FASTQ files
- Use pipes (`|`) and redirection (`>`, `>>`)
- Write simple `for` loops and bash scripts
- Install Miniforge/conda and create course environments
- Install the SRA Toolkit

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

Number of reads = number of lines ÷ 4:

```bash
zcat SRR001_1.fastq.gz | wc -l                       # total lines
echo $(( $(zcat SRR001_1.fastq.gz | wc -l) / 4 ))    # total reads
```

> **Check:** `SRR001_1` and `SRR001_2` must contain the **same** number of reads. If they don't, the pair is corrupted or truncated.

### Look only at sequences

`awk 'NR%4==2'` prints every 4th line, starting from line 2 (the sequence lines):

```bash
zcat SRR001_1.fastq.gz | awk 'NR%4==2' | head -n 5
```

Length of the first read:

```bash
zcat SRR001_1.fastq.gz | awk 'NR==2' | tr -d '\n' | wc -c
```

### Exercise 6.1

1. Show the first 3 reads (12 lines) of `SRR003_2.fastq.gz`.
2. How many reads are in `SRR003_1.fastq.gz`? Does `SRR003_2.fastq.gz` have the same number?
3. Show the header lines only (line 1 of each read) for the first 5 reads.

<details>
<summary>Solution</summary>

```bash
zcat SRR003_2.fastq.gz | head -n 12

echo $(( $(zcat SRR003_1.fastq.gz | wc -l) / 4 ))
echo $(( $(zcat SRR003_2.fastq.gz | wc -l) / 4 ))

zcat SRR003_1.fastq.gz | awk 'NR%4==1' | head -n 5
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
  | awk 'NR%4==2' \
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

zcat raw_reads/SRR002_1.fastq.gz | head -n 4000 | awk 'NR%4==2' | grep -c GGGGGG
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

### Getting the sample name from a file path

```bash
file="raw_reads/SRR001_1.fastq.gz"
name=$(basename "$file")              # SRR001_1.fastq.gz
sample=${name%_1.fastq.gz}            # SRR001  (removes the ending)
echo $sample
```

`${variable%pattern}` removes the shortest matching *pattern* from the **end** of the variable. This one trick is enough to work with paired-end files.

### Example: count reads in every sample

```bash
cd ~/TB_Genomics_training

for r1 in raw_reads/*_1.fastq.gz
do
    sample=$(basename "$r1" _1.fastq.gz)
    r2="raw_reads/${sample}_2.fastq.gz"

    n1=$(( $(zcat "$r1" | wc -l) / 4 ))
    n2=$(( $(zcat "$r2" | wc -l) / 4 ))

    echo -e "${sample}\t${n1}\t${n2}"
done
```

> `basename "$r1" _1.fastq.gz` removes both the folder and the ending in one step.
> `echo -e` turns `\t` into a tab character.

### Exercise 8.1

Modify the loop above so that it:

1. Writes a header line `sample  R1_reads  R2_reads` (tab-separated) first.
2. Saves everything to `results/read_counts/read_counts.tsv`.
3. Prints `WARNING: <sample> R1 and R2 differ` if the counts don't match.

<details>
<summary>Solution</summary>

```bash
cd ~/TB_Genomics_training
out="results/read_counts/read_counts.tsv"

echo -e "sample\tR1_reads\tR2_reads" > "$out"

for r1 in raw_reads/*_1.fastq.gz
do
    sample=$(basename "$r1" _1.fastq.gz)
    r2="raw_reads/${sample}_2.fastq.gz"

    n1=$(( $(zcat "$r1" | wc -l) / 4 ))
    n2=$(( $(zcat "$r2" | wc -l) / 4 ))

    echo -e "${sample}\t${n1}\t${n2}" >> "$out"

    if [ "$n1" -ne "$n2" ]; then
        echo "WARNING: $sample R1 and R2 differ"
    fi
done

cat "$out"
```

The header uses `>` (start a new file); every sample line uses `>>` (append).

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
#!/usr/bin/env bash
# count_reads.sh — count reads in paired-end FASTQ files
# Usage: bash count_reads.sh <reads_directory> <output_file>

set -euo pipefail    # stop on errors, unset variables and failed pipes

reads_dir="$1"
out="$2"

echo -e "sample\tR1_reads\tR2_reads" > "$out"

for r1 in "$reads_dir"/*_1.fastq.gz
do
    sample=$(basename "$r1" _1.fastq.gz)
    r2="$reads_dir/${sample}_2.fastq.gz"

    if [ ! -f "$r2" ]; then
        echo "ERROR: missing R2 for $sample" >&2
        continue
    fi

    n1=$(( $(zcat "$r1" | wc -l) / 4 ))
    n2=$(( $(zcat "$r2" | wc -l) / 4 ))

    echo -e "${sample}\t${n1}\t${n2}" >> "$out"
    echo "Done: $sample"
done

echo "Results written to $out"
```

### What the special lines mean

| Line | Meaning |
|------|---------|
| `#!/usr/bin/env bash` | the "shebang": run this file with bash |
| `# ...` | a comment, ignored by bash |
| `set -euo pipefail` | stop the script at the first error instead of carrying on with bad data |
| `$1`, `$2` | the first and second arguments given to the script |
| `>&2` | send the message to the error stream |
| `continue` | skip to the next item in the loop |

> ⚠️ **`pipefail` trap:** inside a script with `set -o pipefail`, a pipe that stops reading early (for example `zcat big.fastq.gz | head -n 1` or `awk '... exit'`) makes `zcat` fail with a "broken pipe" signal. The script then stops **silently** (exit code 141). In scripts, let the pipe read the whole file, as the examples below do. Typing commands interactively is not affected.

### Run the script

```bash
cd ~/TB_Genomics_training
bash scripts/count_reads.sh raw_reads results/read_counts/read_counts.tsv
```

Or make it executable and run it directly:

```bash
chmod +x scripts/count_reads.sh
./scripts/count_reads.sh raw_reads results/read_counts/read_counts.tsv
```

Save a log of everything the script prints, including errors:

```bash
./scripts/count_reads.sh raw_reads results/read_counts/read_counts.tsv &> logs/count_reads.log
```

### Exercise 9.1

Write a script `scripts/fastq_summary.sh` that takes **one** FASTQ.gz file as an argument and prints:

- the file name
- the number of reads
- the length of the first read

Test it on `raw_reads/SRR004_1.fastq.gz`.

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

fq="$1"

n_reads=$(( $(zcat "$fq" | wc -l) / 4 ))
first_len=$(zcat "$fq" | awk 'NR==2 {print length($0)}')

echo "File:              $(basename "$fq")"
echo "Reads:             $n_reads"
echo "First read length: $first_len"
```

```bash
chmod +x scripts/fastq_summary.sh
./scripts/fastq_summary.sh raw_reads/SRR004_1.fastq.gz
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

> **Trainer note:** check these commands against the current [Miniforge README](https://github.com/conda-forge/miniforge) before the course, in case the installer file names have changed.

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

### 10.5 Create the course environment

```bash
mamba create -n tb_genomics -y
conda activate tb_genomics
```

<!-- TRAINER: add the tools used on later days here, or provide an environment.yml -->

> **Tip:** if a course `environment.yml` file is provided, one command creates the whole environment:
>
> ```bash
> mamba env create -f environment.yml
> ```

---

## 11. Installing the SRA Toolkit

The **SRA Toolkit** from NCBI downloads sequencing data from the Sequence Read Archive (SRA) and converts it to FASTQ.

### 11.1 Install with mamba

```bash
conda activate tb_genomics
mamba install -y "sra-tools>=3"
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

The course files (`SRR001`…`SRR008`) are already on your machine. **Don't** try to download them; those names don't exist on NCBI. For a real accession, this is the pattern you would use:

```bash
mkdir -p ~/TB_Genomics_training/sra_downloads
cd ~/TB_Genomics_training/sra_downloads

prefetch <ACCESSION>                                  # download the .sra file
fasterq-dump --split-files --threads 4 <ACCESSION>    # convert to _1.fastq and _2.fastq
gzip <ACCESSION>_*.fastq                              # compress
```

Replace `<ACCESSION>` with a real run ID, for example one from a published *M. tuberculosis* study.

---

## 12. Final challenge

Put everything together. Write **one** script, `scripts/day1_report.sh`, that:

1. Takes the reads directory as an argument.
2. Checks that every `_1` file has a matching `_2` file.
3. For each sample, records: sample name, R1 reads, R2 reads, first-read length, and `OK` / `MISMATCH`.
4. Writes the table to `results/read_counts/day1_report.tsv`.
5. Logs the start and end time to `logs/day1_report.log` (hint: `date`).

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

reads_dir="$1"
out="results/read_counts/day1_report.tsv"
log="logs/day1_report.log"

mkdir -p results/read_counts logs
echo "Started:  $(date)" > "$log"

echo -e "sample\tR1_reads\tR2_reads\tfirst_read_length\tstatus" > "$out"

for r1 in "$reads_dir"/*_1.fastq.gz
do
    sample=$(basename "$r1" _1.fastq.gz)
    r2="$reads_dir/${sample}_2.fastq.gz"

    if [ ! -f "$r2" ]; then
        echo "ERROR: $sample has no R2 file" | tee -a "$log" >&2
        continue
    fi

    n1=$(( $(zcat "$r1" | wc -l) / 4 ))
    n2=$(( $(zcat "$r2" | wc -l) / 4 ))
    len=$(zcat "$r1" | awk 'NR==2 {print length($0)}')

    if [ "$n1" -eq "$n2" ]; then
        status="OK"
    else
        status="MISMATCH"
    fi

    echo -e "${sample}\t${n1}\t${n2}\t${len}\t${status}" >> "$out"
    echo "Processed $sample" >> "$log"
done

echo "Finished: $(date)" >> "$log"
echo "Report: $out"
```

```bash
cd ~/TB_Genomics_training
chmod +x scripts/day1_report.sh
./scripts/day1_report.sh raw_reads
column -t results/read_counts/day1_report.tsv     # print as an aligned table
```

If `column` is not found, install it with `sudo apt install bsdextrautils`, or just use `cat`.

`tee -a` prints the message on screen **and** appends it to the log.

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
| Count reads | `echo $(( $(zcat f.fastq.gz \| wc -l) / 4 ))` |
| Sequence lines only | `awk 'NR%4==2'` |
| Overwrite / append to file | `>` / `>>` |
| Chain commands | `cmd1 \| cmd2` |
| Search text | `grep`, `zgrep` |
| Loop over files | `for f in *.gz; do ...; done` |
| Strip folder and ending | `basename "$f" _1.fastq.gz` |
| Run a script | `bash script.sh` or `./script.sh` |
| Make executable | `chmod +x script.sh` |
| Create / activate env | `mamba create -n name` / `conda activate name` |
| Install a tool | `mamba install -y toolname` |
| List environments | `conda env list` |

---

**Next:** Day 2 →
