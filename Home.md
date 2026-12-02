Welcome to the EPP622-Test_4 wiki!

## Sample Metadata and Experimental Design

The RNA-Seq dataset was obtained from the publicly available NCBI BioProject PRJNA815365, which investigates transcriptional regulation in *Arabidopsis thaliana*.

- **Organism:** Arabidopsis thaliana
- **Ecotype:** Columbia (Col)
- **BioProject:** PRJNA815365
- **Sequencing strategy:** RNA-Seq
- **Library layout:** Paired-end
- **Experimental conditions:** Normal (0h) and cold stress (3h)
- **Biological replicates:** Three per condition
- **Total samples analyzed:** Six

### Retrieval of Sample Metadata

The sample metadata was retrieved from the course-provided dataset using the following command:

```bash
cat /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt
```

### Sample Metadata Table

| Sample ID | Treatment/Condition | Biological Replicate | SRA Run Accession | Raw Read Count (Metadata) |
| --- | --- | --- | --- | ---: |
| Col_0h_rep1 | Normal (0h) | 1 | SRR18313928 | 25,963,950 |
| Col_0h_rep2 | Normal (0h) | 2 | SRR18313927 | 26,387,873 |
| Col_0h_rep3 | Normal (0h) | 3 | SRR18313918 | 24,861,325 |
| Col_3h_rep1 | Cold stress (3h) | 1 | SRR18313902 | 26,889,089 |
| Col_3h_rep2 | Cold stress (3h) | 2 | SRR18313922 | 28,472,222 |
| Col_3h_rep3 | Cold stress (3h) | 3 | SRR18313921 | 25,054,679 |

### Experimental Design

The experimental design consisted of two conditions, with three biological replicates per condition. The 0h samples served as the baseline control, while the 3h samples represented plants exposed to cold stress for three hours.

Differential expression analysis was performed using the DESeq2 design formula `~ time`, with 0h as the reference condition. Positive log2 fold changes indicate upregulation following cold exposure, whereas negative log2 fold changes indicate downregulation.

### Data Availability

- [NCBI BioProject PRJNA815365](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA815365)

## Creating the RNA-Seq Working Directory

### Command
```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```

## Navigating to the Working Directory

### Command
```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```
All subsequent analysis steps will be organized within this project directory.

### Working Directory
```text
/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
```

## Inspecting the Raw RNA-Seq Data

### Command
```bash
ls -lh /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/
```

### Expected Result
The command should display the available raw sequencing files, typically in compressed FASTQ (`.fastq.gz`) format.

These files will serve as the input for the initial FastQC quality assessment.


## Inspecting the Sample Metadata

### Command
```bash
cat /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt
```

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

All 12 paired-end FASTQ files were present in the raw data directory. The dataset includes three biological replicates for each of the two experimental conditions.

The metadata will be examined to verify the sample identities, treatment descriptions, and SRA accessions before proceeding with quality control.

## Creating the FastQC Directory

To create a dedicated directory for storing the initial quality-control analysis of the raw RNA-Seq reads.

### Command
```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc
```

## Linking Raw RNA-Seq Files for Quality Assessment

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

### The linked files will be used as inputs for FastQC quality assessment.


## Verifying the Raw FASTQ Symbolic Links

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

## To load FastQC for evaluating the quality of raw RNA-Seq sequencing reads.

### Command
```bash
module load fastqc/0.11.9
```

FastQC evaluates sequencing quality metrics, including:

- Per-base sequence quality
- Per-sequence quality scores
- GC content distribution
- Sequence duplication levels
- Adapter content
- Overrepresented sequences

## Navigating to the FastQC Working Directory

### Command
```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc
```

## To create a dedicated output directory for storing FastQC quality assessment reports generated from the raw RNA-Seq sequencing files.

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

## To prepare a SLURM batch script for running FastQC on all 12 raw RNA-Seq FASTQ files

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

## Verifying Raw FastQC Output Files

### Command
```bash
ls -lh /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/02_fastqc/raw_fastqc_results/
```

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


### Generate the MultiQC Report

```bash
multiqc raw_fastqc_results/ -o raw_fastqc_results/ -n raw_multiqc_report.html
```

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

### Input Data

Twelve trimmed FASTQ files representing six Arabidopsis thaliana samples.

**Input directory:**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/03_trimming/trimmed_reads/`

### Output Directory

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/fastqc_results
```

### FastQC Analysis of Trimmed Reads

Following preprocessing with fastp v1.4.0, all 12 trimmed paired-end FASTQ files were selected for a second quality-control assessment using FastQC v0.11.9.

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

#### Command

```bash
multiqc /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/fastqc_results/ \
    -o /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/04_trimmed_fastqc/ \
    -n trimmed_multiqc_report.html
```

#### Output

The MultiQC report will be saved as:

`04_trimmed_fastqc/trimmed_multiqc_report.html`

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

The trimmed reads retained favorable sequencing-quality classifications and were selected for downstream reference genome alignment.


## Reference Genome Preparation and STAR Alignment

### To generate a STAR genome index for the *Arabidopsis thaliana* TAIR10.1 reference genome and subsequently align the paired-end RNA-Seq reads from the 0-hour and 3-hour treatment groups.

### Reference Genome and Annotation

The reference genome and annotation files were provided through the EPP622 course dataset.

| File | Description |
|---|---|
| `GCA_000001735.2_TAIR10.1_genomic.fna` | Arabidopsis thaliana TAIR10.1 reference genome |
| `genomic_modified.gff` | Modified genome annotation in GFF format |

According to the reference directory README, the modified GFF file replaces unspecified strand characters (`?`) with (`.`) to ensure compatibility with downstream read-counting software.

### STAR Software

STAR version 2.7.6a was available through the ISAAC module system.

```bash
module load star/2.7.6a
```

### Create Alignment Directories

The following command was used to create separate directories for the STAR genome index and alignment outputs.

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/{star_index,star_results}
```

### STAR Genome Index Generation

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



### STAR Genome Indexing Results

STAR genome indexing was completed successfully using the *Arabidopsis thaliana* TAIR10.1 reference genome and the course-provided `genomic_modified.gff` annotation.
The generated genome index will be used for splice-aware alignment of the six paired-end RNA-Seq samples.

### STAR Alignment of Paired-End RNA-Seq Reads

Following successful genome indexing, the six trimmed paired-end RNA-Seq samples were aligned against the Arabidopsis thaliana TAIR10.1 reference genome using STAR v2.7.6a.

A SLURM script named `run_star_alignment.slurm` was created to process all six samples.

**SLURM script:**

```bash
#!/bin/bash
#SBATCH --job-name=star_align
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=06:00:00
#SBATCH --output=star_align_%j.out
#SBATCH --error=star_align_%j.err

