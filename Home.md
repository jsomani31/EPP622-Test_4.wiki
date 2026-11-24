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

### Raw Sequencing Quality Assessment: Results and Interpretation

The FastQC results from all 12 raw paired-end sequencing files were summarized using MultiQC.

**Key observations:**

- All 12 sequencing files passed the basic statistics, per-base sequence quality, and per-sequence quality score assessments.
- GC content and per-base N content assessments passed across all sequencing files.
- Per-base sequence content showed deviations from the expected nucleotide distribution.
- Sequence length distribution showed warnings across the sequencing files.
- Sequence duplication levels showed non-passing quality-control results.
- Adapter content assessments passed across all 12 sequencing files.

**Interpretation:**

Overall, the raw sequencing data exhibited favorable base-quality profiles, suggesting that the reads are suitable for downstream processing.

The deviations observed in sequence composition, duplication levels, and sequence length distribution may reflect technical characteristics of RNA-Seq library preparation and biological variation in transcript abundance.

Importantly, sequence duplication in RNA-Seq datasets does not necessarily indicate poor sequencing quality, as highly expressed transcripts can contribute to elevated duplication levels.

Although adapter content passed the FastQC assessment, read trimming will be performed as part of the standardized analysis workflow to remove low-quality bases and potential adapter sequences.

Following trimming, FastQC and MultiQC will be repeated to assess changes in sequencing quality.


## Read Trimming and Filtering

### Objective

To preprocess the raw paired-end RNA-Seq reads before reference genome alignment by removing adapter sequences and filtering low-quality bases.

### Working Directory

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/03_trimming
```

### Input Data

Raw paired-end FASTQ files from six Arabidopsis thaliana samples.

Input directory:

`/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/`

The trimming procedure will preserve the pairing of forward and reverse reads.



## Read Trimming and Filtering Using fastp

### Objective
To remove sequencing adapters and low-quality bases from the raw paired-end RNA-Seq reads before alignment.

### Software
fastp (Bioconda)

### Installation
```bash
conda activate rnaseq
conda install -c conda-forge -c bioconda fastp -y
```

### Input
Six paired-end Arabidopsis thaliana RNA-Seq samples (12 FASTQ files).

### Output Directory
`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/03_trimming/`

Following trimming, FastQC and MultiQC will be repeated to assess the quality of the processed reads.

### Trimming Paired-End RNA-Seq Reads

Raw sequencing reads were processed using fastp v1.4.0.

The trimming parameters included:

- Automatic paired-end adapter detection (`--detect_adapter_for_pe`)
- Phred quality threshold of 20 (`--qualified_quality_phred 20`)
- Minimum retained read length of 30 bp (`--length_required 30`)
- Four processing threads (`--thread 4`)

Each of the six samples was processed separately, preserving paired-end read relationships.

The analysis was configured to produce trimmed FASTQ files and individual HTML and JSON quality-control reports.

### SLURM Script

```bash id="t7p1am"
#!/bin/bash
#SBATCH --job-name=rnaseq_fastp
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=fastp_%j.out
#SBATCH --error=fastp_%j.err

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate rnaseq

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

RAW=/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw
OUT=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/03_trimming

mkdir -p "$OUT/trimmed_reads" "$OUT/fastp_reports"
cd "$OUT"

for SAMPLE in Col_0h_rep1 Col_0h_rep2 Col_0h_rep3 Col_3h_rep1 Col_3h_rep2 Col_3h_rep3
do
    fastp \
        -i "$RAW/${SAMPLE}_1.fastq.gz" \
        -I "$RAW/${SAMPLE}_2.fastq.gz" \
        -o "$OUT/trimmed_reads/${SAMPLE}_1.trimmed.fastq.gz" \
        -O "$OUT/trimmed_reads/${SAMPLE}_2.trimmed.fastq.gz" \
        --detect_adapter_for_pe \
        --qualified_quality_phred 20 \
        --length_required 30 \
        --thread 4 \
        --html "$OUT/fastp_reports/${SAMPLE}_fastp.html" \
        --json "$OUT/fastp_reports/${SAMPLE}_fastp.json"
