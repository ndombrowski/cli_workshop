# Notes: Introduction to the command line

This notebook documents the analysis of a small ITS amplicon sequencing dataset: 4 samples (Sample-DUMMY1 to Sample-DUMMY4), with an R1 and an R2 file for each sample. The data came as `seq_project.tar.gz` from the GitHub page of the workshop.

On day 1, I worked on my own computer, in `~/data_analysis`. I downloaded the data, looked at it and counted the lines in each file. On day 2, I copied the data to the Crunchomics HPC (`~/personal/data_analysis`). There, I made read statistics with seqkit, cleaned the reads with fastp and made read statistics of the cleaned reads.

## Software

On Crunchomics:

- seqkit v2.7.0 (already installed on Crunchomics)
- fastp v1.4.0 (my own installation, conda environment `fastp_1.4.0`). Crunchomics has fastp 1.0.1, but I wanted the newest version, 1.4.0
- conda 23.3.1 (from `conda --version`), installed with Miniforge into `/zfs/omics/personal/uvanetid/miniforge3`. I installed it into my personal folder (500 GB), because my home folder only has 25 GB

```bash
# On Crunchomics: install Miniforge into my personal folder (only needed once)
cd /zfs/omics/personal/$USER
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh -b -p /zfs/omics/personal/$USER/miniforge3

# Set up conda for bash (only needed once)
/zfs/omics/personal/$USER/miniforge3/bin/conda init
source ~/.bashrc
conda --version

# Remove the installer
rm Miniforge3-$(uname)-$(uname -m).sh

# Make an environment with fastp 1.4.0
mamba create -n fastp_1.4.0 -c bioconda fastp=1.4.0

# Check: inside the environment, bash finds fastp 1.4.0
conda activate fastp_1.4.0
which fastp
fastp --version
```

## Setting up the project folder

I made a project folder for this workshop in my home directory.

```bash
# Go to the home directory and make the project folder with a data folder inside
cd ~
mkdir data_analysis
mkdir -p data_analysis/data

# Make the notebook
touch data_analysis/notes.md

# Make a results folder for the output of the analyses
cd data_analysis
mkdir results
```

## Getting the data

```bash
# Download the data
# Downloaded from GitHub (link provided by course instructor), on 01.11.2026
cd ~/data_analysis
wget https://raw.githubusercontent.com/ndombrowski/cli_workshop/main/data/seq_project.tar.gz

# Move the tar file into the data folder and extract it there
mv seq_project.tar.gz data/
tar -xvf data/seq_project.tar.gz -C data

# Remove the tar file, we only need the extracted data
rm data/seq_project.tar.gz

# Check: list all sequence files
ls data/seq_project/*/*.gz
```

The data has 4 folders, one per sample (2 users with 2 samples each).
Each folder has 2 files, R1 and R2, so 8 `.fastq.gz` files in total.

## Looking at the data

```bash
# Make a list of all fastq files with their paths
ls data/seq_project/*/* > fastq_paths.txt

# Make a list of the file names only, without the folder names
cut -f4 -d "/" fastq_paths.txt > fastq_files.txt

# Check: we expect 8 files
wc -l fastq_paths.txt

# Check: as many R1 as R2 files
ls data/seq_project/*/*R1*gz | wc -l
ls data/seq_project/*/*R2*gz | wc -l

# Look at the first reads of one file, without decompressing it
zcat data/seq_project/barcode001_User1_ITS_1_L001/Sample-DUMMY1_R1.fastq.gz | head

# Count the lines in one file
zcat data/seq_project/barcode001_User1_ITS_1_L001/Sample-DUMMY1_R2.fastq.gz | wc -l
```

There are 8 files, 4 R1 and 4 R2, so every sample has both.
Sample-DUMMY1_R2 has 179,384 lines, so 179,384 / 4 = 44,846 reads.

## Counting lines per file