set -euo pipefail

module load star/2.7.6a
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

BASE=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis
INDEX="$BASE/05_alignment/star_index"
READS="$BASE/03_trimming/trimmed_reads"
OUT="$BASE/05_alignment/star_results"

mkdir -p "$OUT"

for SAMPLE in Col_0h_rep1 Col_0h_rep2 Col_0h_rep3 Col_3h_rep1 Col_3h_rep2 Col_3h_rep3
do
    mkdir -p "$OUT/$SAMPLE"

    STAR \
        --runThreadN 8 \
        --genomeDir "$INDEX" \
        --readFilesIn \
            "$READS/${SAMPLE}_1.trimmed.fastq.gz" \
            "$READS/${SAMPLE}_2.trimmed.fastq.gz" \
        --readFilesCommand zcat \
        --outFileNamePrefix "$OUT/$SAMPLE/${SAMPLE}_" \
        --outSAMtype BAM SortedByCoordinate \
        --quantMode GeneCounts
done
```

#### Explanation of alignment parameters

| Parameter | Description |
|---|---|
| `--runThreadN 8` | Uses eight CPU threads |
| `--genomeDir` | Specifies the previously generated STAR genome index |
| `--readFilesIn` | Specifies the paired-end trimmed FASTQ files |
| `--readFilesCommand zcat` | Reads compressed FASTQ files directly |
| `--outFileNamePrefix` | Assigns sample-specific output names |
| `--outSAMtype BAM SortedByCoordinate` | Generates coordinate-sorted BAM files |
| `--quantMode GeneCounts` | Generates gene-level counts in unstranded and stranded counting modes |

#### Submit the alignment job

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/run_star_alignment.slurm
```

#### Output directory

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/05_alignment/star_results/`

Each sample generated a coordinate-sorted BAM file, alignment statistics, splice-junction information, and gene-level counts.

### STAR Alignment Results

STAR v2.7.6a was used to align six paired-end RNA-Seq libraries against the *Arabidopsis thaliana* TAIR10.1 reference genome using the previously generated STAR index.

The alignment was performed using the trimmed FASTQ files, with coordinate-sorted BAM output and gene-level quantification enabled.

#### STAR Alignment Statistics

| Sample | Input Read Pairs | Uniquely Mapped (%) | Multiple Loci (%) | Unmapped: Too Short (%) |
|---|---:|---:|---:|---:|
| Col_0h_rep1 | 25,959,929 | 98.45 | 1.10 | 0.45 |
| Col_0h_rep2 | 26,382,890 | 98.44 | 1.08 | 0.48 |
| Col_0h_rep3 | 24,856,848 | 98.42 | 1.10 | 0.47 |
| Col_3h_rep1 | 26,884,986 | 98.48 | 1.08 | 0.44 |
| Col_3h_rep2 | 28,467,290 | 98.55 | 1.01 | 0.43 |
| Col_3h_rep3 | 25,050,041 | 98.36 | 1.16 | 0.48 |

#### All six RNA-Seq libraries demonstrated high alignment efficiency, with uniquely mapped reads ranging from 98.36% to 98.55%. Reads mapping to multiple genomic loci represented approximately 1.01–1.16% of the input, while only 0.43–0.48% were reported as unmapped due to insufficient length.

The consistently high uniquely mapped percentages across the 0-hour and 3-hour groups suggest good overall alignment quality and no obvious sample-specific mapping issues. These results support proceeding to read-count quantification and differential gene expression analysis.


## Mapping Quality Assessment Using samtools and MultiQC

### Generate Mapping Statistics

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

### Generate MultiQC Report

MultiQC v1.35 was used to summarize the STAR alignment statistics and samtools statistics across all six RNA-Seq samples.

The combined report was generated to evaluate overall mapping efficiency, uniquely mapped reads, multimapping reads, unmapped reads, paired-end alignment consistency, mapping quality, and insert size distribution.

#### Command

```bash
conda activate rnaseq

BASE=/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis

multiqc \
    "$BASE/05_alignment/star_results" \
    "$BASE/06_mapping_stats" \
    -m star \
    -m samtools \
    -o "$BASE/06_mapping_stats" \
    -n combined_mapping_multiqc_report.html \
    --force
```

#### Input files

- Six STAR `Log.final.out` files.
- Six samtools statistics (`.stats`) files.

#### Output files

- `combined_mapping_multiqc_report.html`
- `combined_mapping_multiqc_report_data/`

#### Full output path

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/06_mapping_stats/combined_mapping_multiqc_report.html`


### Mapping Statistics Results

| Sample | Properly Paired (%) | MAPQ 0 (%) | Mean Insert Size (bp) |
|---|---:|---:|---:|
| Col_0h_rep1 | 99.992 | 0.0413 | 298.4 |
| Col_0h_rep2 | 99.989 | 0.0409 | 295.9 |
| Col_0h_rep3 | 99.990 | 0.0389 | 295.6 |
| Col_3h_rep1 | 99.992 | 0.0376 | 291.6 |
| Col_3h_rep2 | 99.990 | 0.0372 | 297.5 |
| Col_3h_rep3 | 99.989 | 0.0397 | 293.3 |

###The samtools and MultiQC analyses indicated consistent alignment characteristics across all six RNA-Seq samples.

## Gene Quantification Using featureCounts

### Following STAR alignment and mapping quality assessment, featureCounts was used to quantify the number of paired-end sequencing fragments assigned to annotated genes in the *Arabidopsis thaliana* reference genome. The resulting raw gene count matrix was used for downstream differential expression analysis using DESeq2.

### Software and Input Files

- **Software:** featureCounts v2.1.1 (Subread package)
- **Input:** Six coordinate-sorted BAM files generated by STAR
- **Reference genome:** Arabidopsis thaliana TAIR10.1
- **Annotation:** genomic_modified.gff
- **Library orientation:** Reverse-stranded
- **Experimental groups:** Col_0h and Col_3h
- **Biological replicates:** Three per experimental group
- **Counting strategy:** Paired-end fragment counting

### Create the SLURM Script

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts

nano /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/run_featurecounts.slurm
```

The following SLURM script was used to quantify gene-level expression across all six biological samples.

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

All six BAM files were processed together to generate a combined gene count matrix.

### Submit the Job

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/run_featurecounts.slurm
```
### Output Files

**Combined raw gene count matrix:**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/featurecounts_gene_counts.txt`

**Gene assignment summary:**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/featurecounts_gene_counts.txt.summary`

### Gene Assignment Results

The featureCounts summary file was examined to evaluate the number of successfully assigned fragments and the major reasons for unsuccessful assignment.

```bash
cat /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/07_gene_counts/featurecounts_gene_counts.txt.summary
```

#### Absolute Assignment Counts

| Sample | Assigned | Multimapping | NoFeatures | Ambiguity |
|---|---:|---:|---:|---:|
| Col_0h_rep1 | 25,341,469 | 715,927 | 146,874 | 68,203 |
| Col_0h_rep2 | 25,754,387 | 718,868 | 145,548 | 70,839 |
| Col_0h_rep3 | 24,268,564 | 690,441 | 130,959 | 64,185 |
| Col_3h_rep1 | 26,216,622 | 720,247 | 190,171 | 68,642 |
| Col_3h_rep2 | 27,782,336 | 720,498 | 202,068 | 71,154 |
| Col_3h_rep3 | 24,395,917 | 713,934 | 179,513 | 62,964 |

#### Percentage Distribution of Assignment Categories

| Sample | Assigned (%) | Multimapping (%) | NoFeatures (%) | Ambiguity (%) |
|---|---:|---:|---:|---:|
| Col_0h_rep1 | 96.46 | 2.73 | 0.56 | 0.26 |
| Col_0h_rep2 | 96.50 | 2.69 | 0.55 | 0.27 |
| Col_0h_rep3 | 96.48 | 2.74 | 0.52 | 0.26 |
| Col_3h_rep1 | 96.40 | 2.65 | 0.70 | 0.25 |
| Col_3h_rep2 | 96.55 | 2.50 | 0.70 | 0.25 |
| Col_3h_rep3 | 96.23 | 2.82 | 0.71 | 0.25 |

Assignment percentages were calculated by dividing the count in each category by the sum of all assignment categories reported by featureCounts for the corresponding sample and multiplying by 100.

All remaining unassigned categories reported by featureCounts contained zero counts. Minor differences from 100% are due to rounding.

### 7.8 Gene Count Matrix Summary

| Metric | Result |
|---|---:|
| Total annotated gene features | 33,245 |
| Total biological samples | 6 |
| Experimental groups | 2 |
| Biological replicates per group | 3 |
| Annotation columns, including Geneid | 6 |
| Sample count columns | 6 |
| Total columns | 12 |
| Incorrectly formatted gene records | 0 |

The final count matrix contained raw gene-level counts for 33,245 annotated gene features across six biological samples.

### Verification of Library Strandedness

The library strandedness was independently assessed using the `ReadsPerGene.out.tab` files generated during STAR alignment. This analysis was performed to verify whether the reverse-stranded parameter (`-s 2`) selected for featureCounts was appropriate.

#### Command

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis

