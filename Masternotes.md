## Description of Experimental Design

This study investigates how thiamine availability affects gene expression and metabolic responses in *Candida albicans*, which is a commensal yeast that can cause a variety of pathologies. The experiment compares *C. albicans* grown under two conditions: Thi+ (growth in the presence of thiamine) and Thi- (growth in the absence of thiamine). Each treatment condition includes three biological replicate samples, resulting in a total of six biological samples.

The sequencing data consisted of paired-end reads, with separate FASTQ files with the forward and reverse reads for each biological sample.

### Sequencing Files

|Sample|Experimental Condition|Forward Reads|Reverse Reads|
|---|---|---|---|
|WTA1|Thi+|WTA1_1.fq|WTA1_2.fq|
|WTA2|Thi-|WTA2_1.fq|WTA2_2.fq|
|WTB1|Thi+|WTB1_1.fq|WTB1_2.fq|
|WTB2|Thi-|WTB2_1.fq|WTB2_2.fq|
|WTC1|Thi+|WTC1_1.fq|WTC1_2.fq|
|WTC2|Thi-|WTC2_1.fq|WTC2_2.fq|

For the initial steps of the RNA-seq workflow, I worked with the WTA1 and WTA2 samples, representing growth in the presence and absence of thiamine, respectively. 

The bioinformatics workflow consisted of assessing raw sequencing read quality using FastQC, trimming reads with Trimmomatic, aligning the cleaned reads to a *C. albicans* reference genome using Bowtie2, and quantifying gene-level read counts using HTSeq. DESeq2 was then used to identify differentially expressed genes between the two experimental conditions, followed by Gene Ontology (GO) enrichment analysis using PANTHER to investigate the biological significance of the differentially expressed genes.  

## Raw Reads

The sequencing data consisted of paired-end reads, with separate FASTQ files containing the forward and reverse reads for each sample. I first determined the number of original read pairs in the WTA1 and WTA2 samples.

|Sample|Forward FASTQ File|Reverse FASTQ File|Number of Original Read Pairs|
|---|---|---|---|
|WTA1|WTA1_1.fq|WTA1_2.fq|21,098,941|
|WTA2|WTA2_1.fq|WTA2_2.fq|21,972,519|

I used FASTQC to evaluate the quality of the raw sequencing reads before trimmming. I examined the quality-control reports for both the forward and reverse reads and identified modules that were flagged as potential concerns. For both the forward and reverse reads of the WTA1 sample, the main flagged modules were Per Base Sequence Content, Per Sequence GC Content, and Sequence Duplication Levels. 

WTA1 Forward: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 48 03 PM" src="https://github.com/user-attachments/assets/54d646bc-3377-4573-8ee3-8baaf32539a6" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 48 18 PM" src="https://github.com/user-attachments/assets/b1184867-56d8-409a-a68f-121d3bcba866" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 48 31 PM" src="https://github.com/user-attachments/assets/3ba81652-c027-49b4-ac91-b3d1e4227f3a" />

WTA1 Reverse: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 49 03 PM" src="https://github.com/user-attachments/assets/851aabf6-bf08-445d-8c55-a1d5ff6db8a2" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 49 15 PM" src="https://github.com/user-attachments/assets/4cb9ed25-f3de-4cfb-9c0b-a6d51dab5ab2" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 49 34 PM" src="https://github.com/user-attachments/assets/67906418-cb32-4cab-83aa-8c21f23ee19e" />

In the WTA2 sample, for the forward reads, the main flagged modules were Per Base Sequence Content and Sequence Duplication Levels. 

WTA2 Forward: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 50 15 PM" src="https://github.com/user-attachments/assets/93721bae-f0d6-4f32-adbb-96623176b8a4" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 50 28 PM" src="https://github.com/user-attachments/assets/ae3e0190-b96a-4954-a577-4f777ede8099" />

