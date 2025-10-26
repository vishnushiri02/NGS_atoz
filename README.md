# All about NGS analysis
This repository contains my NGS formalised learning demonstrations.
# Get to know the FASTQ files better
- SRR Accession ID: SRR030834
![SRR INFO](Pictures/about_SRR030834.png)*Sequencing and meta information*

```bash
mkdir SRA_download
cd SRA_download
fastq-dump -v SRR030834
```
![](Pictures/fastq_dump_result.png)*Result of FASTQ-Dump*

# Quality assessment 

- Utilisation of FASTQC to analyse the downloaded FASTQ files.
- Pair end sequences were downloded accessionID: SRR957824
![SRR957824 Info](Pictures/about_SRR957824.png)
```bash
mkdir fastq_qualitycheck
cd fastq_qualitycheck
fastq-dump -split-3 SRR957824
# Results in two files SRR957824_1.fastq and SRR957824_2.fastq as -split-3 is used
mkdir qc
fastqc *.fastq --outdir qc
# Results in 4 files one quality report for each file as html and zip files

```
- FastQ option split-3 seperates the paired end reads into forward, reverse and unpaired reads(if present)

## Per base sequence quality
![per base seq quality](Pictures/per_base_quality.png)
- Module fails
-  For almost all the positions, the minimum quality score is aroud 2 (60% probabiity of being wrong)
- very long boxes denote high variability in the base quality at a position.
- The sequences with low quality should be filtered and the rest of the sequence should be clipped

## Per sequence quality scores
![per sequence quality scores](Pictures/per_sequence_quality.png)
- Module pass
- In total there are 1792335 sequences. around 13\% of the sequences have mean sequence quality around 2. Majority seem to have good quality.
- May be these reads gets filtered out when trying to improve the per base sequence quality

## Per base sequence content
![Per base sequence content](Pictures/per_base_sequence_content.png)
- Module fails
- Bias observed till position 79. 
- This can get resolved when low quality reads get filtered

## Per sequence GC content
![Per seq GC content](Pictures/per_sequence_gc_content.png)
- Module passes
- The theoritical and observed GC content distribution preserve the same trend

## Per base N content
![per base N content](Pictures/per_base_n_content.png)
- Module pass
- Shows no indication of call failure

## Sequence length distribution
![sequence length distribution](Pictures/sequence_length_distribution.png)
- Module pass
- All the sequnces are around 150bp

## Sequence Duplication level
![sequence suplication level](Pictures/duplication_levels.png)
- Module pass
- Low level of duplication - hinting high coverage breadth

## Over represented sequences
![over represented sequences](Pictures/over_represernted_seq.png)
- Module warning
- both the sequences are found in 0.1\% of the total sequences


## Adapter content
![adapter content](Pictures/adapter_content.png)
- Module error
- It is seen that, a little more than 10% of the reads have poly A adapter contamination

## Kmer content
> This plot is made visible explicitely by modifying the *limits.txt* file in the Configuration directory of FastQC
![kmer content](Pictures/kmer_profiles.png)
- Module error
- The 6 kmers have positional bias (low P values) at the beginning position of the reads - hinting potential bias in library preparation

# Processing the FastQ reads
## Trimmomatic
- Created by illumina
```bash
mkdir preprocessing_QC
cd preprocessing_QC
trimmomatic PE ../fastq_qualitycheck/*.fastq -baseout SRR957824_long LEADING:3 TRAILING:3 SLIDINGWINDOW:5:30 MINLEN:150
```
- The preprocessing dropped aroud 46% of the reads. Only 16% of the reads survives  as a pair. ![](Pictures/NO_adapters%20.png)
### After processing
![](Pictures/per_base_quality_after_trim.png)
![](Pictures/per_base_sequence_content_after_trimming.png)*gets warning*
![](Pictures/adapter_content_after_trim.png)
- The module per base GC content signals failure. QC of raw seq before processing, the per base GC content module passes. ![](Pictures/per_sequence_gc_content_after_trim.png)
- The kmer module fails. This time the kmer bias are signal at the end of the reads unlike earlier. ![](Pictures/kmer_profiles_after_trim.png)


The processing steps with different options and adapter sequences was tried as a process of playing around. When two adapter sequences files were used sequentially, the kmer module passes.

## Fastp
- A Preprocessing tool, that also does the QC report
```bash
fastp --in1 ../fastq_qualitycheck/SRR957824_1.fastq --in2 ../fastq_qualitycheck/SRR957824_2.fastq --out1 SRR957824_1_processed --out2 SRR957824_2_processed --qualified_quality_phred 30 --cut_tail_mean_quality 30 --cut_tail_window_size 1 --cut_tail --length_required 150
```
- The criterias were kept close to the trimmomatic criteria as much as possible to do a better comparison. 
- The html QC report given by the program ([html qc report](/Users/vishnushiri/Documents/upskilling/NGS_atoz/General_initial_steps/preprocessing_QC_fastp)), shows the metrices before and after processing.
- Fastqc was ran nevertheless on the generated preprocessed reads, it seems much better than the trimmomatic output - No failed modules. 2 warnings - GC content and perbase content.


