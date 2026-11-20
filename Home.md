Welcome to the EPP622-Test_4 wiki!


## Step 1: Creating the RNA-Seq Working Directory

### Objective
To create a dedicated working directory for RNA-Seq differential expression analysis on the ISAAC computing cluster.

### Command
```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```

## Step 2: Navigating to the Working Directory

### Command
```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```

All subsequent analysis steps will be organized within this project directory.

### Working Directory
```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```

## Step 3: Inspecting the Raw RNA-Seq Data

### Objective
To identify and verify the raw RNA-Seq FASTQ files provided in the EPP 575 course dataset before beginning quality assessment.

### Command
```bash
ls -lh /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/
```

### Explanation
- `ls` lists the files in the specified directory.
- `-l` displays detailed file information, including file permissions, sizes, and modification dates.
- `-h` displays file sizes in a human-readable format.

### Expected Result
The command should display the available raw sequencing files, typically in compressed FASTQ (`.fastq.gz`) format.

These files will serve as the input for the initial FastQC quality assessment.


## Step 4: Inspecting the Sample Metadata


### Command
```bash
cat /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt
```

### Explanation
The `cat` command displays the contents of the metadata file directly in the terminal.

The raw RNA-Seq dataset contains six biological samples, each represented by two paired-end FASTQ files.

### Raw Data Summary

| Condition | Biological Replicates | FASTQ Files |
|---|---|---|
| Col_0h | 3 | 6 |
| Col_3h | 3 | 6 |
| **Total** | **6** | **12** |

The raw sequencing files occupy approximately 23 GB.

### Input Metadata File
`/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt`

### Results
All 12 paired-end FASTQ files were present in the raw data directory. The dataset includes three biological replicates for each of the two experimental conditions.

The metadata will be examined to verify the sample identities, treatment descriptions, and SRA accessions before proceeding with quality control.

## Step 5: Creating the FastQC Directory

To create a dedicated directory for storing the initial quality-control analysis of the raw RNA-Seq reads.

### Command
```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc
```

## Step 6: Linking Raw RNA-Seq Files for Quality Assessment

To make the raw paired-end FASTQ files accessible within the FastQC working directory without duplicating the original sequencing data.

### Command
```bash
ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*.fastq.gz /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/
```

Symbolic linking avoids unnecessary duplication of approximately 23 GB of sequencing data and preserves the original files.

### Input Directory
```text
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/
```

### Output Directory
```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/
```

###

The linked files will be used as inputs for FastQC quality assessment.


## Step 7: Verifying the Raw FASTQ Symbolic Links

### 
To verify that all raw RNA-Seq FASTQ files are accessible through the symbolic links created in the FastQC working directory.

### Command
```bash
ls -lh /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/
```

Symbolic links are indicated by `->`, followed by the path to the original FASTQ file.

### 
The directory should contain 12 symbolic links representing six paired-end RNA-Seq samples.

Each link should point to its corresponding FASTQ file in the original course data directory.

### Output Directory
```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/
```

## Step 8: Loading FastQC

### Objective
To load FastQC for evaluating the quality of raw RNA-Seq sequencing reads.

### Command
```bash
module load fastqc/0.11.9
```

### Explanation
The `module load` command makes the specified software available in the current ISAAC terminal session.

FastQC evaluates sequencing quality metrics, including:

- Per-base sequence quality
- Per-sequence quality scores
- GC content distribution
- Sequence duplication levels
- Adapter content
- Overrepresented sequences

### Software
- **Tool:** FastQC
- **Version requested:** 0.11.9


The software will subsequently be used to assess all 12 raw paired-end FASTQ files.


## Step 9: Navigating to the FastQC Working Directory

To navigate to the directory containing the symbolic links to the 12 raw RNA-Seq FASTQ files before performing quality assessment.

### Command
```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc
```

## Step 10: Creating the Raw FastQC Results Directory

To create a dedicated output directory for storing FastQC quality assessment reports generated from the raw RNA-Seq sequencing files.

### Command
```bash
mkdir -p raw_fastqc_results
```

FastQC generates two output files for each input FASTQ file:

- An HTML report containing graphical summaries of sequencing quality.
- A ZIP archive containing detailed quality-control statistics.

Separating these outputs from the raw FASTQ symbolic links helps maintain an organized and reproducible analysis workflow.

### Output Directory
```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/raw_fastqc_results/
```

## Step 11: Creating a SLURM Script for FastQC Quality Assessment of Raw RNA-Seq Reads

To prepare a SLURM batch script for running FastQC on all 12 raw RNA-Seq FASTQ files using the ISAAC computing cluster.

### Command
```bash
nano run_fastqc.slurm
```

### Script content:
```
#!/bin/bash
#SBATCH --job-name=raw_fastqc
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=fastqc_%j.out
#SBATCH --error=fastqc_%j.err

module load fastqc/0.11.9

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc

mkdir -p raw_fastqc_results

fastqc -t 4 -o raw_fastqc_results *.fastq.gz
```
### Run the script
```
sbatch run_fastqc.slurm
```

## Step 21: Verifying Raw FastQC Output Files


### Command
```bash
ls -lh /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/raw_fastqc_results/
```

### Explanation
FastQC generates two output files for each FASTQ input:

- An HTML report containing graphical quality-control summaries.
- A ZIP archive containing detailed quality metrics.


### Creating a Conda Environment

A dedicated Conda environment named `rnaseq` was created.

```bash
conda create -n rnaseq -c conda-forge -c bioconda multiqc fastqc samtools subread -y
```

### Activating the Environment

```bash
conda activate rnaseq
```

### Software Installed

| Software | Purpose |
|---|---|
| FastQC | Assess raw and trimmed sequencing read quality |
| MultiQC | Aggregate quality-control reports across samples |
| Samtools | Evaluate read alignment statistics |
| Subread (featureCounts) | Quantify reads assigned to annotated genes |


### Step 3: Generate the MultiQC Report

```bash
multiqc raw_fastqc_results/ -o raw_fastqc_results/ -n raw_multiqc_report.html
```

MultiQC aggregates the quality-control results generated by FastQC into a single interactive report, allowing comparisons across all sequencing files.

The following quality metrics will be examined:

- **Per-base sequence quality:** Identifies changes in sequencing quality across read positions.
- **Per-sequence quality scores:** Evaluates overall read quality distributions.
- **GC content:** Assesses nucleotide composition and potential deviations from expected distributions.
- **Adapter content:** Identifies potential adapter contamination.
- **Sequence duplication:** Evaluates the proportion of duplicated sequences.
- **Overrepresented sequences:** Identifies highly abundant sequences that may require further investigation.
- **Sequence length distribution:** Evaluates consistency of sequencing read lengths.

### Output

The combined MultiQC HTML report:

```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/raw_fastqc_results/raw_multiqc_report.html
```