done
```
### Submit the job 
```
sbatch ../03_trimming/run_fastp.slurm
```

## Post-Trimming Quality Assessment

### Objective

To reassess the sequencing quality of the trimmed paired-end RNA-Seq reads using FastQC and MultiQC.

### Input Data

Twelve trimmed FASTQ files representing six Arabidopsis thaliana samples.

**Input directory:**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/03_trimming/trimmed_reads/`

### Output Directory

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/fastqc_results
```

### Analysis Plan

FastQC will be performed on all 12 trimmed FASTQ files. The individual reports will subsequently be combined using MultiQC.

The post-trimming results will be compared with the raw-read quality assessment to evaluate the effects of adapter removal and quality filtering.


### FastQC Analysis of Trimmed Reads

Following preprocessing with fastp v1.4.0, all 12 trimmed paired-end FASTQ files were selected for a second quality-control assessment using FastQC v0.11.9.

The analysis was configured to run on the ISAAC computing cluster using four CPU threads.

**SLURM script:**

```bash
#!/bin/bash
#SBATCH --job-name=trimmed_fastqc
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=trimmed_fastqc_%j.out
#SBATCH --error=trimmed_fastqc_%j.err

set -euo pipefail

module load fastqc/0.11.9

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

BASE=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
INPUT="$BASE/03_trimming/trimmed_reads"
OUTPUT="$BASE/04_trimmed_fastqc/fastqc_results"

mkdir -p "$OUTPUT"