## Cutadapt
```bash
cutadapt -q 3,3 -Q 3,3 -a file:../preprocessing_QC_trimmomatic/try/all\ adapters/all_adapter.fa -A file:../preprocessing_QC_trimmomatic/try/all\ adapters/all_adapter.fa --pair-filter=any --minimum-length=150 -o SRR957824_1_processed -p SRR957824_2_processed ../fastq_qualitycheck/SRR957824_1.fastq ../fastq_qualitycheck/SRR957824_2.fastq >cutadapt.log
```
- options a,A looks for the specified adapters only in the 3' of the forward and the reverse reads.
- Since the adapters are in the file, -a/A file: is used to specify the file.
- On running fastqc, it is seen that 3 modules get a warning - per base seq content, GC% (trend similar to fastp preprocessing), Kmer - one 7mer is enriched in the begining and end of the sequence.
-  The adapter trimming summary is recorded in the log file - for each adapter sequence considered, how many sequences were trimmed.

## Read Mapping
### Reference genome and annotation downloaded using ftp
```bash
 wget -O "Human_grch38_ref.fna.gz" https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.fna.gz

 wget -O "Human_Genomic_annotation_grch38.gtf.gz" https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.gtf.gz

```

-O specifying the output file name
The ftps link was obtained from the NCBI. 
    1. Search for GRCH38
    2. In Genome box click Assembly/Genome
    3. click the ftp tab
    4. look for genomic.fna.gz file

### Reference Genome indexing
```bash
samtools faidx Human_grch38_ref.fna
```
Creates a index file with .fai extension with 5 columns 
![fai file](Pictures/Fai_file.png)

### Downloading the FASTQ reads
```bash
fastq-dump -v --split-3 SRR769545
```
![](Pictures/mapping_reads.png)__*Information on the reads to be mapped*__ <br>

- The reads are of good quality, fails kmer and per tile sequence quality test. Nevertheless preprocessing is performed.
- Since there are no any specific faults other than the kmer content, I choose to go ahead with fastp leveraging the option of autmatic adapter detection :- --detect_adapter_for_pe option
 ```bash
 fastp --in1 ../../SRR769545_1.fastq --in2 ../../SRR769545_2.fastq --out1 SRR769545_preprocessed_adadet_1.fastq --out2 SRR769545_preprocessed_adadet_2.fastq --detect_adapter_for_pe --qualified_quality_phred 30 --cut_tail_mean_quality 30 --cut_tail_window_size 1 --cut_tail --length_required 101
 ```
 After preprocessing, the reads pass all the QC tests (No kmer enrichment).

 There are around 19749789 sequences in the fastq files.

 ### Burrows-wheeler Aligner

 __Generation of the BWT of the genome__
 
 ```bash
 bwa index Human_grch38_ref.fna
 ```

Results in 5 index files with different extensions (3 binary, 2 files containg the annotation)

__bwa mem algorithm__

```bash
bwa mem -t 4 ref_genome/Human_grch38_ref.fna Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq > sam/SRR769545_mem.sam 2> sam/SRR769545_mem.log
```
- "2>" to redirect command execution lines to the log file. 
To know the number of reads processed, the log file was processed using the awk command. The number of reads processed is the sum of total number of reads processed from both the files. This step was done to ensure all the reads are processed.
```bash
gawk -v sum=0 'match($0,/Processed\s+([0-9]+)/,sr){sum = sum+sr[1]}END{print sum}' sam/*.log
```
```bash
#storing the flagstat
(printf "BWA_mem\n" ; samtools flagstat SRR769545_mem.sam) > SRR769545_mem_flagstat.txt
```

__bwa sw algorithm__

```bash
bwa bwasw ../ref_genome/Human_grch38_ref.fna ../Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq ../Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq > SRR769545_sw.sam 2> SRR769545_sw.log
```
- very slow comparing to bwa mem

```bash
#storing the flagstat
(printf "BWA_sw\n" ; samtools flagstat SRR769545_sw.sam) > SRR769545_sw_flagstat.txt
```
```bash
gawk -v sum=0 'match($0,/read\s+([0-9]+)/,sr){sum = sum+sr[1]}END{print sum}' *sw.log
```
- To check the reads processed

__bwa backtrack__