for f in 05_alignment/star_results/*/*ReadsPerGene.out.tab
do
    echo "===== $(basename "$f") ====="
    awk 'NR>4 {
        a+=$2;
        b+=$3;
        c+=$4
    }
    END {
        print "Unstranded:",a;
        print "Forward stranded:",b;
        print "Reverse stranded:",c
    }' "$f"
done
```

#### Results

| Sample | Unstranded | Forward-stranded | Reverse-stranded |
|---|---:|---:|---:|
| Col_0h_rep1 | 24,615,482 | 1,177,191 | 25,345,888 |
| Col_0h_rep2 | 25,000,489 | 1,204,796 | 25,754,411 |
| Col_0h_rep3 | 23,561,990 | 1,124,568 | 24,270,585 |
| Col_3h_rep1 | 25,455,281 | 1,260,603 | 26,222,324 |
| Col_3h_rep2 | 26,981,721 | 1,324,782 | 27,792,847 |
| Col_3h_rep3 | 23,671,314 | 1,185,945 | 24,398,355 |

#### Interpretation

Reverse-stranded gene counts were approximately 21 times higher than forward-stranded counts across all six biological samples.

Approximately 95.4–95.6% of the combined forward-stranded and reverse-stranded counts corresponded to the reverse-stranded counting mode. This percentage represents a comparison between the two counting modes rather than the percentage of total sequencing reads.

These findings strongly supported the use of the reverse-stranded parameter (`-s 2`) in featureCounts.

The consistent library orientation across all six samples also indicated no obvious sample-specific strandedness inconsistencies.

### Overall, the high gene assignment rates, consistent library strandedness, and successful generation of the combined count matrix supported proceeding with downstream normalization and differential expression analysis using DESeq2.

## Differential Gene Expression Analysis Using DESeq2

### Differential gene expression analysis was performed using DESeq2 to identify transcriptional changes in Arabidopsis thaliana between the 0h and 3h experimental conditions. The analysis was conducted using the raw gene count matrix generated by featureCounts, with three biological replicates per experimental condition.

### Create the working directory
A separate directory was created on ISAAC to store the differential expression analysis results, scripts, and visualization outputs.

```bash
mkdir -p /lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2
```

### Launch RStudio Server on ISAAC

Differential expression analysis was performed using RStudio Server 2026 through the ISAAC Open OnDemand interface.

### Set the working directory and load DESeq2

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

### The combined gene count matrix generated by featureCounts was imported into R.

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


### Extract raw gene counts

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

### Gene count matrix summary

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

### Construct sample metadata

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

### Define experimental factors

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

### Construct the DESeq2 dataset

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

### Perform differential expression analysis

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

### Dispersion estimation and visualization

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

![Dispersion plot](https://github.com/jsomani31/EPP622-Test_4/blob/main/dispersion_plot.png)

Relationship between mean normalized gene counts and dispersion estimates across the Arabidopsis thaliana dataset. Black points represent gene-wise dispersion estimates, the red curve represents the fitted mean–dispersion relationship, and blue points represent final dispersion estimates used for differential expression testing.

#### Interpretation

The dispersion plot showed an expected inverse relationship between mean normalized gene counts and dispersion. Genes with lower expression generally exhibited higher dispersion, whereas highly expressed genes showed lower dispersion.

The fitted dispersion curve decreased with increasing mean normalized counts and approached a relatively stable level among highly expressed genes. The final dispersion estimates were generally moderated toward the fitted mean–dispersion trend, while genes with unusually high dispersion retained higher estimates.

The observed dispersion pattern was consistent with the expected behavior of the DESeq2 statistical model. No obvious abnormality was observed in the fitted dispersion trend. However, additional sample-level quality assessment using principal component analysis is required to evaluate biological replicate consistency and potential outliers.

### Extract differential expression results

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
### Summary of differential expression results

The differential expression results were summarized using the following command:

```r
summary(res)
```

The summary reported differential expression at the default DESeq2 adjusted p-value threshold of 0.1.

| Metric | Number of genes |
|---|---:|
| Total annotated gene features | 33,245 |
| Genes with nonzero counts | 25,741 |
| Genes with zero counts | 7,504 |
| Significantly upregulated genes | 4,344 |
| Significantly downregulated genes | 3,993 |
| Total significantly differentially expressed genes | 8,337 |
| Outliers | 7 |
| Genes excluded by independent filtering | 2,949 |

#### Interpretation

At the default adjusted p-value threshold of 0.1, DESeq2 identified 8,337 differentially expressed genes, including 4,344 upregulated and 3,993 downregulated genes at 3h relative to 0h.

Approximately 32.39% of genes with nonzero counts were significantly differentially expressed, indicating substantial transcriptional changes between the two experimental conditions.

Seven genes were flagged as outliers based on Cook's distance, while 2,949 genes were excluded from adjusted p-value calculation through independent filtering due to low mean normalized counts.

These preliminary results provide an overview of the transcriptional response. A more stringent adjusted p-value threshold of 0.05 will subsequently be applied to identify significant differentially expressed genes.

### Examination of differential expression results

The first six entries of the DESeq2 results object were examined to inspect gene-level expression changes and associated statistical measurements.

```r
head(res)
```

#### Results

| Gene ID | baseMean | log2FoldChange | lfcSE | stat | pvalue | padj |
|---|---:|---:|---:|---:|---:|---:|
| gene-AT1G01010 | 310.35 | -0.1449 | 0.1200 | -1.2071 | 0.2274 | 0.4046 |
| gene-AT1G01020 | 325.07 | -0.0907 | 0.1191 | -0.7613 | 0.4465 | 0.6309 |
| gene-AT1G03987 | 0.00 | NA | NA | NA | NA | NA |
| gene-AT1G01030 | 137.28 | 0.4299 | 0.1744 | 2.4654 | 0.0137 | 0.0442 |
| gene-AT1G01040 | 1076.20 | 0.0675 | 0.0750 | 0.8995 | 0.3684 | 0.5566 |
| gene-AT1G03993 | 1.14 | 2.4155 | 2.0127 | 1.2002 | 0.2301 | NA |

#### Interpretation

Among the first six genes examined, gene-AT1G01030 exhibited statistically significant upregulation at 3h relative to 0h, with a log2 fold change of 0.4299 and an adjusted p-value of 0.0442.

Gene-AT1G03987 had zero normalized expression across all samples, resulting in unavailable fold-change estimates and statistical measurements.

Gene-AT1G03993 exhibited a relatively large positive log2 fold change of 2.4155. However, its low mean expression, large standard error, and unavailable adjusted p-value prevented it from being classified as significantly differentially expressed.

These observations demonstrate the importance of considering expression abundance, fold-change magnitude, statistical uncertainty, and adjusted p-values together when interpreting differential expression results. A large fold change alone does not necessarily indicate statistically significant differential expression.

### Ranking and exporting differential expression results

The differential expression results were ranked according to adjusted p-value, with absolute log2 fold change used as a secondary ranking criterion.

```r
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

write.csv(res_ord, file="star_featurecounts_results.csv")
```

The resulting CSV file contained differential expression results for all 33,245 gene features, including normalized expression, fold-change estimates, and associated statistical measurements.

The available model coefficients were examined using:

```r
resultsNames(dds)
```

The model was constructed with 0h as the reference condition, allowing the expression changes at 3h to be evaluated relative to 0h.

### Principal Component Analysis (PCA)

Principal component analysis was performed to investigate global transcriptional variation, biological replicate consistency, and potential sample outliers.

Variance-stabilizing transformation was applied to reduce the dependence of variance on mean expression.

```r
vsd <- vst(dds, blind = FALSE)

plotPCA(vsd, intgroup = c("time"))
```

The PCA plot was saved using:

```r
ggplot2::ggsave(
  "PCA_plot.png",
  plot = plotPCA(vsd, intgroup = c("time")),
  width = 8,
  height = 5,
  dpi = 300
)
```

#### Figure 2. Principal component analysis of RNA-Seq samples

![Principal component analysis](https://github.com/jsomani31/EPP622-Test_4/blob/main/PCA_plot.png)

Principal component analysis of variance-stabilized gene expression data from Arabidopsis thaliana at 0h and 3h, with three biological replicates per condition.

#### Results and interpretation

PC1 explained 98% of the variation, while PC2 explained 1%.

| Principal component | Explained variation |
|---|---:|
| PC1 | 97.67% |
| PC2 | 1.26% |
| Combined | 98.93% |

The PCA plot revealed two clearly separated clusters corresponding to the 0h and 3h conditions. Separation occurred predominantly along PC1, indicating that sampling time was associated with the major source of transcriptional variation.

Biological replicates clustered according to their respective time points. The 3h samples exhibited relatively tight clustering, whereas the 0h samples showed slightly greater variation along PC2.


### MA plot: 3h versus 0h

An MA plot was generated to visualize the relationship between mean normalized expression and log2 fold change.

Differential expression results were extracted using an adjusted p-value threshold of 0.05.

```r
res_time <- results(dds, alpha = 0.05,
                    contrast = c("time", "3h", "0h"))

plotMA(res_time, ylim=c(-12,12))
```

The MA plot was saved using:

```r
png("MA_plot_3h_vs_0h.png",
    width = 2400, height = 1800, res = 300)

plotMA(res_time, ylim = c(-12, 12))

dev.off()
```

#### Figure 3. MA plot of differential gene expression at 3h relative to 0h

![MA plot of differential gene expression at 3h relative to 0h](https://github.com/jsomani31/EPP622-Test_4/blob/main/MA_plot_3h_vs_0h.png)

Relationship between mean normalized gene expression and log2 fold change. Blue points represent statistically significant differentially expressed genes at an adjusted p-value threshold of 0.05, while grey points represent nonsignificant genes.

#### Results

The MA plot revealed significant differentially expressed genes distributed above and below the zero log2 fold-change line.

Positive log2 fold changes indicated increased gene expression at 3h, whereas negative values indicated decreased expression relative to 0h.

Genes with low to moderate mean normalized expression exhibited a wider range of fold-change estimates. Highly expressed genes generally displayed a narrower distribution of log2 fold changes.

The presence of numerous significantly upregulated and downregulated genes supports substantial transcriptional changes between the two experimental conditions.

### MA plot: 0h versus 3h

The reverse contrast was examined to demonstrate how changing the comparison direction affects the interpretation of log2 fold changes.

```r
res_time <- results(dds, alpha = 0.05,
                    contrast = c("time", "0h", "3h"))

plotMA(res_time, ylim=c(-12,12))
```

The reverse MA plot was saved using:

```r
png("MA_plot_0h_vs_3h.png",
    width = 2400, height = 1800, res = 300)

plotMA(res_time, ylim = c(-12, 12))

dev.off()
```

#### Figure 4. MA plot of differential gene expression at 0h relative to 3h

![MA plot of differential gene expression at 0h relative to 3h](https://github.com/jsomani31/EPP622-Test_4/blob/main/MA_plot_0h_vs_3h.png)
MA plot showing the reverse comparison between the 0h and 3h conditions.

#### Results 
Reversing the contrast reversed the signs of the log2 fold changes observed in the original MA plot.

Genes previously identified as upregulated at 3h appeared downregulated when 3h was used as the reference condition. Similarly, genes downregulated at 3h appeared upregulated in the reverse comparison.

The reverse MA plot therefore represents the same biological comparison expressed in the opposite direction rather than an independent differential expression analysis.

For subsequent analyses, the original 3h versus 0h comparison stored in the `res` object was retained.

### Identification of significant differentially expressed genes

Significant differentially expressed genes were extracted from the original DESeq2 results using an adjusted p-value threshold of 0.05.

```r
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])
```

The significant genes were ranked according to adjusted p-value and absolute log2 fold change.

```r
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]
```

The significant differential expression results were exported as a separate CSV file.

```r
write.csv(res_sig, file="star_featurecounts_sig_results.csv")
```

The total number of significant, upregulated, and downregulated genes was calculated.

```r
c(
  Total_DEGs = nrow(res_sig),
  Upregulated = sum(res_sig$log2FoldChange > 0),
  Downregulated = sum(res_sig$log2FoldChange < 0)
)
```

#### Output

```text
Total_DEGs   Upregulated   Downregulated
      7210          3841            3369
```

#### Results

| Parameter | Number of genes |
|---|---:|
| Total annotated gene features | 33,245 |
| Genes with nonzero counts | 25,741 |
| Genes with zero counts | 7,504 |
| Significant DEGs at FDR 0.10 | 8,337 |
| Significant DEGs at FDR 0.05 | 7,210 |
| Upregulated genes at FDR 0.05 | 3,841 |
| Downregulated genes at FDR 0.05 | 3,369 |
| Percentage of upregulated DEGs | 53.27% |
| Percentage of downregulated DEGs | 46.73% |
| Significant DEGs among expressed genes | 28.01% |

#### Interpretation

At an adjusted p-value threshold of 0.05, a total of 7,210 genes were identified as significantly differentially expressed between the 0h and 3h conditions.

Among these genes, 3,841 were upregulated and 3,369 were downregulated at 3h relative to 0h.

Approximately 28.01% of genes with nonzero counts were significantly differentially expressed, indicating substantial transcriptional changes between the two time points.

The slightly greater proportion of upregulated genes indicates that transcriptional induction was more frequently observed than repression among significant DEGs.

No minimum absolute log2 fold-change threshold was applied during significant DEG identification. The significant genes were filtered from the original results object, which retained the default DESeq2 independent-filtering setting of alpha = 0.1.

### Volcano plot

A volcano plot was generated to visualize the magnitude and statistical significance of differential gene expression.

The EnhancedVolcano package was loaded from the shared R library.

```r
library(EnhancedVolcano)
```

The volcano plot was generated using the complete differential expression results.

```r
EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)
```

The following visualization thresholds were applied according to the course workflow:

| Parameter | Threshold |
|---|---|
| Adjusted p-value | 1 × 10^-100 |
| Absolute log2 fold change | 2 |
| Comparison | 3h versus 0h |

The volcano plot was saved using:

```r
ggplot2::ggsave(
  "Volcano_plot_3h_vs_0h.png",
  plot = EnhancedVolcano(
    res,
    x = 'log2FoldChange',
    lab = row.names(res),
    pCutoff = 1e-100,
    FCcutoff = 2,
    y = 'padj'
  ),
  width = 10,
  height = 8,
  dpi = 300
)
```

#### Figure 5. Volcano plot of differential gene expression at 3h relative to 0h

![Volcaono plot of differential gene expression at 3h relative to 0h](https://github.com/jsomani31/EPP622-Test_4/blob/main/Volcano_plot_3h_vs_0h.png)

Volcano plot showing log2 fold change on the X-axis and negative log10-transformed adjusted p-values on the Y-axis.

Grey points represent genes meeting neither visualization threshold, green points represent genes meeting only the fold-change threshold, blue points represent genes meeting only the statistical significance threshold, and red points represent genes meeting both thresholds.

#### Results and interpretation

The volcano plot revealed substantial differential gene expression between the 0h and 3h conditions.

Numerous genes exhibited statistically significant positive and negative fold changes. A greater concentration of genes meeting both stringent visualization thresholds was observed on the positive side of the plot.

Several genes exhibited positive log2 fold changes approaching 10, indicating exceptionally large relative increases in expression at 3h.

The results were consistent with the DEG summary, which identified a slightly greater number of upregulated genes than downregulated genes.


### Individual gene expression analysis

Normalized expression counts for gene AT4G25480 were examined to visualize differential expression at the individual gene level.

```r
plotCounts(dds, gene="gene-AT4G25480", intgroup="time")
```

The figure was saved using:

```r
png("Gene_AT4G25480_expression.png",
    width = 1800, height = 1800, res = 300)

plotCounts(dds, gene="gene-AT4G25480", intgroup="time")

dev.off()
```

#### Figure 6. Normalized expression of gene AT4G25480 across experimental conditions

![Normalized expression of gene AT4G25480 across experimental conditions](https://github.com/jsomani31/EPP622-Test_4/blob/main/Gene_AT4G25480_expression.png)

Normalized expression counts of gene AT4G25480 at 0h and 3h. Each point represents an individual biological replicate. The Y-axis is displayed on a logarithmic scale.

#### Results and interpretation

Gene AT4G25480 exhibited very low normalized expression at 0h and substantially higher normalized expression at 3h.

The biological replicates at 3h displayed closely grouped expression values, indicating consistent expression within this experimental condition.

The clear separation between the two time points demonstrates strong upregulation of this gene at 3h relative to 0h.

This individual gene expression pattern supports the differential expression results and illustrates how gene-level expression changes can be examined beyond global statistical summaries.

### 8.23 Heatmap of the top 20 differentially expressed genes

A hierarchical clustering heatmap was generated to visualize the expression patterns of the top 20 significant differentially expressed genes across all six biological samples.

The pheatmap package was loaded.

```r
library(pheatmap)
```

The top 20 significant genes were selected based on adjusted p-value, followed by absolute log2 fold change as a secondary ranking criterion.

```r
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 20)]
```

Variance-stabilized expression values were extracted for the selected genes.

```r
mat <- assay(vsd)[top_genes, ]
```

The resulting matrix contained 20 genes and six biological samples.

Expression values were mean-centered for each gene to emphasize relative expression differences across samples.

```r
mat <- mat - rowMeans(mat)
```

The expression matrix was converted into a data frame.

```r
mat <- as.data.frame(mat)
```

Hierarchical clustering was performed for both genes and samples.

```r
pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```

The heatmap was saved using:

```r
pheatmap(mat,
         cluster_rows = TRUE,
         show_rownames = TRUE,
         cluster_cols = TRUE,
         filename = "Heatmap_top20_DEGs.png",
         width = 8,
         height = 8)
```

#### Figure 7. Hierarchical clustering heatmap of the top 20 differentially expressed genes

![Heatmap of top 20 differentially expressed gene](https://github.com/jsomani31/EPP622-Test_4/blob/main/Heatmap_top20_DEGs.png)

Heatmap showing mean-centered, variance-stabilized expression values for the top 20 significant differentially expressed genes across three biological replicates at each time point.

Blue indicates expression below the gene-specific mean, yellow indicates expression near the mean, and red indicates expression above the mean. Dendrograms represent hierarchical clustering of genes and samples.

#### Results and interpretation

The heatmap revealed two distinct sample clusters corresponding to the 0h and 3h experimental conditions.

All three biological replicates from each time point clustered together, demonstrating consistent expression patterns among replicates for the selected genes.

All 20 selected genes exhibited relatively lower expression at 0h and higher expression at 3h.

Genes such as AT5G37260, AT4G25480, and AT4G25470 exhibited particularly pronounced differences in relative expression between the two conditions.

The clear separation of experimental conditions was consistent with the PCA results and supported substantial transcriptional changes between the two time points.

However, the heatmap represents only the top 20 genes ranked by statistical significance. Therefore, the observed expression patterns should not be generalized to all 7,210 significant differentially expressed genes.

###DESeq2 output files

All differential expression results and graphical outputs were saved in the following directory:

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2/`

#### Differential expression results

**Complete differential expression results (33,245 genes):**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2/star_featurecounts_results.csv`

**Significant differentially expressed genes (7,210 genes):**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2/star_featurecounts_sig_results.csv`

**Saved R analysis workspace:**

`/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2/DESeq2_analysis.RData`

#### Generated figures

| Output file | Description |
|---|---|
| dispersion_plot.png | DESeq2 dispersion estimation plot |
| PCA_plot.png | Principal component analysis |
| MA_plot_3h_vs_0h.png | MA plot of the original comparison |
| MA_plot_0h_vs_3h.png | MA plot of the reverse comparison |
| Volcano_plot_3h_vs_0h.png | Volcano plot |
| Gene_AT4G25480_expression.png | Normalized expression of CBF3 |
| Heatmap_top20_DEGs.png | Hierarchical clustering of the top 20 DEGs |
| Heatmap_top50_DEGs.png | Hierarchical clustering of the top 50 DEGs |

### Reference

Staton, M. EPP622 Bioinformatics: DESeq2 Lab.

https://github.com/mestato/EPP622_2026/wiki/DESeq2-Lab

---

## Overall RNA-Seq analysis results

The RNA-Seq analysis workflow was performed using six paired-end Arabidopsis thaliana RNA-Seq samples representing two experimental conditions, 0h and 3h, with three biological replicates per condition.

The workflow included raw read quality assessment, adapter and quality trimming, post-trimming quality assessment, reference genome indexing, read alignment, mapping quality assessment, gene-level quantification, differential expression analysis, and visualization.

### Summary of the RNA-Seq workflow

| Analysis step | Tool |
|---|---|
| Raw read quality assessment | FastQC |
| Aggregation of quality reports | MultiQC |
| Adapter and quality trimming | fastp |
| Post-trimming quality assessment | FastQC and MultiQC |
| Reference genome indexing | STAR |
| Read alignment | STAR |
| Mapping quality assessment | SAMtools and MultiQC |
| Gene-level read quantification | featureCounts |
| Differential expression analysis | DESeq2 |
| Principal component analysis | DESeq2 |
| Volcano plot | EnhancedVolcano |
| Hierarchical clustering heatmap | pheatmap |

## Additional Analysis: A Heatmap of the Top 50 DE Genes with Sample Clustering, Interpreted Against the Experimental Design

### To extend the RNA-Seq analysis beyond the course materials, a hierarchical clustering heatmap of the top 50 differentially expressed genes (DEGs) was generated to investigate gene expression patterns, biological replicate consistency, and sample clustering in relation to the experimental design.

### Selection of the Top 50 Differentially Expressed Genes

The top 50 DEGs were selected from the significant genes (adjusted p-value < 0.05), ranked by adjusted p-value, with absolute log2 fold change used to resolve ties.

```r
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 50)]
```

### Extraction and Mean-Centering of Expression Values

```r
mat <- assay(vsd)[top_genes, ]
mat <- mat - rowMeans(mat)
```

Variance-stabilized expression values were extracted for the selected 50 genes across all six biological samples. Expression values were mean-centered for each gene to visualize relative expression differences between experimental conditions.

### Heatmap Generation and Hierarchical Clustering

```r
pheatmap::pheatmap(mat,
         cluster_rows = TRUE,
         cluster_cols = TRUE,
         show_rownames = TRUE,
         fontsize_row = 7,
         main = "Top 50 Differentially Expressed Genes")
```

Hierarchical clustering was performed on both genes and samples using Euclidean distance and complete linkage, the default methods in the `pheatmap` package.

### Saving the Heatmap

```r
pheatmap::pheatmap(mat,
         cluster_rows = TRUE,
         cluster_cols = TRUE,
         show_rownames = TRUE,
         fontsize_row = 7,
         main = "Top 50 Differentially Expressed Genes",
         filename = "/lustre/isaac24/proj/UTK0505/jsomani/rna_analysis/08_deseq2/Heatmap_top50_DEGs.png",
         width = 9,
         height = 12)
```

#### Figure 8. Hierarchical clustering heatmap of the top 50 differentially expressed genes

<!-- Insert Heatmap_top50_DEGs.png here -->

**Figure caption:** Hierarchical clustering heatmap of the top 50 differentially expressed genes in *Arabidopsis thaliana* under normal (0h) and cold-stress (3h) conditions. Rows represent individual genes, and columns represent biological replicates. Blue indicates expression below the gene-specific mean, whereas orange and red indicate expression above the mean. Dendrograms represent hierarchical clustering relationships among genes and samples.

### Results and Interpretation Against the Experimental Design

The hierarchical clustering heatmap revealed two distinct sample clusters corresponding to the experimental conditions. All three control samples (Col_0h_rep1, Col_0h_rep2, and Col_0h_rep3) clustered together, while all three cold-treated samples (Col_3h_rep1, Col_3h_rep2, and Col_3h_rep3) formed a separate cluster. No obvious misclassified biological replicates were observed, indicating consistent expression patterns within each experimental condition for the selected genes.

Among the top 50 DEGs, 49 exhibited higher expression following cold exposure, whereas AT1G04770 exhibited lower expression and formed a distinct gene cluster.

Notably, several cold-responsive genes showed increased expression following cold exposure:

| Gene | Gene ID | Expression under cold stress |
| --- | --- | --- |
| CBF1 | AT4G25490 | Upregulated |
| CBF2 | AT4G25470 | Upregulated |
| CBF3 | AT4G25480 | Upregulated |
| COR47 | AT1G20440 | Upregulated |

These expression patterns are consistent with the activation of cold-responsive transcriptional pathways in *Arabidopsis thaliana*.

The observed sample clustering was also consistent with the PCA results, where PC1 explained 98% of the variance and clearly separated the control and cold-treated samples. The agreement between these visualizations supports the treatment-associated expression differences and biological replicate consistency.

However, because the heatmap was generated using genes already identified as differentially expressed between the two conditions, the observed separation should not be considered independent validation of the treatment effect. Furthermore, the predominance of upregulated genes among the top 50 DEGs does not necessarily represent the overall transcriptomic response.

### Interpretation Against the Experimental Design

The experimental design consisted of two conditions: normal conditions (0h) and cold stress (3h), with three biological replicates per condition. Based on this design, samples exposed to the same treatment were expected to exhibit similar gene expression profiles and cluster together, while samples from different treatments were expected to form distinct clusters.

The hierarchical clustering heatmap was consistent with this expectation. All three 0h control samples clustered together, while all three 3h cold-treated samples formed a separate cluster. The relatively short dendrogram branches within each treatment group compared with the separation between groups indicate greater expression similarity among biological replicates than between experimental conditions.

Among the top 50 DEGs, 49 showed higher expression following cold exposure, whereas AT1G04770 exhibited the opposite expression pattern. The increased expression of CBF1, CBF2, CBF3, and COR47 is biologically consistent with the activation of cold-responsive transcriptional pathways in Arabidopsis thaliana.

The clustering pattern also agreed with the PCA results, where PC1 explained 98% of the variance and separated the two experimental conditions. No obvious outlier or incorrectly clustered biological replicate was observed.

However, since the top 50 genes were selected based on differential expression between the two conditions, the separation is not an independent validation of the treatment effect.

Overall, the observed clustering matched the experimental design, demonstrating consistent expression patterns among biological replicates and a distinct transcriptional response following three hours of cold exposure.

The hierarchical clustering analysis demonstrated that the expression patterns of the top 50 DEGs were consistent with the experimental design and reflected a coordinated transcriptional response to cold stress.

## Reflection

### 10.1 Within your list of top DEGs, what is the log2 fold expression between normal and cold stress for COR and CBF? Are COR and CBF upregulated or downregulated in the cold-stressed samples?

### 10.1 Within your list of top DEGs, what is the log2 fold expression between normal and cold stress for COR and CBF? Are COR and CBF upregulated or downregulated in the cold-stressed samples?

The differential expression results were examined to investigate the expression of C-repeat binding factors (CBFs) and cold-responsive (COR) genes in *Arabidopsis thaliana* following three hours of cold stress.

Genes were ranked by ascending adjusted p-value, followed by descending absolute log2 fold change.

| Rank | Gene | Gene ID | Log2 fold change (3h vs. 0h) | Adjusted p-value | Regulation | Within top 200 |
|---:|---|---|---:|---:|---|---|
| 1 | CBF3 | AT4G25480 | 9.6485 | 0* | Upregulated | Yes |
| 2 | CBF2 | AT4G25470 | 9.5099 | 0* | Upregulated | Yes |
| 34 | CBF1 | AT4G25490 | 9.3886 | 1.73e-301 | Upregulated | Yes |
| 35 | COR47 | AT1G20440 | 2.2149 | 1.54e-299 | Upregulated | Yes |
| 152 | COR78/RD29A | AT5G52310 | 1.8512 | 5.13e-108 | Upregulated | Yes |
| 369 | COR15B | AT2G42530 | 3.9406 | 3.52e-50 | Upregulated | No |
| 1438 | COR15A | AT2G42540 | 1.5478 | 1.81e-11 | Upregulated | No |

*Adjusted p-values reported as zero reflect numerical precision limitations rather than an exact probability of zero. Ranks represent positions in the sorted differential expression results.*

All three CBF transcription factors were recovered within the top 200 differentially expressed genes. CBF3 and CBF2 occupied the first and second positions, respectively, while CBF1 ranked 34th. COR47 and COR78/RD29A were also recovered within the top 200 genes, ranking 35th and 152nd, respectively.

Although COR15A and COR15B were not among the top 200 DEGs, both genes were significantly upregulated. Therefore, absence from the top 200 does not indicate a lack of biological response.

The strong induction of CBF transcription factors and COR genes is consistent with the activation of cold-responsive transcriptional pathways involved in cold acclimation and freezing tolerance.

These findings are consistent with the cold-response mechanism described by Ding et al. (2022), in which cold-induced calcium signaling through the CPK28-NLP7 module contributes to transcriptional reprogramming in Arabidopsis.

The recovery of established cold-responsive genes provides biological support for the differential expression results. However, differential expression alone cannot establish direct regulatory interactions between CPK28, NLP7, CBF, and COR genes. Additional functional experiments would be required to demonstrate these relationships.

### Walk through your mapping QC and featureCounts output. What fraction of reads mapped uniquely? What percentage of reads are unmapped, multimapping, and NoFeatures? What do these categories mean, and are there any red flags?

The STAR alignment results showed consistently high unique mapping percentages across all six biological samples.

| Sample | Uniquely mapped (%) | Multimapping (%) | Unmapped: too short (%) |
|---|---:|---:|---:|
| Col_0h_rep1 | 98.45 | 1.10 | 0.45 |
| Col_0h_rep2 | 98.44 | 1.08 | 0.48 |
| Col_0h_rep3 | 98.42 | 1.10 | 0.47 |
| Col_3h_rep1 | 98.48 | 1.08 | 0.44 |
| Col_3h_rep2 | 98.55 | 1.01 | 0.43 |
| Col_3h_rep3 | 98.36 | 1.16 | 0.48 |

Approximately 98.36–98.55% of reads mapped uniquely to the reference genome, while 1.01–1.16% mapped to multiple genomic locations. Approximately 0.43–0.48% were classified as unmapped because they were too short.

The featureCounts results showed that approximately 96.2–96.6% of evaluated fragments were successfully assigned to annotated genes.

| featureCounts category | Approximate percentage |
|---|---:|
| Assigned | 96.2–96.6% |
| Unassigned_MultiMapping | 2.5–2.8% |
| Unassigned_NoFeatures | 0.5–0.7% |
| Unassigned_Ambiguity | 0.2–0.3% |

The different mapping and assignment categories can be interpreted as follows:

- Uniquely mapped: Reads that align to a single genomic location.
- Multimapping: Reads that align to multiple genomic locations, potentially due to repetitive sequences, duplicated genes, or highly similar gene families.
- Unmapped: Reads that cannot be confidently aligned to the reference genome.
- NoFeatures: Aligned fragments that do not overlap eligible annotated features under the selected counting parameters.
- Ambiguity: Fragments that overlap multiple eligible genes and cannot be assigned unambiguously.
- Assigned: Fragments successfully assigned to annotated genes.

I did not identify any obvious red flags in the mapping or gene quantification results. The high unique mapping percentages, high gene assignment rates, and consistency across biological replicates indicate successful alignment and quantification.

In a real RNA-Seq analysis, unusually high unmapped percentages could indicate poor sequencing quality, contamination, or an inappropriate reference genome. High multimapping percentages could indicate repetitive sequences or highly similar genomic regions. High NoFeatures percentages could indicate incomplete genome annotation, incorrect strandedness settings, or incompatibility between the reference genome and annotation.

I would evaluate these metrics by comparing biological replicates, examining FastQC and MultiQC reports, and considering the characteristics of the organism and sequencing library.

It is also important to distinguish STAR mapping statistics from featureCounts assignment statistics because these tools evaluate different aspects of the workflow and use different denominators.

### Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNA-Seq analysis, what would you do about it in a real project, and what are the consequences of dropping it?

The PCA plot showed clear separation between the normal (0h) and cold-stressed (3h) samples. PC1 explained 98% of the variation, while PC2 explained 1%.

All three biological replicates within each treatment clustered together, suggesting that treatment was associated with the major source of transcriptional variation in the dataset. The 3h samples exhibited relatively tight clustering, whereas the 0h samples showed slightly greater variation along PC2. However, no obvious sample outliers were observed in the first two principal components.

If a biological replicate behaved differently in a real RNA-Seq project, I would not immediately exclude it. Instead, I would investigate potential causes by examining sequencing quality, mapping percentages, library size, RNA integrity, sample identity, experimental records, and possible batch effects.

I would also examine sample-distance plots, gene expression distributions, and other quality-control measurements to determine whether the unusual expression pattern resulted from technical problems or genuine biological variation.

If the variation represented genuine biological differences, I would retain the replicate. However, if there were convincing evidence of contamination, sample misidentification, or technical failure, exclusion could be justified.

Removing a replicate would reduce the sample size and statistical power, potentially affect dispersion estimation, and alter the number and identity of significant differentially expressed genes. In this experiment, removing one replicate would reduce the affected treatment group from three biological replicates to two, making the experimental design unbalanced.

I would therefore compare the differential expression results with and without the problematic replicate and clearly document the justification for any exclusion.

In the present dataset, the consistent clustering of biological replicates provided no obvious reason to exclude any sample.

###Counting reads per gene requires an annotation. Name one specific way your annotation choice could change which genes come out significant.

Genome annotation plays an important role in RNA-Seq analysis because it determines which genomic regions are recognized as genes and how aligned fragments are assigned to them.

In this analysis, featureCounts was performed using the gene feature type and ID attribute from the modified GFF annotation file.

One specific example is the difference between counting reads across entire annotated gene regions and counting only reads overlapping annotated exons.

Because this analysis used gene-level features, fragments overlapping intronic regions within annotated gene boundaries could contribute to gene counts. In contrast, an exon-based counting strategy would generally exclude fragments that overlap only intronic regions.

If cold stress altered intron retention or the abundance of incompletely processed transcripts, counting entire gene regions could produce different expression estimates compared with exon-based counting.

This difference could affect normalized gene counts, estimated log2 fold changes, dispersion estimates, and adjusted p-values. Consequently, a gene identified as significantly differentially expressed using one counting strategy might not be significant using another.

Incomplete gene boundaries or missing gene annotations could also result in fragments being classified as NoFeatures, leading to underestimated gene expression.

This exercise demonstrated that genome annotation is not simply a reference file but an important analytical decision that can influence the biological conclusions of an RNA-Seq study.

### Reference

Ding et al. (2022). CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis. Science Advances, 8, eabn7901.

https://doi.org/10.1126/sciadv.abn7901

NCBI BioProject: PRJNA815365.