For the reverse reads, the main flagged modules were Per Tile Sequence Quality, Per Sequence GC Content, and Sequence Duplication Levels. 

WTA2 Reverse: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 50 49 PM" src="https://github.com/user-attachments/assets/c88c9184-bcba-4b88-85c0-69682cf6754c" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 51 07 PM" src="https://github.com/user-attachments/assets/f7494d66-b31d-49c6-8428-cee4eccf4f3d" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 51 18 PM" src="https://github.com/user-attachments/assets/c0f03740-0d2b-437c-aba0-54d321097174" />

## Cleaning
I used Trimmomatic to clean the paired-end sequencing reads before alignment. Trimming was performed to remove low-quality bases and reads that did not meet the specified quality and length criteria.

[Trimmomatic Script](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/4480e4b229ef2ebed3e0fa842e05009ba0d211a9/Scripts/trimmomatic_RNAseq.SBATCH)

After trimming, I recorded the number of read pairs retained in the paired-end output files.

|Sample|Original Read Pairs|Retained Read Pairs|Percentage Retained|Percentage Not Retained as Pairs|
|---|---|---|---|---|
|WTA1|21,098,941|20,359,567|96.50%|3.50%|
|WTA2|21,972,519|21,188,745|96.43%|3.57%|

Both samples retained more than 96% of their original read pairs following trimming, indicating that the majority of the sequencing data was retained for subsequent analysis.

The cleaned paired-end files used for alignment were:

|Sample|Forward Reads|Reverse Reads|
|---|---|---|
|WTA1|WTA1_1PE|WTA1_2PE|
|WTA2|WTA2_1PE|WTA2_2PE|

I ran FastQC again on the cleaned reads to assess their quality after trimming. In the WTA1 sample forward and reverse reads, the main flagged modules were Per Sequence GC Content, Sequence Length Distribution, and Sequence Duplication Levels.

WTA1 Forward: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 55 43 PM" src="https://github.com/user-attachments/assets/3bcab82d-9ba5-44ee-88dd-05feca099597" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 55 55 PM" src="https://github.com/user-attachments/assets/925e1be4-7b65-401a-9f48-292544437f6a" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 56 06 PM" src="https://github.com/user-attachments/assets/8463b884-8a6a-4fc1-b530-ea52e1fe47b0" />

WTA1 Reverse: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 56 46 PM" src="https://github.com/user-attachments/assets/de9e4828-2a32-44aa-bfa7-e721ef4ed724" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 57 29 PM" src="https://github.com/user-attachments/assets/40066eab-e635-4e1d-a560-85d0c32c0522" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 57 42 PM" src="https://github.com/user-attachments/assets/1537ceb9-8ccb-4b63-9cd6-8be5f729d825" />

In the WTA2 sample forward and reverse reads, the main flagged modules were Sequence Length Distribution and Sequence Duplication Levels. 

WTA2 Forward: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 58 41 PM" src="https://github.com/user-attachments/assets/266b5fb2-c77e-4760-9f2b-7cf8deb04162" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 58 53 PM" src="https://github.com/user-attachments/assets/e346c107-ce94-4b06-9a20-5523efd20061" />

WTA2 Reverse: <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 59 10 PM" src="https://github.com/user-attachments/assets/0e968546-3a4a-4441-9791-76bdc3d81192" /> <img width="218" height="162" alt="Screenshot 2026-11-09 at 7 59 21 PM" src="https://github.com/user-attachments/assets/cf5ac529-7854-4de8-839b-16529ba685d1" />

The cleaned paired-end reads were subsequently used for alignment to the reference genome.

## Alignment
To align the cleaned sequencing reads, I first downloaded a *Candida albicans* reference genome from NCBI. 

[Reference Genome](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/182/965/GCF_000182965.3_ASM18296v3/GCF_000182965.3_ASM18296v3_genomic.fna.gz)