```bash
bwa aln ../ref_genome/Human_grch38_ref.fna ../Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq > ../Reads/preprocess/SRR769545_1.sai

bwa aln ../ref_genome/Human_grch38_ref.fna ../Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq > ../Reads/preprocess/SRR769545_2.sai

bwa sampe ../ref_genome/Human_grch38_ref.fna ../Reads/preprocess/SRR769545_*.sai ../Reads/preprocess/SRR769545_*.fastq > SRR769545_aln.sam 2> SRR769545_aln.log

#storing the flagstat
(printf "BWA_aln\n" ; samtools flagstat SRR769545_aln.sam) > SRR769545_aln_flagstat.txt
```
For Illumina short reads of length - 100bp with error rates of 2%
2 steps: 
- bwa aln - finds the positions in the genome where the short reads align - suffix array index is generated
- bwa samse / bwa sampe - generates the alignment for the reads

### Bowtie2
- Build the genome seq index
```bash
bowtie2-build --threads 4 ref_genome/Human_grch38_ref.fna ref_genome/bowtie2
```
- Align the reads to the genome
```bash
bowtie2 -x ../ref_genome/bowtie2 -1 ../Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq -2 ../Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq -S SRR769545_bowtie2.sam

```
-x the prefix of te bowtie2 index. 
-S output samfile name.
if -b; then output bam file name.

- flagstat
```bash
(printf "Bowtie2\n" ; samtools flagstat SRR769545_bowtie2.sam) > SRR769545_bowtie2_flagstat.txt
```

### Hisat2
- To build the genome index. Input reference sequence and the prefix for the generated index file
- very fast
```bash
hisat2-build ref_genome/Human_grch38_ref.fna ref_genome/hisat2
```
- Alignment
```bash
hisat2 -x ../ref_genome/hisat2 -1 ../Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq -2 ../Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq -S SRR769545_hisat2.sam 2> SRR769545_hisat2.log
```
- flagstat
```bash
(printf "Hisat2\n" ; samtools flagstat SRR769545_hisat2.sam) > SRR769545_hisat2_flagstat.txt
```

### STAR
- Aligner for RNA-seq Data
```bash
star --runThreadN 4 --runMode genomeGenerate --genomeDir index_dir --genomeFastaFiles ../ref_genome/Human_grch38_ref.fna --sjdbGTFfile ../ref_genome/Human_Genomic_annotation_grch38.gtf --sjdbOverhang 100
```
 Here just to compare the aligners, reads from the exome sequencing is mapped to the human reference genome using STAR, while it is designed for RNA-seq.
```bash
star --runThreadN 4 --runMode alignReads --outSAMtype BAM Unsorted --genomeDir index_dir --outFileNamePrefix STARoutput/SRR769545_star --readFilesIn ../Reads/preprocess/SRR769545_preprocessed_adadet_1.fastq ../Reads/preprocess/SRR769545_preprocessed_adadet_2.fastq 2>SRR769545_star.log
```

- flagstat
```bash
(printf "STAR\n" ; samtools flagstat SRR769545_star.sam) > SRR769545_star_flagstat.txt
```

## Comparison of the alignment between aligners
- All the flagstats were compiled into a single tsv file for better comparison.
```bash
paste -d "\t" $(find . -type f -name *flagstat.txt) > all_flag_stat.tsv
```
This command finds file with name given in any location and pastes the contents with tab as delimiter. This was the tsv was built.
![](Pictures/Different_aligners_flagstat.png)

- **samtools flagstat** command reports count on various categories.
- These counts are derieved from the alignment file - sam/bam
- On comapring the flagstat, it is seen that around 99% of the reads in the generated sam files are mapped.
- The number of supplementary alignments and the secondary alignments depends on the aligners that were used to perform the alignment.
- STAR has more secondary alignment, followed by hisat2 
- BWA mem provides supplementary alignments

### Dealing with the sam/bam files

**Sorting the alignemts**
```bash
samtools sort -@ 4 -T bowtie2_sorted.temp -o SRR769545_bowtie2_sorted.bam SRR769545_bowtie2.bam 
```
Sorts the bam file by the left most coordinates of the alignment

**Extracting alignments of an interested region**
- Wishing to get the alignemt of X chromosome
- getting the RNAME present in the alignment file
- Column 3 is the RNAME field in a samfile
- bam is used for faster processing
```bash
 samtools view SRR769545_bowtie2_sorted.bam | awk '{print $3}' | sort -u 
```
The output shows that the alignemt has both the chromosome sequences and also genomic scaffolds and contigs (from the accession IDs)

```bash
samtools view SRR769545_bowtie2_sorted.bam NC_012920.1 > mitochondrial_human.sam
```

- Count the number of read alignments in the sam/bam file
```bash
samtools view -c SRR769545_bowtie2.sam
```

- Counting the number of singletons - paired (0X1=1),read mapped (0x4=0),mate unmapped (0X8=1). Filter the singletons and count
```bash
samtools view -c -f 9 -F 4 SRR769545_bowtie2_sorted.bam
```