fastqc \
    --threads 4 \
    --outdir "$OUTPUT" \
    "$INPUT"/*.fastq.gz
```

**Expected output:** Twelve FastQC HTML reports and twelve ZIP archives, one pair for each trimmed FASTQ file.

These reports will subsequently be summarized using MultiQC to assess the effects of read trimming.

### Submit the job 
```
sbatch /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/run_trimmed_fastqc.slurm
```


### MultiQC Analysis of Trimmed Reads

Following quality filtering and adapter trimming using fastp v1.4.0, FastQC v0.11.9 was performed on all 12 trimmed paired-end FASTQ files.

The FastQC analysis completed successfully, generating 12 HTML reports and 12 ZIP archives.

#### Objective

To aggregate the FastQC results from the trimmed reads and evaluate sequencing quality after preprocessing.

#### Command

```bash
multiqc /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/fastqc_results/ \
    -o /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/ \
    -n trimmed_multiqc_report.html
```

#### Output

The MultiQC report will be saved as:

`04_trimmed_fastqc/trimmed_multiqc_report.html`


#### Results

MultiQC v1.35 successfully processed all 12 FastQC reports generated from the trimmed paired-end RNA-Seq reads.

The following output files were generated:

| Output | Description |
|---|---|
| `04_trimmed_fastqc/trimmed_multiqc_report.html` | Interactive quality-control summary |
| `04_trimmed_fastqc/trimmed_multiqc_report_data/` | Supporting quality-control data |

The report will be examined to compare sequencing-quality metrics before and after fastp trimming.


#### Results and Interpretation

MultiQC v1.35 successfully summarized the FastQC results from all 12 trimmed paired-end RNA-Seq files.

The quality-control status patterns were consistent across the six biological samples and their paired-end reads.

| Quality Metric | Raw Reads | Trimmed Reads |
|---|---|---|
| Basic statistics | Pass | Pass |
| Per-base sequence quality | Pass | Pass |
| Per-sequence quality scores | Pass | Pass |
| Per-base sequence content | Non-passing | Non-passing |
| Per-sequence GC content | Pass | Pass |
| Per-base N content | Pass | Pass |
| Sequence length distribution | Warning | Warning |
| Sequence duplication levels | Non-passing | Non-passing |
| Adapter content | Pass | Pass |

**Interpretation:**

The raw and trimmed datasets exhibited identical overall FastQC status patterns. All sequencing files passed the per-base quality, per-sequence quality, GC content, and adapter content assessments.

Some warnings or failures remained in sequence composition and duplication metrics. These patterns can arise from RNA-Seq library preparation and differences in transcript abundance.

Although the categorical FastQC results remained unchanged, this comparison alone cannot determine whether trimming improved individual quality scores or removed low-quality bases.

Further evaluation of the fastp summary statistics would help quantify the effects of trimming.

Overall, the trimmed reads retained favorable sequencing-quality classifications and were selected for downstream reference genome alignment.



## 5. Reference Genome Preparation and STAR Alignment

### 5.1 Objective

To generate a STAR genome index for the *Arabidopsis thaliana* TAIR10.1 reference genome and subsequently align the paired-end RNA-Seq reads from the 0-hour and 3-hour treatment groups.

### 5.2 Reference Genome and Annotation

The reference genome and annotation files were provided through the EPP622 course dataset.

| File | Description |
|---|---|
| `GCA_000001735.2_TAIR10.1_genomic.fna` | Arabidopsis thaliana TAIR10.1 reference genome |
| `genomic_modified.gff` | Modified genome annotation in GFF format |

According to the reference directory README, the modified GFF file replaces unspecified strand characters (`?`) with (`.`) to ensure compatibility with downstream read-counting software.

### 5.3 STAR Software

STAR version 2.7.6a was available through the ISAAC module system.

```bash
module load star/2.7.6a
```

### 5.4 Create Alignment Directories

The following command was used to create separate directories for the STAR genome index and alignment outputs.

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/{star_index,star_results}
```

### 5.5 STAR Genome Index Generation

A SLURM script named `run_star_index.slurm` was prepared to generate the STAR genome index using the reference genome and modified GFF annotation.

**SLURM script:**

```bash
#!/bin/bash
#SBATCH --job-name=star_index
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH --output=star_index_%j.out
#SBATCH --error=star_index_%j.err

set -euo pipefail

module load star/2.7.6a
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

REF=/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference
OUT=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/star_index

mkdir -p "$OUT"

STAR \
    --runMode genomeGenerate \
    --genomeDir "$OUT" \
    --genomeFastaFiles "$REF/GCA_000001735.2_TAIR10.1_genomic.fna" \
    --runThreadN 8 \
    --genomeSAindexNbases 12 \
    --sjdbGTFfile "$REF/genomic_modified.gff" \
    --sjdbGTFtagExonParentTranscript Parent \
    --sjdbGTFtagExonParentGene gene \
    --sjdbGTFtagExonParentGeneName locus_tag \
    --sjdbOverhang 149
```

### 5.6 Explanation of STAR Parameters

| Parameter | Purpose |
|---|---|
| `--runMode genomeGenerate` | Generates the reference genome index |
| `--genomeDir` | Specifies the index output directory |
| `--genomeFastaFiles` | Specifies the TAIR10.1 reference genome |
| `--runThreadN 8` | Uses eight CPU threads |
| `--genomeSAindexNbases 12` | Configures suffix-array indexing for the reference genome |
| `--sjdbGTFfile` | Provides the modified GFF annotation |
| `--sjdbGTFtagExonParentTranscript Parent` | Identifies parent transcripts for GFF exon features |
| `--sjdbGTFtagExonParentGene gene` | Specifies the gene identifier attribute |
| `--sjdbGTFtagExonParentGeneName locus_tag` | Specifies the gene-name attribute |
| `--sjdbOverhang 149` | Uses the maximum observed read length (150 bp) minus one |

### 5.7 Genome Index Output

The generated STAR index will be stored in:

```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/star_index/
```

The index will subsequently be used for splice-aware alignment of the six paired-end RNA-Seq samples.



### 5.8 STAR Genome Indexing Results

STAR genome indexing was completed successfully using the *Arabidopsis thaliana* TAIR10.1 reference genome and the course-provided `genomic_modified.gff` annotation.

| Parameter | Result |
|---|---|
| STAR version | 2.7.6a |
| SLURM job ID | 6649082 |
| Job status | COMPLETED |
| Exit code | 0:0 |
| Runtime | 00:05:17 |

The generated genome index will be used for splice-aware alignment of the six paired-end RNA-Seq samples.


### 5.10 STAR Alignment Results

STAR v2.7.6a was used to align six paired-end RNA-Seq libraries against the *Arabidopsis thaliana* TAIR10.1 reference genome using the previously generated STAR index.

The alignment was performed using the trimmed FASTQ files, with coordinate-sorted BAM output and gene-level quantification enabled.

The SLURM alignment job (6650885) completed successfully with exit code `0:0` and a runtime of 50 minutes and 26 seconds.

#### STAR Alignment Statistics

| Sample | Input Reads | Uniquely Mapped (%) | Multiple Loci (%) | Unmapped: Too Short (%) |
|---|---:|---:|---:|---:|
| Col_0h_rep1 | 25,959,929 | 98.45 | 1.10 | 0.45 |
| Col_0h_rep2 | 26,382,890 | 98.44 | 1.08 | 0.48 |
| Col_0h_rep3 | 24,856,848 | 98.42 | 1.10 | 0.47 |
| Col_3h_rep1 | 26,884,986 | 98.48 | 1.08 | 0.44 |
| Col_3h_rep2 | 28,467,290 | 98.55 | 1.01 | 0.43 |
| Col_3h_rep3 | 25,050,041 | 98.36 | 1.16 | 0.48 |

#### Interpretation

All six RNA-Seq libraries demonstrated high alignment efficiency, with uniquely mapped reads ranging from 98.36% to 98.55%. Reads mapping to multiple genomic loci represented approximately 1.01–1.16% of the input, while only 0.43–0.48% were reported as unmapped due to insufficient length.

The consistently high uniquely mapped percentages across the 0-hour and 3-hour groups suggest good overall alignment quality and no obvious sample-specific mapping issues. These results support proceeding to read-count quantification and differential gene expression analysis.


## 6. Mapping Quality Assessment Using samtools and MultiQC

### 6.1 Objective

To assess the quality of the STAR-generated alignments using `samtools stats` and summarize the alignment statistics across all six RNA-Seq samples using MultiQC.

### 6.2 Generate Mapping Statistics

The six coordinate-sorted BAM files generated by STAR were analyzed using `samtools stats`.

A SLURM script named `run_samtools_stats.slurm` was created to process the samples.

```bash id="9iwh6t"
#!/bin/bash
#SBATCH --job-name=samtools_stats
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=samtools_stats_%j.out
#SBATCH --error=samtools_stats_%j.err

set -euo pipefail

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate rnaseq

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

BASE=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
BAM_DIR="$BASE/05_alignment/star_results"
OUT="$BASE/06_mapping_stats"

mkdir -p "$OUT"

for SAMPLE in Col_0h_rep1 Col_0h_rep2 Col_0h_rep3 Col_3h_rep1 Col_3h_rep2 Col_3h_rep3
do
    samtools stats \
        -@ 4 \
        "$BAM_DIR/$SAMPLE/${SAMPLE}_Aligned.sortedByCoord.out.bam" \
        > "$OUT/${SAMPLE}.stats"
done
```

The SLURM job (6652542) completed successfully with exit code `0:0` and a runtime of 6 minutes and 16 seconds.

### 6.3 Generate MultiQC Report

MultiQC v1.35 was used to summarize the six samtools statistics reports.

```bash id="5tq9b6"
/lustre/isaac24/scratch/jsomani/miniconda3/envs/rnaseq/bin/multiqc \
    /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/06_mapping_stats \
    -o /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/06_mapping_stats \
    -n mapping_multiqc_report.html \
    --force
```

MultiQC successfully identified all six samtools statistics reports.

**Output files:**
- `mapping_multiqc_report.html`
- `mapping_multiqc_report_data/`

### 6.4 Mapping Statistics Results

| Sample | Properly Paired (%) | MAPQ 0 (%) | Mean Insert Size (bp) |
|---|---:|---:|---:|
| Col_0h_rep1 | 99.992 | 0.0413 | 298.4 |
| Col_0h_rep2 | 99.989 | 0.0409 | 295.9 |
| Col_0h_rep3 | 99.990 | 0.0389 | 295.6 |
| Col_3h_rep1 | 99.992 | 0.0376 | 291.6 |
| Col_3h_rep2 | 99.990 | 0.0372 | 297.5 |
| Col_3h_rep3 | 99.989 | 0.0397 | 293.3 |

### 6.5 Interpretation

The samtools and MultiQC analyses indicated consistent alignment characteristics across all six RNA-Seq samples.

The proportion of properly paired reads was approximately 99.99% for every sample, suggesting that nearly all alignments represented in the BAM files retained the expected paired-end configuration.

The percentage of alignments with mapping quality zero was low (approximately 0.037–0.041%), indicating that very few alignments had zero mapping quality.

Mean insert sizes ranged from 291.6 to 298.4 bp, with no substantial differences between the 0-hour and 3-hour experimental groups.

Although the samtools report displayed 100% mapped reads, this reflects the mapped alignments retained in the STAR-generated BAM files rather than the complete original sequencing input. STAR alignment logs provided the overall uniquely mapped percentages of 98.36–98.55%.

Together, these results indicate high-quality and consistent alignments suitable for downstream gene-level read counting and differential expression analysis.

## 7. Gene Quantification Using featureCounts

### 7.1 Objective

Following STAR alignment and mapping quality assessment, featureCounts was used to quantify the number of paired-end sequencing fragments assigned to annotated genes in the Arabidopsis thaliana reference genome. The resulting raw gene count matrix was generated for downstream differential expression analysis using DESeq2.

### 7.2 Software and input files

- Software: featureCounts v2.1.1 (Subread package)
- Input: Coordinate-sorted BAM files generated by STAR
- Annotation: genomic_modified.gff
- Library orientation: Reverse-stranded
- Experimental groups: Col_0h and Col_3h
- Biological replicates: Three per experimental group

### 7.3 Create the SLURM script

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts

nano /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/run_featurecounts.slurm
```

The following SLURM script was used to quantify gene-level expression across all six samples.

```bash
#!/bin/bash
#SBATCH --job-name=featurecounts
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=featurecounts_%j.out
#SBATCH --error=featurecounts_%j.err

set -euo pipefail

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate rnaseq

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

BASE=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
REF=/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff
BAM_DIR="$BASE/05_alignment/star_results"
OUT="$BASE/07_gene_counts"

mkdir -p "$OUT"

featureCounts \
    -T 8 \
    -p \
    --countReadPairs \
    -s 2 \
    -a "$REF" \
    -F GTF \
    -t gene \
    -g ID \
    -o "$OUT/featurecounts_gene_counts.txt" \
    "$BAM_DIR/Col_0h_rep1/Col_0h_rep1_Aligned.sortedByCoord.out.bam" \
    "$BAM_DIR/Col_0h_rep2/Col_0h_rep2_Aligned.sortedByCoord.out.bam" \
    "$BAM_DIR/Col_0h_rep3/Col_0h_rep3_Aligned.sortedByCoord.out.bam" \
    "$BAM_DIR/Col_3h_rep1/Col_3h_rep1_Aligned.sortedByCoord.out.bam" \
    "$BAM_DIR/Col_3h_rep2/Col_3h_rep2_Aligned.sortedByCoord.out.bam" \
    "$BAM_DIR/Col_3h_rep3/Col_3h_rep3_Aligned.sortedByCoord.out.bam"

echo "featureCounts completed successfully."
```

### 7.4 Explanation of parameters

| Parameter | Description |
|---|---|
| `-T 8` | Uses eight computational threads |
| `-p` | Specifies paired-end sequencing data |
| `--countReadPairs` | Counts paired-end fragments rather than individual reads |
| `-s 2` | Specifies reverse-stranded counting |
| `-a` | Specifies the reference annotation file |
| `-F GTF` | Uses the annotation parsing setting specified in the course workflow |
| `-t gene` | Selects annotated gene features for counting |
| `-g ID` | Uses the ID attribute as the gene identifier |
| `-o` | Specifies the output count matrix |

The gene feature and ID attribute were selected following the course workflow. The additional `--countReadPairs` parameter was included to explicitly count paired-end fragments in featureCounts v2.1.1. All six BAM files were processed together to generate a combined gene count matrix.

### 7.5 Submit the job

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/run_featurecounts.slurm
```

The featureCounts job completed successfully.

- Job ID: 6652802
- Runtime: 1 minute 22 seconds
- Exit code: 0:0

### 7.6 Output files

The following files were generated:

- `featurecounts_gene_counts.txt`: Combined raw gene count matrix.
- `featurecounts_gene_counts.txt.summary`: Summary of assigned and unassigned counts for each sample.

### 7.7 Gene assignment results

| Sample | Assigned | Multimapping | No features | Ambiguity | Assignment (%) |
|---|---:|---:|---:|---:|---:|
| Col_0h_rep1 | 25,341,469 | 715,927 | 146,874 | 68,203 | 96.46 |
| Col_0h_rep2 | 25,754,387 | 718,868 | 145,548 | 70,839 | 96.50 |
| Col_0h_rep3 | 24,268,564 | 690,441 | 130,959 | 64,185 | 96.48 |
| Col_3h_rep1 | 26,216,622 | 720,247 | 190,171 | 68,642 | 96.40 |
| Col_3h_rep2 | 27,782,336 | 720,498 | 202,068 | 71,154 | 96.55 |
| Col_3h_rep3 | 24,395,917 | 713,934 | 179,513 | 62,964 | 96.23 |

Assignment percentages were calculated by dividing assigned counts by the sum of all assignment categories reported by featureCounts and multiplying by 100.

### 7.8 Gene count matrix summary

| Metric | Result |
|---|---:|
| Total annotated gene features | 33,245 |
| Number of samples | 6 |
| Experimental groups | 2 |
| Biological replicates per group | 3 |
| Annotation columns | 6 |
| Sample count columns | 6 |
| Total columns | 12 |
| Incorrectly formatted gene records | 0 |

### 7.9 Interpretation

Gene quantification using featureCounts resulted in consistently high assignment rates across all six biological samples, ranging from approximately 96.23% to 96.55% of the counts represented in the featureCounts summary. Multimapping was the primary reason for unsuccessful assignment, followed by the absence of overlapping annotated features and ambiguous assignment to multiple genes.

The comparable assignment rates across the 0h and 3h experimental groups indicate consistent counting performance. The final count matrix contained 33,245 annotated gene features and six sample-specific count columns, with no incorrectly formatted gene records.

These results support proceeding with downstream differential gene expression analysis using DESeq2. Further sample-level quality assessment, normalization, and filtering will be performed during differential expression analysis.

## 8. Differential Gene Expression Analysis Using DESeq2

### 8.1 Objective

Differential gene expression analysis was performed using DESeq2 to identify transcriptional changes in Arabidopsis thaliana between the 0h and 3h experimental conditions. The analysis was conducted using the raw gene count matrix generated by featureCounts, with three biological replicates per experimental condition.

The analysis followed the [EPP622 DESeq2 Lab workflow](https://github.com/mestato/EPP622_2026/wiki/DESeq2-Lab), with minor modifications to accommodate the combined featureCounts count matrix.

### 8.2 Create the working directory

A separate directory was created on ISAAC to store the differential expression analysis results, scripts, and visualization outputs.

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2
```

### 8.3 Launch RStudio Server on ISAAC

Differential expression analysis was performed using RStudio Server 2026 through the ISAAC Open OnDemand interface.

The following computational resources were requested:

| Parameter | Configuration |
|---|---|
| Application | RStudio Server 2026 |
| Account | isaac-utk0505 |
| Partition | short |
| QoS | short |
| Number of cores | 4 |
| Requested duration | 3 hours |
| R version | 4.6.0 |
| Session job ID | 6657157 |

### 8.4 Set the working directory and load DESeq2

The working directory was established in the RStudio Console.

```r
setwd("/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2")
```

The shared R package library provided in the course workflow was added to the R library paths.

```r
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))
```

The DESeq2 package was loaded.

```r
library(DESeq2)
```

DESeq2 was used for normalization, dispersion estimation, statistical modeling, and identification of differentially expressed genes.

### 8.5 Import the featureCounts gene count matrix

The combined gene count matrix generated by featureCounts was imported into R.

```r
counts <- read.table(
  "../07_gene_counts/featurecounts_gene_counts.txt",
  header = TRUE,
  sep = "\t",
  row.names = 1,
  comment.char = "#",
  check.names = FALSE
)
```

The import command was adapted from the course workflow because all six samples were quantified together using featureCounts rather than generating individual count files.

| Parameter | Description |
|---|---|
| `header = TRUE` | Uses the first non-comment line as column names |
| `sep = "\t"` | Specifies tab-separated input |
| `row.names = 1` | Uses gene identifiers as row names |
| `comment.char = "#"` | Excludes the featureCounts command information |
| `check.names = FALSE` | Preserves the original column names |

### 8.6 Extract raw gene counts

The annotation columns were excluded, retaining only the six sample-specific raw count columns.

```r
count_matrix <- counts[, 6:11]
```

Because gene identifiers were already assigned as row names during import, columns 6–11 corresponded to the six biological samples.

The sample columns were renamed according to the order of the BAM files supplied to featureCounts.

```r
colnames(count_matrix) <- c(
  "Col_0h_rep1",
  "Col_0h_rep2",
  "Col_0h_rep3",
  "Col_3h_rep1",
  "Col_3h_rep2",
  "Col_3h_rep3"
)
```

### 8.7 Gene count matrix summary

The dimensions of the extracted count matrix were examined.

```r
dim(count_matrix)
```

Output:

```text
[1] 33245     6
```

| Metric | Result |
|---|---:|
| Total gene features | 33,245 |
| Total biological samples | 6 |
| Experimental conditions | 2 |
| Biological replicates per condition | 3 |

The resulting matrix contained raw gene counts for 33,245 annotated gene features across six biological samples.

### 8.8 Construct sample metadata

Sample metadata was generated to describe the experimental conditions and biological replicates associated with each count matrix column.

```r
sample_names <- colnames(count_matrix)

samples <- data.frame(
  sample_id = sample_names,
  time = sub("^Col_(0h|3h)_rep[0-9]+$", "\\1", sample_names),
  replicate = sub("^Col_(0h|3h)_rep([0-9]+)$", "\\2", sample_names)
)

samples
```

The resulting sample metadata was:

| Sample ID | Time | Biological replicate |
|---|---|---:|
| Col_0h_rep1 | 0h | 1 |
| Col_0h_rep2 | 0h | 2 |
| Col_0h_rep3 | 0h | 3 |
| Col_3h_rep1 | 3h | 1 |
| Col_3h_rep2 | 3h | 2 |
| Col_3h_rep3 | 3h | 3 |

The experimental design consisted of two time points, each represented by three biological replicates.

### 8.9 Define experimental factors

The time and replicate variables were converted into categorical factors.

```r
samples$time <- factor(samples$time, levels = c("0h", "3h"))
samples$replicate <- factor(samples$replicate)
```

The 0h condition was established as the reference level for differential expression analysis.

Consequently, positive log2 fold-change values represent increased gene expression at 3h relative to 0h, whereas negative values represent decreased expression.

The sample identifiers were assigned as row names in the metadata table.

```r
rownames(samples) <- samples$sample_id
```

Correspondence between the count matrix and sample metadata was verified.

```r
identical(colnames(count_matrix), rownames(samples))
```

Output:

```text
[1] TRUE
```

This confirmed that the count matrix columns and metadata rows contained matching sample identifiers in the same order.

### 8.10 Construct the DESeq2 dataset

A DESeqDataSet object was constructed using the raw gene count matrix and sample metadata.

```r
dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData   = samples,
  design    = ~ time
)
```

| Argument | Description |
|---|---|
| `countData` | Raw gene count matrix |
| `colData` | Sample metadata containing experimental information |
| `design = ~ time` | Statistical model evaluating the effect of time on gene expression |

The experimental design included time as the explanatory variable, allowing differential gene expression to be evaluated between the 0h and 3h conditions.

### 8.11 Perform differential expression analysis

Differential expression analysis was performed using the DESeq function.

```r
dds <- DESeq(dds)
```

The DESeq2 workflow included the following statistical procedures:

- Estimation of size factors to account for differences in sequencing depth and library composition.
- Estimation of gene-specific dispersion to characterize biological variability.
- Fitting of the mean–dispersion relationship.
- Estimation of final dispersions.
- Fitting of negative binomial generalized linear models.
- Wald statistical testing to identify differences in gene expression between experimental conditions.

### 8.12 Dispersion estimation and visualization

The relationship between mean normalized gene counts and dispersion was visualized using the following command.

```r
plotDispEsts(dds)
```

The dispersion plot was saved as a high-resolution PNG file.

```r
png("dispersion_plot.png", width = 2400, height = 1800, res = 300)
plotDispEsts(dds)
dev.off()
```

Output file:

- `dispersion_plot.png`

#### Figure 1. DESeq2 dispersion estimation plot

<!-- Upload the dispersion_plot.png image here -->

Relationship between mean normalized gene counts and dispersion estimates across the Arabidopsis thaliana dataset. Black points represent gene-wise dispersion estimates, the red curve represents the fitted mean–dispersion relationship, and blue points represent final dispersion estimates used for differential expression testing.

#### Interpretation

The dispersion plot showed an expected inverse relationship between mean normalized gene counts and dispersion. Genes with lower expression generally exhibited higher dispersion, whereas highly expressed genes showed lower dispersion.

The fitted dispersion curve decreased with increasing mean normalized counts and approached a relatively stable level among highly expressed genes. The final dispersion estimates were generally moderated toward the fitted mean–dispersion trend, while genes with unusually high dispersion retained higher estimates.

The observed dispersion pattern was consistent with the expected behavior of the DESeq2 statistical model. No obvious abnormality was observed in the fitted dispersion trend. However, additional sample-level quality assessment using principal component analysis is required to evaluate biological replicate consistency and potential outliers.

### 8.13 Extract differential expression results

Differential expression results were extracted from the fitted DESeq2 object.

```r
res <- results(dds)
```

With 0h established as the reference condition, the resulting comparison represents gene expression at 3h relative to 0h.

The DESeq2 results object contains the following statistical measurements:

| Parameter | Description |
|---|---|
| `baseMean` | Mean normalized gene counts across all samples |
| `log2FoldChange` | Log2-transformed expression change between 3h and 0h |
| `lfcSE` | Standard error of the log2 fold-change estimate |
| `stat` | Wald test statistic |
| `pvalue` | Unadjusted statistical significance |
| `padj` | P-value adjusted for multiple testing |

Positive log2 fold-change values indicate increased expression at 3h, whereas negative values indicate decreased expression relative to 0h.

The extracted results will subsequently be examined to identify statistically significant differentially expressed genes and characterize transcriptional changes between the two experimental conditions.