I then build a Bowtie2 index using the following command: bowtie2-build GCF_000182965.3_ASM18296v3_genomic.fna calb

This command generated the Bowtie2 index files with the prefix calb, which were used for read alignment. 

I aligned the cleaned forward and reverse reads from each sample to the indexed *C. albicans* reference genome using Bowtie2. 

[Bowtie2 Script](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/0b784226607903fda1915f0785caadcb39f11142/Scripts/bowtie2.SBATCH)

|Sample|Forward Input|Reverse Input|Output File|Aligned Concordantly Exactly Once|
|---|---|---|---|---|
|WTA1|WTA1_1PE|WTA1_2PE|WTA1.sam|88.72%|
|WTA2|WTA2_1PE|WTA2_2PE|WTA2.sam|89.22%|

The alignment results were obtained from the Bowtie2 output files.

WTA1 Alignment Results: 
<img width="218" height="162" alt="Screenshot 2026-11-20 at 1 46 37 PM" src="https://github.com/user-attachments/assets/c1096eb9-73e0-4712-b76e-f90e497d37f7" />

WTA2 Alignment Results:
<img width="218" height="162" alt="Screenshot 2026-11-20 at 2 28 56 PM" src="https://github.com/user-attachments/assets/41bc5380-7c61-4b53-aeaf-97c3d7e96038" />

Approximately 89% of the read pairs in both samples aligned concordantly exactly once to the reference genome, which indicates that the majority of the cleaned read pairs aligned to a single location with the expected paired-end orientation and distance. 

After alignment, I converted the SAM files into BAM format using SAMtools. BAM files contain the same alignment information as SAM files but in a compressed binary format.

For WTA1, I used the following commands: 
samtools view -S -b WTA1.sam > WTA1.bam
samtools sort WTA1.bam -o WTA1.srt.bam 

For WTA2, I used the following commands: 
samtools view -S -b WTA2.sam > WTA2.bam
samtools sort WTA2.bam -o WTA2.srt.bam. 

Sorting organizes the alignments by genomic position. The sorted BAM files were subsequently used as input for HTSeq to quantify gene-level read counts. 

## HTseq
After the alignment, I used HTSeq to quantify the number of reads associated with each gene. These gene-level read counts were subsequently used to compare gene expression between the two experimental conditions.

To prepare for gene-level read counting, I created a Conda environment and installed HTSeq on the HPC system.

I used the following commands: 

module load anaconda3
conda create --name htseq
conda init

After logging out and back into the HPC system, I ran:

module load anaconda3
conda activate htseq
conda install -c bioconda htseq

This environment allowed me to run HTSeq independently of the other software environments used earlier in the workflow. 

I then wrote out the [SBATCH script](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/0b784226607903fda1915f0785caadcb39f11142/Scripts/htseq.SBATCH) to run HTSeq on the aligned sequencing data. HTSeq is used to count sequencing reads that overlap annotated genomic features, such as genes. These counts can subsequently be used to compare gene expression across samples.

For this analysis, I obtained a gene annotation file in GTF format from NCBI. 

[Annotation File](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/182/965/GCF_000182965.3_ASM18296v3/GCF_000182965.3_ASM18296v3_genomic.gtf.gz). 

|Sample|Input File|Output File|
|---|---|---|
|WTA1|WTA1.srt.bam|WTA1_htseqCount|
|WTA2|WTA2.srt.bam|WTA2_htseqCount|

To check the htseq-count results, I compared the number of lines in each output file to the number of annotated genes reported by NCBI.

|Sample|Number of Lines in HTSeq Output|
|---|---|
|WTA1|6268|
|WTA2|6268|

NCBI reported that the *Candida albicans* genome has 6263 genes, so the htseq-count results matched the NCBI information.

## DESeq2 Analysis
We used the gene-level read counts obtained from HTSeq as input for differential gene expression analysis using DESeq2 in R. The purpose of this analysis was to identify genes that were differentially expressed between *C. albicans* grown in the presence and absence of thiamine.

