# TB Genomics Training

## Course days

| Day | Topic |
|-----|-------|
| [Day 1](#day-1--basic-linux-syntax) | Basic Linux Syntax |
| [Day 2](#day-2--data-access-read-qc--variant-calling) | Data Access, Read QC & Variant Calling |
| [Day 3](#day-3--alignment-snp-distances--phylogeny) | Alignment, SNP Distances & Phylogeny |
| [Day 4](#day-4--lineage-assignment--drug-resistance-prediction) | Lineage Assignment & Drug-Resistance Prediction |
| [Day 5](#day-5--transmission-analysis-half-day) | Transmission Analysis (half day) |

---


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

### 10.5 One environment per tool

In this course, **each tool gets its own environment**, named after the tool:

| Environment | Tool | Day |
|-------------|------|-----|
| `sra_env` | SRA Toolkit | 1–2 |
| `fastp_env` | fastp | 2 |
| `kraken2_env` | Kraken2 (trainer only) | 2 |
| `snippy_env` | Snippy | 2 |
| `samtools_env` | Samtools | 2–4 |
| `qualimap_env` | Qualimap | 2 |
| `bcftools_env` | bcftools | 3 |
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

**Next:** [Day 2 →](#day-2--data-access-read-qc--variant-calling)

# Day 2 – Data Access, Read QC & Variant Calling

## Learning Objectives

By the end of this day you will be able to:

- Download public TB WGS data from NCBI SRA
- Perform quality control and trimming with `fastp`
- Check for contamination with Kraken2
- Call variants with Snippy against H37Rv
- Assess coverage with Samtools / Qualimap

---

## The pipeline at a glance

```text
 raw_reads/<sample>_1.fastq.gz + _2.fastq.gz
        │
        ▼
     fastp ─────────────► results/fastp/        trimmed reads, HTML + JSON reports
        │
        ├──► Kraken2 ────► results/kraken2/      % reads from MTBC (trainer demo)
        ▼
     Snippy ────────────► results/snippy/<sample>/   BAM, VCF, SNP table
        │ snps.bam
        ├──► Samtools ───► results/samtools/     coverage summaries
        └──► Qualimap ───► results/qualimap/<sample>/   coverage report (HTML)
                │
                ▼
          results/qc_summary/day2_qc_table.tsv   PASS / FAIL per sample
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

Each tool goes into its **own environment** (see Day 1, Section 10.5). The bioconda and conda-forge channels were set up on Day 1.

```bash
mamba create -n fastp_env    -y fastp
mamba create -n snippy_env   -y snippy
mamba create -n samtools_env -y samtools
mamba create -n qualimap_env -y qualimap
```

The trainer also needs Kraken2 (trainees don't run it, see [Section 4](#4-kraken2-taxonomic-classification)):

```bash
mamba create -n kraken2_env -y kraken2
```

Check each one. Activate the environment, run the tool, then deactivate:

```bash
conda activate fastp_env;    fastp --version;                 conda deactivate
conda activate snippy_env;   snippy --check;                  conda deactivate
conda activate samtools_env; samtools --version | head -n 1;  conda deactivate
conda activate qualimap_env; qualimap --help | head -n 5;     conda deactivate
conda env list
```

`;` lets you put several commands on one line; they run one after another.

> **Trainer note:** in November 2026 each of these installed on its own without problems (fastp 1.4.0, snippy 4.6.0, samtools 1.25, qualimap 2.3). Re-test before the course.
>
> **Remember:** before each tool section, **activate that tool's environment**. Each section starts with the `conda activate` line you need.

### 1.2 Create the results folders

```bash
cd ~/TB_Genomics_training
mkdir -p reference results/{fastp,kraken2,snippy,samtools,qualimap,qc_summary} logs
ls results
```

### 1.3 Make a list of sample names

Every **batch** step today loops over one simple file, `samples.txt`, with one sample name per line:

```bash
cd ~/TB_Genomics_training
ls raw_reads/*_1.fastq.gz | xargs -n 1 basename | sed 's/_1.fastq.gz//' > samples.txt
cat samples.txt
```

```text
SRR001
SRR002
...
SRR008
```

Every batch loop today looks like this:

```bash
for sample in $(cat samples.txt)
do
    echo "Working on $sample"
done
```

> **Tip:** to test a batch loop on only two samples first, make a short list: `head -n 2 samples.txt > test_samples.txt`, and loop over that instead.

### 1.4 Threads

```bash
nproc          # how many CPUs you have
THREADS=4      # use your nproc value, or a little less
```

### 1.5 Opening output files: a quick reference

You'll meet many file types today. Here's how to open each one:

| File type | Example | In the terminal | In Windows |
|-----------|---------|-----------------|------------|
| Plain text / log | `.txt`, `.log` | `cat file` or `less file` | |
| Tab-separated table | `.tsv`, `.tab`, `.txt` | `column -t -s$'\t' file \| less -S` | Excel (see note below) |
| Comma-separated table | `.csv` | `column -t -s, file \| less -S` | Excel: `wopen file.csv` |
| Web report | `.html` | | browser: `wopen file.html` |
| JSON | `.json` | `python3 -m json.tool file \| less` | |
| Compressed FASTQ | `.fastq.gz` | `zcat file \| head -n 8` | |
| VCF | `.vcf`, `.vcf.gz` | `grep -v "^##" file \| less -S` or `zcat` for `.gz` | |
| BAM | `.bam` | `samtools view file \| head` | |
| FASTA | `.fa`, `.fasta` | `head -c 500 file`, `grep ">" file` | |

`less -S` turns off line wrapping, so wide tables stay readable. Use the arrow keys to scroll sideways and `q` to quit.

**Make a `wopen` command to open files in Windows.** Run this **once**. It adds a small helper to your `~/.bashrc`, so it works in every new terminal:

```bash
echo 'wopen() { explorer.exe "$(wslpath -w "$1")"; }' >> ~/.bashrc
source ~/.bashrc
```

`wslpath -w` converts a Linux path to a Windows path, and `explorer.exe` opens it with the default Windows program (browser for HTML, Excel for CSV). `explorer.exe` sometimes reports an error code even when it works; you can ignore that.

> **TSV files in Excel:** Excel may put a whole `.tsv` row into one column. Either use Excel's **Data → From Text/CSV**, or make a CSV copy first: `tr '\t' ',' < file.tsv > file.csv`.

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

### 2.2 Finding Ethiopian (or other relevant) TB datasets

1. Go to <https://www.ncbi.nlm.nih.gov/sra>.
2. Search, for example:

   ```text
   "Mycobacterium tuberculosis"[Organism] AND Ethiopia AND "wgs"[Strategy] AND "paired"[Layout] AND "illumina"[Platform]
   ```

3. Click **Send results to Run selector**.
4. Filter the table, then download the **Accession List** (`SRR_Acc_List.txt`, one run per line).

Check before downloading: **Platform** Illumina, **Layout** PAIRED, **Strategy** WGS. Expected coverage ≈ total bases ÷ 4.4 Mb.

> **Trainer note:** test the search fields before the session. The ENA browser (<https://www.ebi.ac.uk/ena/browser/>) is a good alternative.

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

### 2.3 Download: single sample

```bash
conda activate sra_env
mkdir -p ~/TB_Genomics_training/sra_downloads
cd ~/TB_Genomics_training/sra_downloads

prefetch SRRxxxxxxx
fasterq-dump --split-files --threads "$THREADS" SRRxxxxxxx
gzip SRRxxxxxxx_*.fastq
```

Replace `SRRxxxxxxx` with a real run accession.

### 2.4 Download: batch (a list of accessions)

```bash
cd ~/TB_Genomics_training/sra_downloads

for acc in $(cat SRR_Acc_List.txt)
do
    prefetch "$acc"
    fasterq-dump --split-files --threads "$THREADS" "$acc"
    gzip "${acc}"_*.fastq
done
```

> **Reminder:** the course files `SRR001`…`SRR008` are already in `raw_reads/`. They are placeholder names and cannot be downloaded from NCBI.

### 2.5 Downloading the H37Rv reference (`NC_000962.3`)

- **FASTA** (sequence only)
- **GenBank** (sequence + gene annotation): used by Snippy to name the gene for each variant

```bash
cd ~/TB_Genomics_training/reference

curl -L -o H37Rv.fasta \
  "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000962.3&rettype=fasta&retmode=text"

curl -L -o H37Rv.gbk \
  "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000962.3&rettype=gbwithparts&retmode=text"
```

**Open and check the downloads:**

```bash
head -n 2 H37Rv.fasta                            # FASTA: header starts with >NC_000962.3
grep -v ">" H37Rv.fasta | tr -d '\n' | wc -c     # genome length: 4411532
less H37Rv.gbk                                   # GenBank: scroll with Space, q to quit
grep -c "  CDS  " H37Rv.gbk                      # number of annotated genes
cd ~/TB_Genomics_training
```

> **Trainer note:** these links could not be tested from the machine this material was prepared on. Try them before the course and keep USB copies of both files.

---

## 3. Read processing with fastp

`fastp` removes adapters, trims low-quality bases, drops poor reads, and writes an HTML report (for you) and a JSON report (for scripts).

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
      -w "$THREADS"
```

| Option | Meaning |
|--------|---------|
| `-i` / `-I` | input R1 / R2 |
| `-o` / `-O` | output (trimmed) R1 / R2 |
| `-h` / `-j` | HTML / JSON report |
| `--detect_adapter_for_pe` | also detect adapters in paired-end data |
| `-w` | threads |

Main defaults (from `fastp --help`, version 1.4.0): bases below Q15 count as low quality, a read is dropped if more than 40% of its bases are low quality, if it has more than 5 `N`s, or if it is shorter than 15 bp (`-l`). Many groups use `-l 50` for bacterial WGS. Agree on one setting for the course.

### 3.2 Batch: all samples

```bash
cd ~/TB_Genomics_training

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
          -w "$THREADS" \
          2> logs/${sample}.fastp.log
done

ls results/fastp
```

`2> logs/...` saves fastp's screen messages in a log file, so the terminal stays tidy.

### 3.3 Open the outputs

**HTML report (browser):**

```bash
wopen results/fastp/SRR001.fastp.html
```

Look at: reads before/after filtering, Q30 rate, adapters found, quality along the read, duplication rate.

**JSON report (terminal):**

```bash
python3 -m json.tool results/fastp/SRR001.fastp.json | less
```

Pull out single numbers:

```bash
python3 -c "
import json
s = json.load(open('results/fastp/SRR001.fastp.json'))['summary']
print('reads before:', s['before_filtering']['total_reads'])
print('reads after :', s['after_filtering']['total_reads'])
print('Q30 after   :', round(s['after_filtering']['q30_rate'] * 100, 1), '%')
"
```

**Trimmed reads (`.fastq.gz`):**

```bash
zcat results/fastp/SRR001_1.trimmed.fastq.gz | head -n 8
```

**Log file:**

```bash
cat logs/SRR001.fastp.log
```

### Exercise 3.1

Make a table with sample name, reads before and reads after for all samples, saved as `results/fastp/fastp_summary.tsv`. Which sample lost the most reads?

<details>
<summary>Solution</summary>

```bash
echo -e "sample\treads_before\treads_after" > results/fastp/fastp_summary.tsv

for sample in $(cat samples.txt)
do
    python3 -c "
import json
s = json.load(open('results/fastp/${sample}.fastp.json'))['summary']
print('${sample}', s['before_filtering']['total_reads'], s['after_filtering']['total_reads'], sep='\t')
" >> results/fastp/fastp_summary.tsv
done

column -t results/fastp/fastp_summary.tsv
```

Compare the before and after columns: the sample with the biggest difference (relative to its size) lost the most reads.

</details>

---

## 4. Kraken2: taxonomic classification

Kraken2 assigns each read to a taxon. We use it to check **what % of reads come from the *M. tuberculosis* complex (MTBC)**, and what else is present.

> **For this course:** Kraken2 databases are several GB, so trainees **don't run Kraken2**. Your trainer ran it and put one report per sample in `results/kraken2/` (named `<sample>.k2report`). You will **open and interpret** the reports.

<details>
<summary><b>Science and parameters: taxonomic classification with Kraken2 (click to expand)</b></summary>

**k-mers.** A k-mer is a short piece of sequence of length *k*. A 150 bp read contains many overlapping k-mers (with k = 35: 150 − 35 + 1 = 116).

**How Kraken2 classifies a read.**

1. The **database** is built from reference genomes. Every k-mer (stored in compact form as a *minimizer*) is linked to a taxon. If a k-mer occurs in several species, it is linked to their **lowest common ancestor (LCA)**: for example, a k-mer found in all mycobacteria is linked to the genus *Mycobacterium*.
2. For each read, Kraken2 looks up all its k-mers and counts the hits per taxon.
3. It places the read on the **branch of the taxonomy tree** with the most supporting hits.
4. With `--paired`, the k-mers of both mates are combined, so the pair gets one classification.

Reads with no matching k-mers are **unclassified**.

**Why we look at the MTBC level, not the species.** Members of the MTBC are extremely similar at the DNA level. Many k-mers are shared by all of them, so many reads can only be placed at the **complex** level. The clade total for "Mycobacterium tuberculosis complex" (column 2, and % in column 1) is therefore the most robust number for QC.

**The database matters.** Kraken2 can only recognise organisms that are in its database. A small database gives more unclassified reads and can assign reads to the wrong relative. Always record which database (and its date) you used.

**Parameters:**

| Option | Meaning | Default |
|--------|---------|---------|
| `--db` | database folder | required |
| `--paired` | treat the two files as mates | off |
| `--gzip-compressed` | input is gzipped | off |
| `--confidence` | fraction of a read's k-mers that must support a taxon; higher = fewer but more reliable calls | 0.0 |
| `--minimum-hit-groups` | minimum number of hit groups needed to classify a read | see `kraken2 --help` |
| `--report` | write the per-taxon summary report | off |
| `--output` | per-read output (we discard it with `/dev/null`) | stdout |
| `--threads` | threads | 1 |

**Interpreting the percentage.** Column 1 is the % of **all** reads, including unclassified ones. A sample with 85% MTBC and 14% unclassified may be perfectly clean; one with 60% MTBC and 30% of another bacterium is not.

</details>

### 4.1 Single sample (trainer demo)

```bash
conda activate kraken2_env
kraken2 --db /path/to/kraken2_db \
        --threads "$THREADS" \
        --paired \
        --gzip-compressed \
        --report results/kraken2/SRR001.k2report \
        --output /dev/null \
        results/fastp/SRR001_1.trimmed.fastq.gz results/fastp/SRR001_2.trimmed.fastq.gz
```

### 4.2 Batch (trainer demo)

```bash
for sample in $(cat samples.txt)
do
    kraken2 --db /path/to/kraken2_db --threads "$THREADS" --paired --gzip-compressed \
            --report results/kraken2/${sample}.k2report \
            --output /dev/null \
            results/fastp/${sample}_1.trimmed.fastq.gz results/fastp/${sample}_2.trimmed.fastq.gz
done
```

| Option | Meaning |
|--------|---------|
| `--db` | path to a pre-built database |
| `--paired` | R1 and R2 are classified together |
| `--report` | per-taxon summary: **the file we use** |
| `--output /dev/null` | throw away the very large per-read output |

<!-- TRAINER: name the database used (e.g. Standard-8 and its date). -->

### 4.3 Open the outputs

The report is a **tab-separated text file**:

```bash
less results/kraken2/SRR001.k2report
```

| Column | Meaning |
|--------|---------|
| 1 | % of **all** reads in this clade (this taxon and everything below it) |
| 2 | reads in this clade |
| 3 | reads assigned directly to this taxon |
| 4 | rank code: `U` unclassified, `R` root, `D` domain, `P` phylum, `C` class, `O` order, `F` family, `G` genus, `S` species; codes with a number (e.g. `G1`) are in-between ranks |
| 5 | NCBI taxonomy ID |
| 6 | name (indented to show the hierarchy) |

The MTBC is taxonomy ID **77643**, "Mycobacterium tuberculosis complex".

**Single sample: % MTBC, % unclassified, top species**

```bash
awk -F'\t' '$NF ~ /^ *Mycobacterium tuberculosis complex$/ {print "MTBC: " $1 "%"}' results/kraken2/SRR001.k2report
awk -F'\t' '$4 == "U" {print "Unclassified: " $1 "%"}' results/kraken2/SRR001.k2report
awk -F'\t' '$4 == "S"' results/kraken2/SRR001.k2report | sort -t$'\t' -k1,1gr | head -n 5
```

**Batch: one table for all samples**

```bash
echo -e "sample\tpct_MTBC" > results/kraken2/kraken2_summary.tsv

for sample in $(cat samples.txt)
do
    mtbc=$(awk -F'\t' '$NF ~ /^ *Mycobacterium tuberculosis complex$/ {print $1}' results/kraken2/${sample}.k2report)
    echo -e "${sample}\t${mtbc}" >> results/kraken2/kraken2_summary.tsv
done

column -t results/kraken2/kraken2_summary.tsv
```

### 4.4 Interpreting % MTBC

- **High % MTBC**, little else: clean TB sample.
- **Lower % MTBC** with a large share of **another species**: possible contamination or a mixed culture.
- **High % unclassified**: can happen with a small database or poor reads. On its own it doesn't prove contamination.

---

## 5. Snippy: variant calling

Snippy maps reads to the reference (BWA-MEM), calls variants (FreeBayes) and filters them, all in one command.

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

snippy --cpus "$THREADS" \
       --outdir results/snippy/SRR001 \
       --ref reference/H37Rv.gbk \
       --R1 results/fastp/SRR001_1.trimmed.fastq.gz \
       --R2 results/fastp/SRR001_2.trimmed.fastq.gz
```

> We use the **GenBank** reference so each variant is labelled with its gene. If the output folder already exists, Snippy stops: add `--force` to overwrite it.

### 5.2 Batch: all samples

```bash
cd ~/TB_Genomics_training

for sample in $(cat samples.txt)
do
    echo "snippy: $sample"
    snippy --cpus "$THREADS" --force --quiet \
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
| `snps.vcf` / `snps.vcf.gz` | VCF | variants in standard format |
| `snps.bam` (+ `.bai`) | BAM | reads aligned to H37Rv (used for coverage) |
| `snps.aligned.fa` | FASTA | reference with this sample's SNPs (`-` = no reads, `N` = low depth) |
| `snps.log` | text | every command Snippy ran |

### 5.4 Open the outputs

**Summary counts (`.txt`):**

```bash
cat results/snippy/SRR001/snps.txt
```

`Variant-SNP` is the number of single-base SNPs. Other lines (`Variant-INS`, `Variant-DEL`, `Variant-MNP`, `Variant-COMPLEX`) appear only if found. Nearby SNPs may be merged into one `complex` or `mnp` variant. `VariantTotal` is the sum.

**Variant table (`.tab`) in the terminal:**

```bash
column -t -s$'\t' results/snippy/SRR001/snps.tab | less -S
```

**Variant table (`.csv`) in Excel:**

```bash
wopen results/snippy/SRR001/snps.csv
```

**Variant table (`.html`) in the browser:**

```bash
wopen results/snippy/SRR001/snps.html
```

**VCF:**

```bash
grep -v "^##" results/snippy/SRR001/snps.vcf | less -S    # skip the ## header lines
grep -vc "^#" results/snippy/SRR001/snps.vcf               # number of variants
```

**BAM (binary: always open it with samtools):**

Samtools is also installed inside `snippy_env` (Snippy needs it), so this works without switching environment:

```bash
samtools view -H results/snippy/SRR001/snps.bam | head     # header
samtools view results/snippy/SRR001/snps.bam | head -n 3   # first 3 alignments
samtools flagstat results/snippy/SRR001/snps.bam           # mapping summary
```

**FASTA:**

```bash
grep ">" results/snippy/SRR001/snps.aligned.fa
head -c 300 results/snippy/SRR001/snps.aligned.fa
```

**Search the table**, for example for *rpoB* (the rifampicin resistance gene):

```bash
grep -w rpoB results/snippy/SRR001/snps.tab
```

> A variant in a resistance gene is **not** automatically a resistance call: many are harmless lineage markers. Resistance prediction is on Day 4.

### Exercise 5.1

Make a table of sample name and number of SNPs for all samples, saved as `results/snippy/snippy_summary.tsv`.

<details>
<summary>Solution</summary>

```bash
echo -e "sample\tn_snps" > results/snippy/snippy_summary.tsv

for sample in $(cat samples.txt)
do
    n=$(awk '$1 == "Variant-SNP" {print $2}' results/snippy/${sample}/snps.txt)
    echo -e "${sample}\t${n}" >> results/snippy/snippy_summary.tsv
done

column -t results/snippy/snippy_summary.tsv
```

</details>

---

## 6. Coverage with Samtools

Two measures:

- **Depth:** average reads per base (e.g. 80×)
- **Breadth:** % of the genome covered at a usable depth (e.g. 98% at ≥ 10×)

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

# overall summary
samtools coverage results/snippy/SRR001/snps.bam > results/samtools/SRR001.coverage.txt

# mean depth and % genome at >= 10x
samtools depth -a results/snippy/SRR001/snps.bam \
  | awk '{sum += $3; n++; if ($3 >= 10) c10++}
         END {printf "%.1f\t%.2f\n", sum/n, 100*c10/n}' \
  > results/samtools/SRR001.depth_summary.txt
```

`samtools depth -a` reports **every** position, including those with 0 reads. Without `-a` the zero positions are skipped and the mean looks too high.

### 6.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "samtools: $sample"
    samtools coverage results/snippy/${sample}/snps.bam > results/samtools/${sample}.coverage.txt

    samtools depth -a results/snippy/${sample}/snps.bam \
      | awk '{sum += $3; n++; if ($3 >= 10) c10++}
             END {printf "%.1f\t%.2f\n", sum/n, 100*c10/n}' \
      > results/samtools/${sample}.depth_summary.txt
done
```

### 6.3 Open the outputs

**`samtools coverage` output (tab-separated text):**

```bash
column -t results/samtools/SRR001.coverage.txt
```

```text
#rname     startpos  endpos   numreads  covbases  coverage  meandepth  meanbaseq  meanmapq
NC_000962  1         4411532  ...       ...       99.1      85.3       ...        ...
```

| Column | Meaning |
|--------|---------|
| `coverage` | % of bases covered by at least one read |
| `meandepth` | average depth |
| `meanmapq` | average mapping quality |

> The chromosome is called `NC_000962` (without `.3`) because Snippy took the name from the GenBank `LOCUS` line. That's normal.

**Depth summary (two numbers: mean depth, % ≥ 10×):**

```bash
cat results/samtools/SRR001.depth_summary.txt
```

**All samples side by side:**

```bash
for sample in $(cat samples.txt)
do
    echo -e "${sample}\t$(cat results/samtools/${sample}.depth_summary.txt)"
done
```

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
    -nt "$THREADS" \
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
        -nt "$THREADS" \
        --java-mem-size=4G \
        > logs/${sample}.qualimap.log 2>&1
done
```

> **Troubleshooting:** out-of-memory error → lower `--java-mem-size` (e.g. `2G`). Error about a display or X11 → run `unset DISPLAY` and try again.

### 7.3 Open the outputs

```bash
ls results/qualimap/SRR001
```

**HTML report (browser):**

```bash
wopen results/qualimap/SRR001/qualimapReport.html
```

Look at **Coverage across reference** (even, or big drops?), the **coverage histogram**, and the **mapping quality histogram**.

**Text summary:**

```bash
less results/qualimap/SRR001/genome_results.txt

grep -E "number of mapped reads|mean coverageData|coverageData >= 10X" \
     results/qualimap/SRR001/genome_results.txt
```

```text
     number of mapped reads = 1,234,567 (99.2%)
     mean coverageData = 85.3X
     There is a 98.9% of reference with a coverageData >= 10X
```

**Batch: mean coverage for all samples:**

```bash
for sample in $(cat samples.txt)
do
    echo -e "${sample}\t$(grep 'mean coverageData' results/qualimap/${sample}/genome_results.txt)"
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

<!-- TRAINER: fill in the thresholds here and in the script below. -->

| Metric | Source | PASS if |
|--------|--------|---------|
| Reads after trimming | fastp JSON | ≥ `____` |
| Mean depth | samtools | ≥ `____` × |
| % genome ≥ 10× | samtools | ≥ `____` % |
| % reads MTBC | Kraken2 report | ≥ `____` % |
| Number of SNPs | Snippy | *reported, not a pass/fail criterion* |

> **Discussion:** why is the SNP count not a pass/fail criterion? (Hint: H37Rv is lineage 4. How many SNPs would you expect for a lineage 4 strain compared with a lineage 3 or 7 strain? What might a *very* high count suggest?)

### 8.2 Step 1: collect the values

This step only uses `python3` and `awk`, which come with Ubuntu, so **no conda environment is needed**:

```bash
conda deactivate
cd ~/TB_Genomics_training
out=results/qc_summary/day2_qc_values.tsv

echo -e "sample\treads_after_trim\tmean_depth\tpct_10x\tpct_MTBC\tn_snps" > $out

for sample in $(cat samples.txt)
do
    # fastp: reads after trimming
    reads=$(python3 -c "import json; print(json.load(open('results/fastp/${sample}.fastp.json'))['summary']['after_filtering']['total_reads'])")

    # samtools: mean depth and % >= 10x (two values, tab-separated)
    depth=$(cat results/samtools/${sample}.depth_summary.txt)

    # kraken2: % MTBC (NA if there is no report)
    mtbc=NA
    if [ -f results/kraken2/${sample}.k2report ]; then
        mtbc=$(awk -F'\t' '$NF ~ /^ *Mycobacterium tuberculosis complex$/ {print $1}' results/kraken2/${sample}.k2report | tr -d ' ')
    fi

    # snippy: number of SNPs
    snps=$(awk '$1 == "Variant-SNP" {print $2}' results/snippy/${sample}/snps.txt)

    echo -e "${sample}\t${reads}\t${depth}\t${mtbc}\t${snps}" >> $out
done

column -t $out
```

### 8.3 Step 2: add PASS / FAIL

```bash
# ---- Thresholds (TRAINER: replace the 0s; 0 means "no check") ----
MIN_READS=0
MIN_DEPTH=0
MIN_PCT10X=0
MIN_MTBC=0
# ------------------------------------------------------------------

awk -F'\t' -v OFS='\t' \
    -v min_reads=$MIN_READS -v min_depth=$MIN_DEPTH \
    -v min_pct10x=$MIN_PCT10X -v min_mtbc=$MIN_MTBC '
    NR == 1 { print $0, "status", "fail_reasons"; next }
    {
        reasons = ""
        if ($2 < min_reads)  reasons = reasons "reads;"
        if ($3 < min_depth)  reasons = reasons "depth;"
        if ($4 < min_pct10x) reasons = reasons "breadth;"
        if (min_mtbc > 0 && ($5 == "NA" || $5 < min_mtbc)) reasons = reasons "mtbc;"
        status = (reasons == "") ? "PASS" : "FAIL"
        print $0, status, reasons
    }' results/qc_summary/day2_qc_values.tsv > results/qc_summary/day2_qc_table.tsv
```

- Each `if` checks one metric and adds a reason when it fails.
- A sample with **no** reasons passes.
- With all thresholds at 0, every sample passes. Fill in the real values agreed in class.
- If `MIN_MTBC` is set and a sample has no Kraken2 report (`NA`), it fails with reason `mtbc`.

### 8.4 Open the outputs

**Terminal:**

```bash
column -t -s$'\t' results/qc_summary/day2_qc_table.tsv
```

**Only the failing samples:**

```bash
awk -F'\t' 'NR == 1 || $7 == "FAIL"' results/qc_summary/day2_qc_table.tsv | column -t -s$'\t'
```

**Excel** (make a CSV copy first):

```bash
tr '\t' ',' < results/qc_summary/day2_qc_table.tsv > results/qc_summary/day2_qc_table.csv
wopen results/qc_summary/day2_qc_table.csv
```

### Exercise 8.1

1. Fill in the thresholds agreed in class and re-run [Step 2](#83-step-2-add-pass--fail).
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
| Sample list | `ls raw_reads/*_1.fastq.gz \| xargs -n 1 basename \| sed 's/_1.fastq.gz//' > samples.txt` |
| Batch loop | `for sample in $(cat samples.txt); do ...; done` |
| Download a run | `prefetch SRRxxxx && fasterq-dump --split-files SRRxxxx` |
| Trim and QC | `fastp -i R1 -I R2 -o out1 -O out2 -h x.html -j x.json` |
| % MTBC | `awk -F'\t' '$NF ~ /^ *Mycobacterium tuberculosis complex$/ {print $1}' x.k2report` |
| Call variants | `snippy --cpus 4 --outdir out --ref H37Rv.gbk --R1 r1 --R2 r2` |
| Coverage summary | `samtools coverage snps.bam` |
| Depth at every base | `samtools depth -a snps.bam` |
| Qualimap report | `qualimap bamqc -bam snps.bam -outdir dir` |
| Open in Windows | `wopen file.html` / `wopen file.csv` |
| View a TSV | `column -t -s$'\t' file.tsv \| less -S` |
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

---

## The pipeline at a glance

```text
 results/snippy/<sample>/snps.bam + snps.vcf.gz          (from Day 2)
        │
        ├──► samtools ──► results/samtools/<sample>.lowcov.bed   (positions to mask)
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
```

---

## Contents

1. [Set-up](#1-set-up-1)
2. [Why consensus genomes?](#2-why-consensus-genomes)
3. [Samtools: masking low-coverage positions](#3-samtools-masking-low-coverage-positions)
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

`samtools_env` already exists from Day 2. Create the others:

```bash
mamba create -n bcftools_env -y bcftools
mamba create -n snpsites_env -y snp-sites
mamba create -n snpdists_env -y snp-dists
mamba create -n iqtree_env   -y iqtree
```

Check:

```bash
conda activate bcftools_env; bcftools --version | head -n 1;  conda deactivate
conda activate snpsites_env; snp-sites -V;                     conda deactivate
conda activate snpdists_env; snp-dists -v;                     conda deactivate
conda activate iqtree_env;   iqtree3 --version | head -n 1;    conda deactivate
```

> **IQ-TREE version note:** the bioconda `iqtree` package now installs **IQ-TREE 3**, and the command is `iqtree3`. Older tutorials use `iqtree2`/`iqtree` and some older options (e.g. `-bb` instead of `-B`).
>
> **Trainer note:** in November 2026 these installed bcftools 1.25, snp-sites 2.5.1, snp-dists 1.2.0 and IQ-TREE 3.1.4.
>
> **Why no MAFFT?** Our consensus genomes are all built on H37Rv coordinates, so they are **already aligned** position by position. MAFFT is for sequences with different coordinates and would be slow and unnecessary here.

### 1.2 Results folders

```bash
cd ~/TB_Genomics_training
mkdir -p results/{samtools,bcftools,snp-sites,snp-dists,iqtree}
THREADS=4
cat samples.txt          # the sample list from Day 2
```

---

## 2. Why consensus genomes?

Snippy gave us, per sample, a **list of differences** from H37Rv. To compare samples with each other, we need each sample as a **full genome** so that, for example, position 761,155 can be compared across all samples.

A **consensus genome** is H37Rv with the sample's SNPs applied, and with **unreliable positions replaced by `N`**. If we left the H37Rv base at a position with too few reads, the sample would look like the reference there, which could hide a real difference.

---

## 3. Samtools: masking low-coverage positions

We make a BED file listing every region with depth below 10.

<details>
<summary><b>Science and parameters: why and how we mask low-coverage positions (click to expand)</b></summary>

**The problem.** A consensus genome starts as a copy of H37Rv, and the sample's variants are written into it. At a position with **no or too few reads**, there's no evidence for any base. If we left the H37Rv base there, the sample would *look* identical to H37Rv at that position, which is a claim we can't support.

**The consequence for transmission analysis.** Imagine two samples that really differ at a position, but one has 2× depth there. Without masking, the low-depth sample shows the reference base and the difference may be lost or wrongly created. Masking with `N` ("unknown") is the honest answer, and on the next steps unknown positions are excluded from the comparison.

**Why depth < 10?** We use the same threshold as Snippy's variant calling (`--mincov 10`): Snippy could not have called a variant at a position below 10×, so we also don't trust the reference base there.

**The BED format.** A BED file lists regions as `chromosome  start  end`. Starts are **0-based** and ends are 1-based, so the first base of a chromosome is written `chr 0 1`. Samtools positions are 1-based, so we subtract 1 from the start.

**Options used:**

| Option | Meaning |
|--------|---------|
| `samtools depth -a` | report every position, including depth 0 |
| `awk -v min=10` | pass the threshold into awk |
| `$3 < min` | column 3 of `samtools depth` output is the depth |

</details>

### 3.1 Single sample

```bash
conda activate samtools_env
cd ~/TB_Genomics_training

samtools depth -a results/snippy/SRR001/snps.bam \
  | awk -v min=10 '
      $3 < min {
          if ($1 == chr && $2 == end + 1) { end = $2 }
          else { if (chr != "") print chr "\t" start - 1 "\t" end
                 chr = $1; start = $2; end = $2 }
      }
      END { if (chr != "") print chr "\t" start - 1 "\t" end }' \
  > results/samtools/SRR001.lowcov.bed
```

The `awk` code joins neighbouring low-depth positions into one region per line. It prints `start - 1` because BED starts are **0-based** while samtools positions are 1-based.

### 3.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "low-coverage mask: $sample"
    samtools depth -a results/snippy/${sample}/snps.bam \
      | awk -v min=10 '
          $3 < min {
              if ($1 == chr && $2 == end + 1) { end = $2 }
              else { if (chr != "") print chr "\t" start - 1 "\t" end
                     chr = $1; start = $2; end = $2 }
          }
          END { if (chr != "") print chr "\t" start - 1 "\t" end }' \
      > results/samtools/${sample}.lowcov.bed
done
```

### 3.3 Open the outputs

A BED file is a **tab-separated text file**: chromosome, start (0-based), end.

```bash
head results/samtools/SRR001.lowcov.bed
wc -l results/samtools/SRR001.lowcov.bed                                     # number of regions
awk '{sum += $3 - $2} END {print sum " bases"}' results/samtools/SRR001.lowcov.bed   # total bases masked
```

**Batch: masked bases per sample:**

```bash
for sample in $(cat samples.txt)
do
    echo -e "${sample}\t$(awk '{sum += $3 - $2} END {print sum + 0}' results/samtools/${sample}.lowcov.bed)"
done
```

> **Optional: masking repetitive regions.** Many TB pipelines also mask regions where short reads map unreliably (PE/PPE genes, mobile elements). If your trainer provides such a BED file, add it to each sample's mask with `cat`. Check that its first column uses the **same chromosome name** as your BAM (`samtools view -H snps.bam | grep @SQ`).

---

## 4. bcftools: consensus genomes

**Reference:** we use Snippy's own copy, `results/snippy/<sample>/ref.fa`, because its chromosome name is guaranteed to match the VCF.

**Variants:** insertions and deletions would change the genome length, and the genomes would no longer line up. So we first keep only variants where REF and ALT have the **same length**.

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

# 1. keep same-length variants (SNPs and multi-base substitutions)
bcftools view -i 'strlen(REF)==strlen(ALT)' results/snippy/SRR001/snps.vcf.gz \
    -Oz -o results/bcftools/SRR001.subs.vcf.gz
bcftools index -f results/bcftools/SRR001.subs.vcf.gz

# 2. build the consensus, masking low-coverage regions with N
bcftools consensus \
    -f results/snippy/SRR001/ref.fa \
    -m results/samtools/SRR001.lowcov.bed \
    results/bcftools/SRR001.subs.vcf.gz \
  | sed "1s/.*/>SRR001/" \
  > results/bcftools/SRR001.consensus.fasta
```

| Part | Meaning |
|------|---------|
| `-i 'strlen(REF)==strlen(ALT)'` | include only same-length variants |
| `-Oz -o` | write a compressed VCF |
| `bcftools index` | index the VCF (required by `consensus`) |
| `-f` | reference FASTA |
| `-m` | mask: positions in this BED become `N` |
| `sed "1s/.*/>SRR001/"` | rename the FASTA header to the sample name |

### 4.2 Batch: all samples

```bash
for sample in $(cat samples.txt)
do
    echo "consensus: $sample"

    bcftools view -i 'strlen(REF)==strlen(ALT)' results/snippy/${sample}/snps.vcf.gz \
        -Oz -o results/bcftools/${sample}.subs.vcf.gz
    bcftools index -f results/bcftools/${sample}.subs.vcf.gz

    bcftools consensus \
        -f results/snippy/${sample}/ref.fa \
        -m results/samtools/${sample}.lowcov.bed \
        results/bcftools/${sample}.subs.vcf.gz \
        2> logs/${sample}.consensus.log \
      | sed "1s/.*/>${sample}/" \
      > results/bcftools/${sample}.consensus.fasta
done
```

### 4.3 Open the outputs

**Filtered VCF (`.vcf.gz`)**: compressed, so use `zcat` or `bcftools view`:

```bash
zcat results/bcftools/SRR001.subs.vcf.gz | grep -v "^##" | less -S
bcftools view -H results/bcftools/SRR001.subs.vcf.gz | wc -l     # number of variants kept
```

**Consensus genome (`.fasta`):**

```bash
f=results/bcftools/SRR001.consensus.fasta
grep ">" $f                                   # header: >SRR001
head -c 300 $f                                # first bases
grep -v ">" $f | tr -d '\n' | wc -c           # length: must be 4411532
grep -v ">" $f | tr -cd 'N' | wc -c           # number of N (masked) bases
```

**Batch: length and N count for every sample:**

```bash
for sample in $(cat samples.txt)
do
    f=results/bcftools/${sample}.consensus.fasta
    len=$(grep -v ">" $f | tr -d '\n' | wc -c)
    n=$(grep -v ">" $f | tr -cd 'N' | wc -c)
    echo -e "${sample}\tlength=${len}\tN=${n}"
done
```

> **Alternative:** Snippy already writes a masked genome per sample (`snps.aligned.fa`), and `snippy-core` can combine them. Building the consensus ourselves shows each step and lets you choose the depth cut-off and masks.

---

## 5. snp-sites: whole-genome SNP alignment

snp-sites works on **all samples at once**, so there's no separate single/batch step. The "single" input is one file containing every genome.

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

We add H37Rv so that it can be used as a reference point on the tree:

```bash
cd ~/TB_Genomics_training
first=$(head -n 1 samples.txt)

sed "1s/.*/>H37Rv/" results/snippy/${first}/ref.fa > results/snp-sites/all_consensus.fasta

for sample in $(cat samples.txt)
do
    cat results/bcftools/${sample}.consensus.fasta >> results/snp-sites/all_consensus.fasta
done
```

### 5.2 Keep only variable sites

```bash
conda activate snpsites_env
snp-sites -c -o results/snp-sites/core.aln results/snp-sites/all_consensus.fasta
```

| Option | Meaning |
|--------|---------|
| `-c` | keep only columns with **exclusively A, C, G or T** (drops any column with an `N` or `-` in any sample) |
| `-o` | output file |

### 5.3 Count constant sites (for IQ-TREE)

```bash
snp-sites -C results/snp-sites/all_consensus.fasta > results/snp-sites/constant_sites.txt
cat results/snp-sites/constant_sites.txt
```

Four numbers: constant A, C, G and T sites that were removed. IQ-TREE needs these.

### 5.4 Open the outputs

**Sequence names and lengths** (every sequence must have the same length):

```bash
awk '/^>/ {if (name) print name, len; name = substr($0, 2); len = 0; next}
     {len += length($0)}
     END {print name, len}' results/snp-sites/all_consensus.fasta

awk '/^>/ {if (name) print name, len; name = substr($0, 2); len = 0; next}
     {len += length($0)}
     END {print name, len}' results/snp-sites/core.aln
```

The first command should show 4,411,532 for every genome. The second shows the number of **variable sites** in `core.aln`.

**Look at the SNP alignment:**

```bash
head -n 4 results/snp-sites/core.aln | cut -c1-80
```

> **Why `-c`?** It makes sure distances and the tree only use positions where **every** sample has a confident base. A sample with lots of low coverage removes those positions for everyone, which is one more reason to exclude poor samples on Day 2.

---

## 6. snp-dists: SNP distance matrix

snp-dists also works on the whole alignment at once.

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

# matrix format (one row and one column per sample)
snp-dists results/snp-sites/core.aln > results/snp-dists/snp_distances.tsv

# long format (one pair per line): easier to filter
snp-dists -m results/snp-sites/core.aln > results/snp-dists/snp_distances_long.tsv

# CSV copy for Excel
snp-dists -c results/snp-sites/core.aln > results/snp-dists/snp_distances.csv
```

| Option | Meaning |
|--------|---------|
| *(none)* | tab-separated matrix |
| `-m` | "molten" (long) format: sample1, sample2, distance |
| `-c` | use commas instead of tabs (CSV) |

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
wopen results/snp-dists/snp_distances.csv
```

> In Excel, try **Home → Conditional Formatting → Color Scales** to make close pairs stand out.

**Long format:**

```bash
head results/snp-dists/snp_distances_long.tsv
```

**Pairs within 12 SNPs** (each pair once, ignoring H37Rv):

```bash
awk -F'\t' '$1 < $2 && $1 != "H37Rv" && $2 != "H37Rv" && $3 <= 12' \
    results/snp-dists/snp_distances_long.tsv | sort -t$'\t' -k3,3n
```

`$1 < $2` keeps each pair once (A–B, not also B–A) and removes self-comparisons.

---

## 7. IQ-TREE: maximum-likelihood phylogeny

IQ-TREE finds the substitution model and tree that best explain the alignment, and calculates branch support. It also uses the whole alignment at once.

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
        -fconst "$CONST" \
        -m MFP \
        -B 1000 \
        --alrt 1000 \
        -o H37Rv \
        -T AUTO \
        --prefix results/iqtree/core
```

| Option | Meaning |
|--------|---------|
| `-s` | input alignment |
| `-fconst a,c,g,t` | add back the constant sites removed by snp-sites, so branch lengths are correct |
| `-m MFP` | ModelFinder Plus: pick the best substitution model, then build the tree |
| `-B 1000` | 1000 ultrafast bootstrap replicates |
| `--alrt 1000` | 1000 SH-aLRT replicates (a second support test) |
| `-o H37Rv` | draw the tree with H37Rv as outgroup |
| `-T AUTO` | choose the number of threads automatically |
| `--prefix` | start of every output file name |

> **Alternative to `-fconst`:** `-m MFP+ASC` (ascertainment bias correction for SNP-only alignments). Use one or the other, not both.
>
> To re-run IQ-TREE with the same prefix, add `--redo`.

### 7.2 Output files

| File | Type | Contents |
|------|------|----------|
| `core.treefile` | Newick text | **the final tree**: open this in iTOL/FigTree |
| `core.iqtree` | text report | chosen model, likelihood, tree drawn in text |
| `core.log` | text | everything printed on screen |
| `core.contree` | Newick text | bootstrap consensus tree |
| `core.mldist` | text matrix | ML distances between samples |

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

- `( , )` group samples into clades
- numbers after `:` are branch lengths
- labels such as `98.5/100` are **SH-aLRT % / UFBoot %** support

**The log:**

```bash
tail -n 20 results/iqtree/core.log
```

**Open the folder in Windows** (to upload the tree to iTOL):

```bash
wopen results/iqtree
```

### 7.4 Reading branch support

The IQ-TREE documentation suggests trusting a clade when **SH-aLRT ≥ 80%** and **UFBoot ≥ 95%**. Check the current IQ-TREE manual before teaching this.

> **About rooting with H37Rv:** H37Rv is a lineage 4 laboratory strain, not the true root of the MTBC. It gives a convenient, consistent picture. For deep evolutionary questions, trees are often rooted on a lineage 1 or 7 strain, *M. canettii*, or by midpoint rooting. For finding transmission clusters, the rooting choice doesn't change which samples group together.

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

1. Go to <https://itol.embl.de> → **Upload a tree**. Upload `results/iqtree/core.treefile` (use `wopen results/iqtree` to find it), or paste its contents.
2. In the **Control panel**:
   - **Basic → Display mode:** rectangular or circular
   - **Advanced → Bootstraps/metadata → Display:** show support values
   - Click a branch → **Tree structure → Reroot the tree here**
3. On Days 4 and 5 you'll **drag annotation files** (lineage, resistance, clusters) onto the tree.

### Option B: FigTree (desktop)

1. Download from <https://github.com/rambaut/figtree/releases> (Windows `.zip`, needs Java).
2. Open `core.treefile`. When asked, name the node labels `support`.
3. **Reroot:** select a branch → *Reroot*. **Node Labels:** tick and choose `support`.

> **Trainer note:** check the FigTree download and Java requirement before the course, or use iTOL only.

---

## 9. Day 3 exercises

### Exercise 9.1: Interpret the SNP distance matrix

1. Which two samples are **most similar**? How many SNPs apart?
2. Which sample is **most distant** from the others?
3. How many SNPs separate each sample from H37Rv? Why are some much further than others?

<details>
<summary>Solution</summary>

```bash
# 1. closest pair
awk -F'\t' '$1 < $2 && $1 != "H37Rv" && $2 != "H37Rv"' \
    results/snp-dists/snp_distances_long.tsv | sort -t$'\t' -k3,3n | head -n 1

# 2. mean distance from each sample to the others
awk -F'\t' '$1 != $2 && $1 != "H37Rv" && $2 != "H37Rv" {sum[$1] += $3; n[$1]++}
            END {for (s in sum) printf "%s\t%.0f\n", s, sum[s]/n[s]}' \
    results/snp-dists/snp_distances_long.tsv | sort -t$'\t' -k2,2nr

# 3. distance to H37Rv
awk -F'\t' '$1 == "H37Rv" && $2 != "H37Rv"' results/snp-dists/snp_distances_long.tsv
```

H37Rv is lineage 4. Samples from other lineages (e.g. lineage 3, or the "ancient" lineage 7) differ from it at many more positions. You'll confirm the lineages on Day 4.

</details>

### Exercise 9.2: Identify possible clusters

List pairs of samples within **5 SNPs**, then within **12 SNPs**.

<details>
<summary>Solution</summary>

```bash
for t in 5 12
do
    echo "== pairs within $t SNPs =="
    awk -F'\t' -v t=$t '$1 < $2 && $1 != "H37Rv" && $2 != "H37Rv" && $3 <= t' \
        results/snp-dists/snp_distances_long.tsv
done
```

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
| Activate a tool's environment | `conda activate samtools_env` / `bcftools_env` / `snpsites_env` / `snpdists_env` / `iqtree_env` |
| Low-coverage BED | `samtools depth -a snps.bam \| awk ... > lowcov.bed` |
| Keep same-length variants | `bcftools view -i 'strlen(REF)==strlen(ALT)' in.vcf.gz -Oz -o out.vcf.gz` |
| Index a VCF | `bcftools index -f out.vcf.gz` |
| Consensus | `bcftools consensus -f ref.fa -m lowcov.bed out.vcf.gz > cons.fa` |
| View a compressed VCF | `zcat file.vcf.gz \| grep -v "^##" \| less -S` |
| Variable sites | `snp-sites -c -o core.aln all.fasta` |
| Constant sites | `snp-sites -C all.fasta` |
| SNP matrix (TSV / CSV / long) | `snp-dists core.aln` / `snp-dists -c core.aln` / `snp-dists -m core.aln` |
| ML tree | `iqtree3 -s core.aln -fconst "$CONST" -m MFP -B 1000 --alrt 1000 -o H37Rv -T AUTO --prefix core` |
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

---

## The pipeline at a glance

```text
 results/fastp/<sample>_1/_2.trimmed.fastq.gz          (from Day 2)
        │
        ├──► TB-Profiler ──► results/tbprofiler/      lineage + resistance (WHO catalogue)
        │         └── collate ──► tbprofiler.txt + iTOL files
        │
        └──► tbtamr ───────► results/tbtamr/<sample>/  resistance (WHO catalogue)
                    │
                    ▼
        results/comparison/tool_comparison.tsv        side-by-side + agreement
```

---

## Contents

1. [Background](#1-background)
2. [Set-up](#2-set-up)
3. [TB-Profiler](#3-tb-profiler)
4. [tbtamr](#4-tbtamr)
5. [Comparing the two tools](#5-comparing-the-two-tools)
6. [Group exercise: final summary table](#6-group-exercise-final-summary-table)
7. [Cheat sheet](#7-cheat-sheet)
8. [References](#8-references)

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

<!-- TRAINER: add your own local data/figures here. -->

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

> **Trainer note:** in November 2026 this gave TB-Profiler 7.0.1 (with its built-in `who_v3` database) and tbtamr 1.0.4. Check `tb-profiler list_db` before the course; `tb-profiler update_tbdb` downloads the latest database if needed.
>
> **Lineage with tbtamr:** tbtamr does **not** call lineage by default. Its `--call_lineage` option needs an extra package (pathogen-profiler) that we could not install alongside tbtamr's reads pipeline from bioconda. In this course, **lineage comes from TB-Profiler**, and tbtamr is used for **resistance**.

### 2.2 Results folders

```bash
cd ~/TB_Genomics_training
mkdir -p results/{tbprofiler,tbtamr,comparison}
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
        > logs/${sample}.tbprofiler.log 2>&1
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
| `--itol` | also write annotation files for iTOL (used on Day 5) |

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
wopen results/tbprofiler/tbprofiler.variants.csv
```

**iTOL file (text):**

```bash
head -n 15 results/tbprofiler/tbprofiler.lineage.itol.txt
```

**Batch: lineage and resistance type for all samples:**

```bash
for sample in $(cat samples.txt)
do
    grep -E "^Strain|^Drug-resistance" results/tbprofiler/results/${sample}.results.txt \
      | tr '\n' '\t' | sed "s/^/${sample}\t/"
    echo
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

# 2. MDR-TB samples and their rifampicin / isoniazid mutations
awk -F'\t' 'NR == 1 {for (i = 1; i <= NF; i++) col[$i] = i}
            $col["drtype"] == "MDR-TB" {print $1, $col["rifampicin"], $col["isoniazid"]}' \
    results/tbprofiler/tbprofiler.txt
```

The `awk` code finds columns by **name** (from the header line), so it works even if the column order changes between TB-Profiler versions.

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
        > ../../logs/${sample}.tbtamr.log 2>&1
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
wopen results/tbtamr/SRR001/tbtamr_linelist_report.csv
```

**Report in the terminal:** the file has one header row and one data row, with many columns. Turn it sideways so each column is one line:

```bash
python3 -c "
import csv
row = next(csv.DictReader(open('results/tbtamr/SRR001/tbtamr_linelist_report.csv')))
for key, value in row.items():
    print(f'{key:40} {value}')
" | less
```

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
    python3 -c "
import csv
row = next(csv.DictReader(open('results/tbtamr/${sample}/tbtamr_linelist_report.csv')))
print('${sample}', row['Predicted drug resistance'], sep='\t')
"
done
```

---

## 5. Comparing the two tools

<details>
<summary><b>Science: why compare tools? (click to expand)</b></summary>

Genotypic resistance prediction is a chain of decisions: which reads to keep, how to call variants, which thresholds to apply, which catalogue version to use, and how to turn mutations into a drug call. Two well-designed tools can make **different choices at any step**, so comparing them shows you where a result is robust and where it depends on settings.

- **Agreement** between independent tools increases confidence.
- **Disagreement** is a signal to investigate: look at depth, allele frequency, strand support and catalogue version at that position.
- Neither tool is a "gold standard". The reference for resistance is **phenotypic DST**, and published comparisons measure each tool's sensitivity and specificity against it.

**Why we compare rifampicin and isoniazid.** These two drugs define MDR-TB, the most important clinical category, and their main resistance mutations (e.g. *rpoB* S450L, *katG* S315T) are well characterised.

</details>

### 5.1 Build the comparison table

We compare the **overall prediction**, and check agreement on the two key drugs, **rifampicin** and **isoniazid**. Save this script as `scripts/compare_tb_tools.py`:

```python
# compare_tb_tools.py: TB-Profiler vs tbtamr, one row per sample
# Run from ~/TB_Genomics_training:  python3 scripts/compare_tb_tools.py
import csv

# TB-Profiler collated table (tab-separated)
tbp = {}
for row in csv.DictReader(open("results/tbprofiler/tbprofiler.txt"), delimiter="\t"):
    tbp[row["sample"]] = row

out = open("results/comparison/tool_comparison.tsv", "w")
header = ["Sample", "TB-Profiler Lineage", "TB-Profiler Resistance",
          "tbtamr Lineage", "tbtamr Resistance",
          "RIF (TBP/tbtamr)", "INH (TBP/tbtamr)", "Agreement"]
print(*header, sep="\t", file=out)

for sample in open("samples.txt").read().split():
    p = tbp[sample]
    t = next(csv.DictReader(open(f"results/tbtamr/{sample}/tbtamr_linelist_report.csv")))

    # TB-Profiler: "-" means no mutation found for that drug
    p_rif = "S" if p["rifampicin"] == "-" else "R"
    p_inh = "S" if p["isoniazid"] == "-" else "R"
    # tbtamr: "Resistant" or "Susceptible"
    t_rif = "R" if t["Rifampicin - interpretation"] == "Resistant" else "S"
    t_inh = "R" if t["Isoniazid - interpretation"] == "Resistant" else "S"

    agree = "YES" if (p_rif == t_rif and p_inh == t_inh) else "NO"

    print(sample, p["sub_lineage"], p["drtype"],
          "not called", t["Predicted drug resistance"],
          f"{p_rif}/{t_rif}", f"{p_inh}/{t_inh}", agree, sep="\t", file=out)

out.close()
print("Written: results/comparison/tool_comparison.tsv")
```

Run it:

```bash
cd ~/TB_Genomics_training
python3 scripts/compare_tb_tools.py
```

### 5.2 Open the outputs

**Terminal:**

```bash
column -t -s$'\t' results/comparison/tool_comparison.tsv | less -S
```

**Only the disagreements:**

```bash
awk -F'\t' 'NR == 1 || $8 == "NO"' results/comparison/tool_comparison.tsv | column -t -s$'\t'
```

**Excel:**

```bash
tr '\t' ',' < results/comparison/tool_comparison.tsv > results/comparison/tool_comparison.csv
wopen results/comparison/tool_comparison.csv
```

### 5.3 Investigating a disagreement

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

### Exercise 5.1

1. For how many samples do the tools agree?
2. For each disagreement, check the depth at the relevant position. Does depth explain it?
3. Which tool's result would you report, and what would you recommend to the laboratory?

<details>
<summary>Discussion</summary>

- If a disagreement is explained by **low depth** at the position, neither tool is "wrong": they apply different evidence thresholds. The safest action is to flag the sample: **report the possible resistance, note the low depth, and recommend phenotypic DST or re-sequencing at higher depth**.
- Disagreements caused by **catalogue versions** should be resolved by checking the mutation in the current WHO catalogue (`tbtamr search -q rpoB_p.Ser450Leu` looks up a mutation in tbtamr's catalogue).

</details>

---

## 6. Group exercise: final summary table

In groups, produce a final table of lineage and predicted resistance for all samples:

| Sample | Lineage | Resistance type | Key mutations | Tools agree? | Comment |
|--------|---------|-----------------|---------------|--------------|---------|
| SRR001 | | | | | |
| … | | | | | |

Start from `results/comparison/tool_comparison.tsv` and the TB-Profiler variant table. Use the **Comment** column for samples that need follow-up (disagreement, low depth, QC concerns from Day 2). Save your table as `results/comparison/final_summary.tsv` (or `.csv`).

---

## 7. Cheat sheet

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
| Open CSV in Excel | `wopen file.csv` |

---

## 8. References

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

| Time | Session |
|------|---------|
| 09:00–10:30 | Concepts |
| 10:30–10:45 | Break |
| 10:45–11:45 | Practical |
| after 11:45 | Group presentations |

---

## The pipeline at a glance

```text
 results/snp-dists/snp_distances_long.tsv     (Day 3)
        │
        ▼
 cluster_snps.py ──► results/clusters/clusters_5snp.tsv, clusters_12snp.tsv
        │
        ├──► results/itol/clusters_12snp.itol.txt  ┐
 results/tbprofiler/*.itol.txt (Day 4) ──────────► ├─► drag onto core.treefile in iTOL
        │                                          ┘
        └──► results/clusters/edges_12snp.tsv ──► (optional) network in Cytoscape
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
8. [References](#8-references-1)

---

## 1. Concepts

*09:00–10:30*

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

Today's steps only use `python3` and `awk`, which come with Ubuntu, so **no conda environment is needed**:

```bash
conda deactivate
cd ~/TB_Genomics_training
mkdir -p results/{clusters,itol} scripts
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

*10:45 onwards*

We use **single-linkage** clustering: two samples are in the same cluster if they are within the threshold of **each other, or of any other sample in the cluster**. So if A–B = 3 and B–C = 4, then A, B and C form one cluster, even if A–C = 7.

<details>
<summary><b>Science and parameters: SNP thresholds and single-linkage clustering (click to expand)</b></summary>

**The molecular clock idea.** If *M. tuberculosis* gains about 0.5 SNPs per genome per year (Walker *et al.*, 2013), two isolates from a direct transmission event that happened a few years ago should differ by only a few SNPs. Mutations happen randomly, so the number varies. That's why thresholds are set somewhat **above** the expected average: 5 SNPs covers most links within about 3 years, and 12 SNPs is a more generous upper limit.

**What the threshold does.** A threshold turns a matrix of numbers into a yes/no decision for every pair: "close enough to be possibly linked" or "not". A lower threshold gives fewer, tighter clusters (more specific, but may miss real links). A higher threshold gives more and bigger clusters (more sensitive, but includes more unrelated pairs).

**Single-linkage clustering.** Clusters are formed by **chaining**: if A–B and B–C are both within the threshold, A, B and C are in one cluster, even if A–C is above it. This matches how transmission works (A may have infected B, and B infected C), but it also means clusters can grow long chains through intermediate samples.

**How the script works:**

1. Read every pair from `snp_distances_long.tsv` (skipping H37Rv).
2. Put each sample in its own group.
3. For every pair within the threshold, **merge** the two samples' groups.
4. Groups with two or more samples become clusters `C1`, `C2`, …; the rest are `unclustered`.

**Arguments:**

| Argument | Meaning |
|----------|---------|
| 1 | input file (snp-dists long format) |
| 2 | SNP threshold (pairs with distance ≤ threshold are linked) |
| 3 | output file |

**Output columns:** `sample`, `cluster` (C1, C2, … or `unclustered`), `cluster_size`.

</details>

### 3.1 The clustering script

Save as `scripts/cluster_snps.py`:

```python
# cluster_snps.py: single-linkage clusters from snp-dists long format
# Usage: python3 scripts/cluster_snps.py <snp_distances_long.tsv> <threshold> <output.tsv>
import sys

infile, threshold, outfile = sys.argv[1], int(sys.argv[2]), sys.argv[3]

# 1. read the pairs, skipping H37Rv
samples = set()
close_pairs = []
for line in open(infile):
    a, b, dist = line.split()
    if "H37Rv" in (a, b):
        continue
    samples.update([a, b])
    if a < b and int(dist) <= threshold:
        close_pairs.append((a, b))

# 2. start with every sample in its own group, then merge close pairs
group = {s: {s} for s in samples}
for a, b in close_pairs:
    if group[a] is not group[b]:
        merged = group[a] | group[b]
        for s in merged:
            group[s] = merged

# 3. number the clusters (groups with 2 or more samples)
clusters = []
for g in group.values():
    if len(g) > 1 and g not in clusters:
        clusters.append(g)

with open(outfile, "w") as out:
    print("sample", "cluster", "cluster_size", sep="\t", file=out)
    for s in sorted(samples):
        g = group[s]
        name = f"C{clusters.index(g) + 1}" if g in clusters else "unclustered"
        print(s, name, len(g), sep="\t", file=out)

print(f"{len(clusters)} cluster(s) at <= {threshold} SNPs -> {outfile}")
```

### 3.2 Single threshold

```bash
python3 scripts/cluster_snps.py \
    results/snp-dists/snp_distances_long.tsv 5 \
    results/clusters/clusters_5snp.tsv
```

### 3.3 Batch: several thresholds

```bash
for t in 5 12
do
    python3 scripts/cluster_snps.py \
        results/snp-dists/snp_distances_long.tsv $t \
        results/clusters/clusters_${t}snp.tsv
done
```

### 3.4 Open the outputs

**Terminal:**

```bash
column -t results/clusters/clusters_5snp.tsv
column -t results/clusters/clusters_12snp.tsv
```

**Only clustered samples:**

```bash
awk -F'\t' '$2 != "unclustered"' results/clusters/clusters_12snp.tsv | column -t
```

**Both thresholds side by side:**

```bash
paste results/clusters/clusters_5snp.tsv results/clusters/clusters_12snp.tsv \
  | cut -f1,2,5 | column -t
```

**Excel:**

```bash
tr '\t' ',' < results/clusters/clusters_12snp.tsv > results/clusters/clusters_12snp.csv
wopen results/clusters/clusters_12snp.csv
```

### Exercise 3.1

1. How many clusters are there at ≤ 5 SNPs and at ≤ 12 SNPs?
2. Which samples join a cluster at 12 SNPs but not at 5 SNPs? How would you interpret them?
3. Look up the maximum distance **within** each cluster in the SNP matrix.

<details>
<summary>Solution</summary>

```bash
# 1. list the cluster names at each threshold
cut -f2 results/clusters/clusters_5snp.tsv  | grep -v -e cluster -e unclustered | sort -u
cut -f2 results/clusters/clusters_12snp.tsv | grep -v -e cluster -e unclustered | sort -u

# 2. clustered at 12 but not at 5
paste results/clusters/clusters_5snp.tsv results/clusters/clusters_12snp.tsv \
  | awk -F'\t' '$2 == "unclustered" && $5 != "unclustered" {print $1}'

# 3. distances between members of one cluster (replace C1 with your cluster)
members=$(awk -F'\t' '$2 == "C1" {print $1}' results/clusters/clusters_12snp.tsv | tr '\n' ' ')
for a in $members; do for b in $members; do
    awk -F'\t' -v a=$a -v b=$b '$1 == a && $2 == b && a < b' results/snp-dists/snp_distances_long.tsv
done; done
```

Samples that cluster at 12 but not at 5 SNPs are **possibly** linked: the link may be older, or indirect (through unsampled cases). These need epidemiological information before drawing conclusions.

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

### 4.1 Lineage and resistance (from TB-Profiler)

TB-Profiler already made iTOL files on Day 4 (`tb-profiler collate --itol`). Copy them to `results/itol`:

```bash
cp results/tbprofiler/tbprofiler.lineage.itol.txt results/itol/
cp results/tbprofiler/tbprofiler.dr.itol.txt results/itol/
```

### 4.2 Clusters: make an iTOL colour strip

An iTOL colour-strip file is plain text: a few settings, then `DATA`, then one line per sample with its colour and label.

**Single threshold:**

```bash
t=12
out=results/itol/clusters_${t}snp.itol.txt

printf "DATASET_COLORSTRIP\nSEPARATOR TAB\nDATASET_LABEL\tClusters (<=${t} SNPs)\nCOLOR\t#000000\nDATA\n" > $out

awk -F'\t' 'NR > 1 && $2 != "unclustered" {
    split("#e41a1c #377eb8 #4daf4a #984ea3 #ff7f00 #a65628 #f781bf #999999", colours, " ")
    n = substr($2, 2) + 0                       # C1 -> 1, C2 -> 2, ...
    print $1 "\t" colours[(n - 1) % 8 + 1] "\t" $2
}' results/clusters/clusters_${t}snp.tsv >> $out
```

**Batch: both thresholds:**

```bash
for t in 5 12
do
    out=results/itol/clusters_${t}snp.itol.txt
    printf "DATASET_COLORSTRIP\nSEPARATOR TAB\nDATASET_LABEL\tClusters (<=${t} SNPs)\nCOLOR\t#000000\nDATA\n" > $out
    awk -F'\t' 'NR > 1 && $2 != "unclustered" {
        split("#e41a1c #377eb8 #4daf4a #984ea3 #ff7f00 #a65628 #f781bf #999999", colours, " ")
        n = substr($2, 2) + 0
        print $1 "\t" colours[(n - 1) % 8 + 1] "\t" $2
    }' results/clusters/clusters_${t}snp.tsv >> $out
done
```

Unclustered samples get no colour.

### 4.3 Open the outputs

**The iTOL files are text:**

```bash
cat results/itol/clusters_12snp.itol.txt
head -n 15 results/itol/tbprofiler.lineage.itol.txt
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

**Open the folder in Windows** to drag the files into iTOL:

```bash
wopen results/itol
```

### 4.4 Put it together in iTOL

1. Upload `results/iqtree/core.treefile` to <https://itol.embl.de> (as on Day 3).
2. Root on H37Rv (click the H37Rv branch → *Tree structure* → *Reroot the tree here*).
3. **Drag and drop** each file from `results/itol/` onto the tree:
   - `tbprofiler.lineage.itol.txt`
   - `tbprofiler.dr.itol.txt`
   - `clusters_12snp.itol.txt` (and/or `clusters_5snp.itol.txt`)
4. Export the figure: **Export → PNG / SVG / PDF**. Save it in `results/itol/`.

> **Sample names must match exactly** between the tree and the annotation files (e.g. `SRR001` in both). If a strip doesn't appear, check for differences in names.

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

A network shows samples as **nodes** and close pairs as **edges** (lines).

<details>
<summary><b>Science: networks vs trees (click to expand)</b></summary>

A **tree** shows inferred common ancestors. A **network** (graph) shows only the **samples** (nodes) and the **pairs** that are close (edges). Networks are easy to read for outbreak investigations: each connected group is a cluster, and the edge labels show how close each pair is.

**What an edge does *not* mean:** it doesn't show **who infected whom**. Two linked samples may both have been infected by a third person who was never sampled. Direction of transmission needs more information (dates, epidemiology) or specialised methods that combine genomic and time data.

**The edge list** is a simple table: `source`, `target`, `snps`. Most network tools (Cytoscape, Gephi, R/igraph, Python/networkx) can import this format.

</details>

### 5.1 Make an edge list

**Single threshold:**

```bash
t=12
echo -e "source\ttarget\tsnps" > results/clusters/edges_${t}snp.tsv
awk -F'\t' -v t=$t '$1 < $2 && $1 != "H37Rv" && $2 != "H37Rv" && $3 <= t' \
    results/snp-dists/snp_distances_long.tsv >> results/clusters/edges_${t}snp.tsv
```

**Batch:**

```bash
for t in 5 12
do
    echo -e "source\ttarget\tsnps" > results/clusters/edges_${t}snp.tsv
    awk -F'\t' -v t=$t '$1 < $2 && $1 != "H37Rv" && $2 != "H37Rv" && $3 <= t' \
        results/snp-dists/snp_distances_long.tsv >> results/clusters/edges_${t}snp.tsv
done
```

### 5.2 Open the outputs

**Terminal:**

```bash
column -t results/clusters/edges_12snp.tsv
```

**Network view (Cytoscape, free desktop software):**

1. Install Cytoscape from <https://cytoscape.org>.
2. **File → Import → Network from File** → choose `edges_12snp.tsv` (use `wopen results/clusters` to find it).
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

<!-- TRAINER: if available, provide a small mock metadata table (sample, district, date, household) for this exercise. -->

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