`results/counts/line_counts.txt` has the number of lines in each fastq file. I made it with a for-loop in the terminal, and then saved the same commands in the script `scripts/count_lines.sh`. The script writes `results/counts/line_counts_bash.txt`, so I could compare the two files.

```bash
# Make a folder for scripts, and write the script with nano
mkdir -p scripts
nano scripts/count_lines.sh

# Run the script: it counts the lines in each fastq file
# and writes them to results/counts/line_counts_bash.txt
bash scripts/count_lines.sh

# Check: we expect 17 lines (1 header line + 2 lines for each of the 8 files)
wc -l results/counts/line_counts_bash.txt
cat results/counts/line_counts_bash.txt
```

I expected 17 lines and got 17. The R1 and R2 file of each sample have the same number of lines. Sample-DUMMY1 has the most (179,384 lines per file), the other samples have between 78,932 and 97,520 lines per file.

## Setting up on Crunchomics

```bash
# On my computer: log in to Crunchomics (on eduroam or with the VPN)
ssh uvanetid@omics-h0.science.uva.nl

# On Crunchomics: set up my account (only needed once)
# Adds the Crunchomics software to my PATH and makes the ~/personal link (500 GB)
#/zfs/omics/software/script/omics_install_script

# On Crunchomics: make the project folder inside my personal folder
cd ~/personal
mkdir data_analysis
```

My project folder on Crunchomics is `~/personal/data_analysis`, with the same name as on my computer.

```bash
# On my computer, inside my local data_analysis folder: copy the data to Crunchomics
scp -r data uvanetid@omics-h0.science.uva.nl:/home/uvanetid/personal/data_analysis

# On Crunchomics, inside data_analysis: check that all 8 fastq.gz files arrived
ls data/seq_project/*/*fastq.gz | wc -l
```

## Read statistics with seqkit

```bash
# On Crunchomics, inside ~/personal/data_analysis
# Make folders for the job scripts, the SLURM log files and the seqkit results
mkdir -p scripts logs results/seqkit

# seqkit v2.7.0 (seqkit version)
# Submit scripts/seqkit.sh: runs seqkit stats on all 8 raw fastq.gz files
# and writes the table to results/seqkit/stats_raw.txt
sbatch scripts/seqkit.sh

# Check: we expect 9 lines (1 header line + 1 line per fastq file)
ls -l logs results/seqkit
wc -l results/seqkit/stats_raw.txt

# Check: the file name and the number of reads (num_seqs) of each file
cut -f1,4 results/seqkit/stats_raw.txt
```

Job ID: 380625 (logs: `logs/seqkit_380625.out` and `logs/seqkit_380625.err`).

The table has 9 lines. `num_seqs` for Sample-DUMMY1_R2 is 44,846, the same as my line count from day 1 (179,384 / 4). R1 and R2 have the same number of reads for every sample.

I first ran the same seqkit command with `srun`. The `sbatch` job wrote to the same file, so the table from the `srun` run was replaced.

## Quality filtering with fastp

I first ran fastp on one sample with `srun`. This showed me that fastp writes its reports to `fastp.html` and `fastp.json` in the current folder, unless I give other names with `-h` and `-j`.