The [DESeq2 R script](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/7eb630d9722cde9c3537c63e58458fc959c4d756/Scripts/calb_DESeq_script.R) produced a PCA plot, volcano plot, and a table with the significantly differentially expressed genes. 

### PCA Plot 
<img width="380" height="138" alt="Screenshot 2026-12-05 at 4 40 34 PM" src="https://github.com/user-attachments/assets/4cd71803-83f6-49e0-900e-ba7e1998b9ed" />

Principal component analysis (PCA) was used to visualize similarities and differences in overall gene expression among the six biological samples. PC1 accounted for 88% of the variance, while PC2 accounted for 9% of the variance. Along PC1, one biological replicate from each treatment condition was separated from the other two replicates of the same condition. However, along PC2, the samples clearly separated according to their treatment conditions, with the THi+ samples having positive PC2 values and the Thi- samples having negative PC2 values. This suggests that while thiamine availability contributes to differences in gene expression between the samples, it does not account for the largest source of variation in the dataset. Other factors, like differences in library preparation, may have contributed to the variation observed along PC1. 

### Volcano Plot
<img width="426" height="316" alt="Screenshot 2026-12-05 at 4 41 30 PM" src="https://github.com/user-attachments/assets/9a5dddb1-b4e2-411a-9900-1a85870b6e52" />

The volcano plot was used to visualize the magnitude and statistical significance of changes in gene expression between the two treatment conditions across 6070 genes. The x-axis represents the log2 fold change and the y-axis represents the negative log10 of the adjusted p-value. Genes that met both the fold-change and adjusted p-value criteria were marked in red, genes that met only the fold-change criterion were marked in green, and genes that met neither criterion were marked in gray.

The volcano plot was asymmetrical, with all genes that met both significance criteria exhibiting positive log2 fold changes. This indicates that these genes were upregulated under thiamine-absent conditions. Furthermore, several of these genes exhibited particularly large log2 fold changes and very low adjusted p-values. These results suggest that the transcriptional response of *C. albicans* to the absence of thiamine primarily involves the upregulation of specific genes. 

### Differentially Expressed Genes
With the DESeq2 analysis, I got a table containing the significantly differentially expressed genes, which can be found [here](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/71b58ef613f1a5e0526ec4bd555196d1ba88dcf7/Files/signif_TH-vTH%2B_wnames.csv).

I added additional annotation information using the GTF annotation file to find the corresponding NCBI Gene IDs and gene sames. I used the following command to get the relevant annotation information: 
grep -wFf significant_gene_annot_info GCF_000182965.3_ASM18296v3_genomic.gtf|grep "protein_coding"|cut -f9|cut -d ";" -f1,3,5|more

I combined the annotation information from the GTF file with the results from the DESeq2 to get this table:
<img width="589" height="112" alt="Screenshot 2026-12-06 at 5 07 45 PM" src="https://github.com/user-attachments/assets/9d484f87-a08c-4f77-9c83-6dc06ed09493" />

THI4 and THI13 exhibited the largest positive log2 fold changes, indicating that these genes were particularly responsive to the absence of thiamine. 

## Gene Ontology (GO) Enrichment Analysis
GO Enrichment analysis was performed using PANTHER to identify biological processes that were overrepresented among the significantly upregulated genes in *C. albicans* grown under thiamine-absent conditions. 

The purpose of this analysis was to determine whether more differentially expressed genes were associated with particular biological processes than would be expected by chance based on the frequency of these biological processes in the reference gene set.

The NCBI Gene IDs obtained from the GTF annotation file were used as input for the analysis. I focused on the Biological Process ontology to investigate the cellular processes associated with the significantly upregulated genes.

### PANTHER Settings
<img width="213" height="180" alt="Screenshot 2026-12-06 at 6 41 26 PM" src="https://github.com/user-attachments/assets/7312e124-e76e-46be-ba1c-ead9d1e45fc2" />