- Counting reads with insertions/deletion

```bash
samtools view -F 4 SRR769545_bowtie2_sorted.bam | gawk -v sum=0 'match($6,/([ID])/,f){if(f[1])sum=sum+1}END{print sum}'
```

## Remove Duplicates
```bash
samtools rmdup SRR769545_bowtie2_sorted.bam SRR769545_bowtie2_sorted_rmdup.bam 2> SRR769545_bowtie2_rmdup.log
```
- markdup program
```bash
# To sort the bam file based on name
samtools sort -n -@ 4 -T SRR769545_bowtie2_name_sort.temp -o SRR769545_bowtie2_name_sort.bam SRR769545_bowtie2.bam 
# Fixing the mate MC tag is created in the resulting file
samtools fixmate -m SRR769545_bowtie2_name_sort.bam SRR769545_bowtie2_name_sort_matefixed.bam
# To sort the bam based on the coordinates (default option)
samtools sort -@ 4 -T SRR769545_bowtie2_coorsort_matefixed.temp -o SRR769545_bowtie2_coorsort_matefixed.bam SRR769545_bowtie2_name_sort_matefixed.bam 
# To mark the duplicates (only marks,flagstat check)
samtools markdup SRR769545_bowtie2_coorsort_matefixed.bam SRR769545_bowtie2_coorsort_matefixed_dupmar.bam
# To marks and removes the duplicates
samtools markdup -r SRR769545_bowtie2_coorsort_matefixed.bam SRR769545_bowtie2_coorsort_matefixed_dupmar_rem.bam
#OR
# To remove the marked duplicates
samtools markdup -r SRR769545_bowtie2_coorsort_matefixed_dupmar.bam SRR769545_bowtie2_coorsort_matefixed_remo.bam

```

## Descriptive statistics
**Coverage**
```bash
samtools coverage SRR769545_bowtie2_sorted.bam > Coverage.tsv
```
- This command outputs coverage statistics as a tsv file
- It is seen that the coverage is very poor for all the chromosomes, but good for mitochondrial genome.

**Depth**
```bash
samtools depth -H SRR769545_bowtie2_sorted.bam -r NC_012920.1:1-16569 > depth.tsv
```
- Outputs 3 columms Chromosome, Position, Number of reads that cover that specific position

**QualiMap**

- Apart from seeing the samtools stats, Qualimap was used to get the evaluations of the read alignmets generated.
- Bowtie2 output BAM (sorted according to coordinate and the dplicates marked and removed) was used to try Qualimap

![](Pictures/Qualimap_alignment_summary.png) **Overall summary of the alignment**


![](Pictures/Qualimap_coverage.png) **Coverage Depth Histogram - Not Really great, because the number of reads is quite low for aligning against whole genome**

![](Pictures/qualimap_coverage_breadth.png) **Percentage of the genome that is covered by the alignment at cetrain depth**

Looking through the report of Qualimap, it seems that the alignment is not really great.
Samtools coverage command resulted in a table with depth and coverage breadth. Looking into this it is seen that there is good coverage (breadth and depth) for mitochondrial genome NC_012920.1. Hence Qualimap for the mitochondrial genome alone was generated. 

```bash
# To retrieve the aignment portion to the mitochondrail genome
samtools view -h SRR769545_bowtie2_coorsort_matefixed_remo.bam NC_012920.1 > mitochondrial_alignment.bam 
# To get the annotation information of the mitochondiral genome
grep "NC_012920.1" ../ref_genome/Human_Genomic_annotation_grch38.gtf > mitochondrial.gtf
```
- This alignment has a depth of 35.758. This part of the alignment is good.

![](Pictures/Qualimap_mitochondrial_coverage.png)**Good sequencing depth**
![](Pictures/qualimap_mitochondrial_coverage_breadth.png)**Entire ref area is mapped atleast once**

- It is seen that coverage and depth are high for several contigs and scaffolds that belong to the hg38 reference genome assembly

> A oneliner to get the sequence length of mitochondrial genomic DNA
> - ">"  symbol is treated as record separator, hence awk considers each of the FASTA entry as a line (header + sequence). Since ">" is consdered as Record separator, it is not used in the pattern search.
> - /^NC_012920.1/ points the line of interest. This quried line is concatinated with a ">" and stored in the line variable [line=">"$0].
> - To Calculate the length of the sequence, the code gets rid of the header line and the carriage return at the end of each line.
> - the length function gets the length of the sequence.
> It is a little hardcoded, but can be generalised.
```bash
gawk 'BEGIN{RS=">"}/^NC_012920.1/{line=">"$0}END{seq=gensub(/^>[^\n]+\n/," ",1,line);gsub(/\s|\n/,"",seq);print length(seq)}' ../ref_genome/Human_grch38_ref.fna
```