```bash
# On Crunchomics, inside ~/personal/data_analysis
# Make a list of the 4 sample names, from the names of the R1 files
ls data/seq_project/*/*_R1.fastq.gz | cut -f4 -d "/" | cut -f1 -d "_" > samples.txt

# Check: we expect 4 sample names
cat samples.txt
wc -l samples.txt

# Submit scripts/fastp.sh: runs fastp 1.4.0 on each sample in samples.txt
# and writes the trimmed reads and the reports to results/fastp
sbatch scripts/fastp.sh

# Check: we expect 4 samples x 4 files (2 trimmed fastq.gz, 1 html, 1 json) = 16 files
ls -l results/fastp
ls results/fastp | wc -l
cat logs/fastp_*.out

# Check: the reads left in the trimmed R1 file of Sample-DUMMY1
zcat results/fastp/Sample-DUMMY1_R1.trimmed.fastq.gz | wc -l

# Submit scripts/seqkit_trimmed.sh: runs seqkit stats on the 8 trimmed fastq files
# and writes the table to results/seqkit/stats_trimmed.txt
sbatch scripts/seqkit_trimmed.sh

# Check: we expect 9 lines (1 header line + 1 line per trimmed file)
wc -l results/seqkit/stats_trimmed.txt
grep "Sample-DUMMY1_R1" results/seqkit/stats_trimmed.txt

# On my computer, inside my local data_analysis folder: copy the 4 html reports
mkdir -p results/fastp
scp 'uvanetid@omics-h0.science.uva.nl:/home/uvanetid/personal/data_analysis/results/fastp/*html' results/fastp/
ls -l results/fastp
```

Job IDs: 380626 (fastp), 380627 (seqkit_trimmed).

I expected 16 files in `results/fastp` and got 16, none of them empty. All 4 sample names are in the `.out` log. `stats_trimmed.txt` has 9 lines, as expected.

The trimmed R1 file of Sample-DUMMY1 has 177,400 lines, so 44,350 reads (before: 44,846). fastp removed 496 read pairs. seqkit reports the same 44,350 reads in `stats_trimmed.txt`.

From the fastp report of Sample-DUMMY1 (copied as shown there, K = thousand): 89.692000 K reads before filtering, 88.700000 K reads after filtering. That is 89,692 and 88,700 reads. The report counts R1 and R2 together: 89,692 = 2 × 44,846 and 88,700 = 2 × 44,350, so it matches my counts above.

## Copying the job scripts to my computer

```bash
# On my computer, inside my local data_analysis folder
scp 'uvanetid@omics-h0.science.uva.nl:/home/uvanetid/personal/data_analysis/scripts/*.sh' scripts/

# Check: count_lines.sh from day 1, plus seqkit.sh, fastp.sh and seqkit_trimmed.sh from day 2
ls -l scripts
```

## What is in my project folders

On my computer (`~/data_analysis`):

- `notes.md`: this notebook
- `data/seq_project/`: the raw data, 4 folders with 2 fastq.gz files each
- `fastq_paths.txt` and `fastq_files.txt`: lists of the 8 fastq files, with and without their folders
- `results/counts/line_counts.txt`: lines per fastq file, made with the for-loop on day 1
- `results/counts/line_counts_bash.txt`: the same counts, made with `scripts/count_lines.sh`
- `results/combined/`: practice files from the `cat` section, not needed
- `results/fastp/`: the 4 html reports from fastp, copied from Crunchomics
- `scripts/`: `count_lines.sh` from day 1, and copies of the 3 job scripts from Crunchomics

On Crunchomics (`~/personal/data_analysis`):

- `data/seq_project/`: the raw data, copied from my computer with `scp`
- `samples.txt`: the 4 sample names, used by `scripts/fastp.sh`
- `scripts/`: the job scripts `seqkit.sh`, `fastp.sh` and `seqkit_trimmed.sh`
- `results/seqkit/stats_raw.txt` and `stats_trimmed.txt`: read statistics before and after fastp
- `results/fastp/`: 8 trimmed fastq.gz files, 4 html reports and 4 json reports
- `logs/`: 2 log files per job, with the job name and the job ID in the file name: `seqkit_380625`, `fastp_380626`, `seqkit_trimmed_380627`

## Questions for day 2

- How do I get my data from my computer onto the HPC?
  - Answer (day 2): with `scp`, run on my own computer. See "Setting up on Crunchomics".
- Can I run `count_lines.sh` on the HPC too?
  - Answer (day 2): yes, the commands are the same. For a bigger dataset, I would add `#SBATCH` lines at the top and submit it with `sbatch`, like `seqkit.sh`.