### Results and Local Interpretation
The GO enrichment analysis identified 26 significantly overrepresented biological processes (FDR < 0.05). 

<img width="383" height="300" alt="Screenshot 2026-12-06 at 6 32 09 PM" src="https://github.com/user-attachments/assets/07adf541-550e-4c3c-ac7d-8a964beefb3a" />

Several of the most highly enriched biological processes were associated with thiamine biosynthesis and metabolism. In particular, 5 of the 6 genes associated with thiamine metabolism and all 4 genes associated with thiamine biosynthesis in the reference were present among the significantly upregulated genes. Furthermore, 4 of the 5 genes associated with thiamine-containing compound biosynthetic process and 2 of the 3 genes associated with thiamine diphosphate biosynthetic process were present among the significantly upregulated genes. These four processes exhibited a fold enrichment greater than 100, indicating that substantially more genes associated with these processes were observed than would be expected by chance. 

Other significantly overrepresented biological processes included vitamin biosynthesis, pyrimidine-containing compound biosynthesis, sulfur compound biosynthesis, and vitamin B6 biosynthesis. 

The GO enrichment results indicate that the significantly upregulated genes were not randomly distributed across biological processes but were particularly associated with thiamine biosynthesis and related metabolic processes. 

## Summary Table (with Biological Functions)
To further find the biological significance of the differentially expressed genes, I used the NCBI Gene database to look up the biological functions of the individual genes using their NCBI Gene IDs.

I added this information as an additional column in the summary table generated from the DeSeq2 results and GTF annotation file.

The full summary table can be found [here](https://github.com/lindsey-lim/Bioinformatics_RNAseq/blob/3d8f86eb0b87c7b37a5d891d5c64b27238bdfc55/Files/Summary%20Table.csv).

## Biological Significance
Based on the differential gene expression and GO enrichment analyses, *C. albicans* appears to respond to the absence of thiamine in its environment by upregulating genes involved in thiamine biosynthesis and metabolism. In particular, THI4 had a log2 fold change of 11.58 and THI13 had a log2 fold change of 9.31, which made them the two most highly upregulated genes. THI4 is involved in the biosynthesis of the thiazole and THI13 is involved in the biosynthesis of pyrimidine, which are subsequent steps of thiamine biosynthesis. Furthermore, THI20, which is involved in the biosynthesis of phosphorylation of thiamine biosynthetic intermediates, and THI6, which is involved in combining the thiazole and pyrimidine components to form thiamine phosphate, were also upregulated, having a log2 fold change of 4.45 and 4.69 respectively. This is consistent with the GO enrichment analysis, where thiamine biosynthetic and metabolic processes exhibited fold enrichments greater than 100. Other significantly enriched biological processes included sulfur compound biosynthesis, pyrimidine-containing compound biosynthesis, and vitamin B6 biosynthesis. The upregulation of SNZ1 and SNO1, which are involved in vitamin B6 biosynthesis, is particularly interesting because vitamin B6 metabolism is also associated with fungal thiamine biosynthesis. These results suggest that *C. albicans* may compensate for the lack of thiamine in its environment by increasing its own production of thiamine. 

Thiamine is important for cellular metabolism because its active form, thiamine diphosphate, serves as a cofactor for several enzymes involved in carbohydrate and energy metabolism. The ability of *C. albicans* to synthesize its own thiamine may allow it to maintain essential metabolic processes and survive in nutrient-limited environments. This may have implications for its ability to survive and cause infection within the human host. Since humans cannot synthesize their own thiamine and instead obtain it through their diet, enzymes involved in fungal thiamine biosynthesis could potentially be investigated as targets for antifungal treatments. Further studies could investigate whether inhibiting or knocking out genes such as THI4 or THI13 affects the growth, survival, and pathogenicity of *C. albicans* under thiamine-limited conditions. 
