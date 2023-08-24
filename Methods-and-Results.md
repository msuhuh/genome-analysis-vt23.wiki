In the paper by Christel et al.; Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum, which can be found [here](https://journals.asm.org/doi/10.1128/AEM.02091-17), the researchers performed whole genome sequencing using two PacBio SMRT cells to get short reads of the DNA strain of Leptospirillum ferriphilum. 

# Genome Assembly

## Canu

#### Method
In this project, the following was made to assemble the genome:
De novo assembly was done with the software Canu since the DNA was sequenced using PacBio. Usually quality control and preprocessing of the reads would have to be made but since Canu covers this there was no need to do it before using the software. In the following command one can see the Canu pipeline that was used: 

`canu -d $out_folder -p assembly_canu genomeSize=2.58m useGrid=false maxThreads=4 -raw -pacbio $in_file`

where `-d` is the directory where the output will be sent to, `-p` is the prefix that the outputs will have, `genomeSize` is the estimated genome size of 2.58 million bp (as mentioned in the paper), `useGrid=false` is an instruction that tells Canu not to distribute the computational workload across multiple computing nodes, `maxThreads=4` tells Canu to use a maximum of four CPU cores, `-raw` tells Canu that the input files are raw reads, and `-pacbio` tells Canu that the reads are from PacBio. 

#### Results
The assembly produced two different contigs:

| Contigs | Amount of reads | Length (bp) |
|----------|----------|----------|
|   tig00000001   |   3749 |   2565741 |
|   tig00000002 |   16 |   48674 |

As can be seen in the table above, tig00000001 seems to contain the genome since 
the size is very similar to the genome in the paper which is 2.58 million bp.

# Assembly Evaluation

An assembly evaluation is needed to assess the quality of it.

## Quast

#### Method
The software QUAST was used to generate a summary report of different metrics, plots of Nx, NGx, Cumulative length, GC content,
Misassemblies, among others. Below is the command that was used to run QUAST:

`quast.py $in_file -o $out_folder -r $ref_file`

where `in_file` is the genome assembly produced from Canu, `-o` is the output directory and `-r`is the reference genome from the paper. 

#### Results

The following table below is a summary from QUAST's output. The full report can be found [here](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/02_assembly_evaluation/report.pdf). 

| Genome statistics| assembly_canu.contigs |
|----------|----------|
|   Genome fraction (%)|   97.567|   
|   Duplication ratio |   1.007 |
|   Largest alignment | 1797172 |   
|   Total aligned length | 2565741 |
|   NGA50 | 1797172 |   
|   LGA50 | 1 |

| Misassemblies| assembly_canu.contigs |
|----------|----------|
|   # misassemblies | 1 |   
|   Misassembled contigs length | 2565741 |

| Mismatches | assembly_canu.contigs |
|----------|----------|
|   # mismatches per 100 kbp | 0.12|   
|   # indels per 100 kbp | 10.84 |
|   # N's per 100 kbp | 0 |   

| Statistics without reference| assembly_canu.contigs |
|----------|----------|
|   # contigs | 2 |
|   Largest contig | 2565741 |   
|   Total length | 2614415 |
|   Total length (>= 1000 bp) | 2614415 |
|   Total length (>= 10000 bp) | 2614415 |   
|   Total length (>= 50000 bp) | 2565741|

This quast report confirms the quality of the assembly; The contigs cover almost all the reference genome since the genome fraction value is very high and the duplication ratio is close to 1, and they do not overlap that much. One can also see that there is one missassembly and several indels. 

In the figure below one can see the GC content of the assembly and the reference genome:
![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/02_assembly_evaluation/gc%20content%20evaluation.png)
where the black line is the reference genome and the red line the assembly from Canu. 

One can observe that the GC content for the two genomes are similar, which is around 55%. This should be right since both assemblies have been put together by the same reads. If the reads were different the content would probably differ more in percentage. 

# Assembly Annotation

After the assembly evaluation a structural annotation was conducted in order to locate the genes in the genome and get their functional annotation. 
## Prokka
 
#### Method
By using the software Prokka it enabled the finding of which genes were responsible for L. ferriphilum's characteristic metabolism. The command below shows the Prokka pipeline that was used:

`prokka --prefix $out_file --outdir $out_folder --force --cpus 2 $in_file`

where `--prefix` is the prefix that the output will get, `--outdir` is the directory where the output will be sent to, `--force` is used to forcefully overwrite existing output files if they already exist., `--cpus` is the amount of CPU's that will be used, and `$in_file` is the assembly from Canu. 

#### Results

In the following table below, a summary of the annotation can be found. It compares the results from Prokka to the ones from the paper:

  | Project | Paper
-- | -- | --
Total nº of genes | 2660  | 2541
CDS | 2605 | 2486
rRNA | 6 | 6
tRNA | 48 | 48
tmRNA | 1 | 1


# Synteny Comparison

A synteny comparison was conducted in order to observe the conservation of homologs. 

## BLASTN and ACT

#### Method 
The same species, but a different strain, was used for the comparison. The Ml-04 strain of L. ferriphilum strain was used in the paper and it was completely assembled and available on NCBI, hence this strain was chosen. The comparison was done by running this BLASTN pipeline:

`blastn -query $canu_in_file -subject $ref_in_file -outfmt 6 -out $out_folder/blastn_comparison.txt`

where `-query` is the query genome which in this case is the Canu assembly, `-subject` is the subject genome which in this case is the Ml-04 strain assembly, `-outfmt` is the type of format the comparison file should be in, where 6 is tabulated, and `-out` is the path and prefix for the output. 

#### Results

In the figure below one can observe the ACT visualizaion between the assembly from Canu and the ML-04 strain of L. ferriphilum.

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/05_synteny_comparison/act.png)

As can be observed, there is a high level of similarity between the two strains. The red shows homology, the blue is one inversion and there seems to be som indels which are characteristaclly shown by the white blank V-spaces. Overall there is a generally high level of conservation. 


# Preprocessing of RNA reads

The researchers cultured Leptosperillum ferriphilum in two ways. One was in a chemostat with ferrous iron (Fe2+) and the the other was in a bioleaching culture with chalcopyrite (CuFeS2). Then they obtained the transcriptome from three chemostat (continuous) cultures and two leaching (mineral) cultures in order to get RNA reads. The sequencing was done using IlluminaHiSeq2500 which gave paired-end reads. 

For this project, in order to perform differential expression analysis the data of the RNA reads were preprocessed by running quality checks, trimming, and then running quality checks again in order to compare the quality of the reads before and after trimming. 

## FastQC and Trimmomatic

#### Method 

The quality checks were run using the software FastQC and then summarized with the software MultiqC, and the trimming was done using Trimmomatic. The following pipeline was used for FastQC: 

    for file in "$in_folder"/*.fastq.gz; do
      fastqc -t 4 -o "$out_folder" "$file"
    done

where `-t` is the number of threads and `-o` the output directory. 

With the output from FastQC a summary was obtained by running MultiQC. After running the quality check trimming was conducted following this pipeline:

    for prefix in "${file_prefixes[@]}"; do
      r1="${in_folder}/${prefix}_1.fastq.gz"
      r2="${in_folder}/${prefix}_2.fastq.gz"

      trimmomatic PE -threads 4 \
        "$r1" "$r2" "$out_folder/trimmed_${prefix}_1.fastq.gz" "$out_folder/unpaired_${prefix}_1.fastq.gz" \
        "$out_folder/trimmed_${prefix}_2.fastq.gz" "$out_folder/unpaired_${prefix}_2.fastq.gz" \
        ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
        LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
    done

#### Results

In the table below one can find general statisics of the quality of the raw RNA reads from the MultiQC report. 

| Sample Name| % Dups | % GC |
|----------|----------| ----------|
|   ERR2036629_1 | 96.3% | 56% |
|   ERR2036629_2 | 95.8% | 56% |
|   ERR2036630_1 | 96.8% | 56% |
|   ERR2036630_2 | 96.1% | 56% |
|   ERR2036631_1 | 82.5% | 52% |
|   ERR2036631_2 | 81.7% | 52% |
|   ERR2036632_1 | 87.9% | 52% |
|   ERR2036632_2 | 87.3% | 51% |
|   ERR2036633_1 | 96.7% | 56% |
|   ERR2036633_2 | 96.1% | 56% |

As can be seen there are two different groups, where the ERR2036629, ERR2036630 and ERR2036633 runs show similar GC and duplicate conent while ERR2036631 and ERR2036632 show similar content. The interesting part here is the GC content, where the first group has it at around 56% GC and the latter around 52% GC. This could indicate that different genes are being expressed because the transcriptomes differ in GC content. Implementing this indication together with the fact that three transcriptomes come from continuous culture, one can conclude that ERR2036629, ERR2036630 and ERR2036633 are from the contunous cultures and ERR2036631 and ERR2036632 are from the mineral culture. 

As for the quality of the reads, which are shown in the figure below, one can see that the average quality per position has low Phred score in the beginning and the end of the reads. 

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/04_RNA_preprocessing/multiqc_raw/fastqc_per_base_sequence_quality_plot.png)

After trimming the reads the average quality per position is in an acceptable Phred score, as can be seen in the figure below.

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/04_RNA_preprocessing/multiqc_trim/fastqc_per_base_sequence_quality_plot.png)


# Mapping reads to assembly

After the RNA reads were trimmed they were mapped back to the assembled genome. 

## BWA and Samtools

#### Method
The mapping was done by using BWA. The assembled genome from Canu was mapped together with the paired reads by trimmomatic by using this command:

    bwa index $ref_canu -p lferr

    # RUN BWA MEM for each pair of paired-end reads
    # Then pipe them to samtools to create bam files and sort them
    for i in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633 ERR2117288 ERR2117289 ERR2117290 ERR2117291 ERR2117292
    do
    bwa mem -t 4 lferr $in_data${i}_P1.trim.fastq.gz $in_data${i}_P2.trim.fastq.gz | samtools view -S -b | samtools sort -o ${i}.sorted.bam
    done

`$ref_canu` is the assembled genome from canu, and `-p` is the index file name, `-t` is the number of threads and `-S` and `-b` indicate that the inputs are sam files and the output will be in bam format. With the `-o` flag the output is sorted in genome order by sort. 


# Counting reads

Counting how many reads that mapped to each annotated feature comes in after the mapping. 

## HTSeq

#### Method

The software HTSeq was used because this step is a computationally heavy job, something UPPMAX could handle due to the module being installed there. 
Instead of using the standard assembly file like in the mapping procedure the annotated .gff file along with the created bam files were used. The following pipeline was used:

    for i in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633
    do
    htseq-count -f bam -r pos -s reverse -t CDS -i ID $in_folder${i}.sorted.bam $annotation_file > $out_folder${i}.txt
    done

where `-f` tells which format the input data is in, `-r pos` tells the software that the inout data was sorted in position order from the genome, `-s reverse` because the way the data was generated, `-t` is the type of features that will be counted, `i` tells which column should be used as feauture ID. 


# Differential expression analysis

The final step is the differential expression analysis which is based around the number of reads that were mapped to the different genomic features. 

## DESeq2

#### Method

The differential expression analysis was conducted with the R package DESeq2 . To use it the output from HTSeq needs to be formatted so the loci act as row names and the counts from each experiment as columns. The code for this procedure, along with the whole differenial expression pipeline, may be found [here](https://github.com/msuhuh/genome-analysis-vt23/blob/main/code/08_defseq2_diff_exp.R). 

After this, combined with using the [metadata](https://github.com/msuhuh/genome-analysis-vt23/blob/main/data/RNA_types_of_culture.txt) to know which type of cultures there are, the differential expression analysis was performed. Different plots were drawn with the results. 


#### Results

The figure below shows the result of the DESeq analysis.

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/08_differential_expression/DESeq_analysis.png)

where the x-axis shows the mean number of reads that were mapped to their corresponding feature and the y-axis shows the log2 fold change on the form log2(mineral/continuous). This means that the positve side of the y-axis indicates a feature which is being more expressed in the mineral culture and the negative side features being more expressed in the continuous culture.

The p-value was set to 0.01 and the blue spots represent a p-value less than 0.01 meanwhile the grey points show higher than 0.01, which means that the blue spots are the genes showing statisically significant features. As can be seen in the figure there is a difference between the amount of expressed genes in the different cultures. This means one can conlcude that Leptosperillum ferriphilum is reacting to its environment. With no further information regarding the functional categories from the paper (since the supplemental data attachments were not working) it is hard to identify which these genes are and what feature they have. Also, with no reference data, the cultures are being compared to themselves and therefore one cannot conclude if the continuous culture has decreased its expressen of certain genes or if the mineral culture has increased its expression. The one thing one can conclude though, is that their is a difference in how the two types of cultures are being expressed and that these results are statistically significant. 


In the figure below one may find a PCA plot of the different samples. 

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/08_differential_expression/PCAplot.png)

where the axes represent the variance in the difference of the expressions in all the genes together. 

As can be seen there are two clusters containing the different types of cultures, where the mineral cultures are the blue dots to the right and the continuous cultures are the red dots to the left. The PC2 axis shows that the samples from same culture types are quite separeted, but since it only expresses a variance of 9% and the PC1 axis expresses 87% the plot indicates that there is indeed a difference the gene expression in the different types cultures. 

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/08_differential_expression/Volcanoplot.png)

The Volcano plot above visualizes the p-value and fold change of the genes between the different types of cultures. With a p-value set at 0.01, the genes with results lower than 0.01 would indicate that the change in the number of expressed genes would be due to a biological difference instead of chance. As for the fold change, it measures the extent of this said difference. So this means that if the fold change is high then it is less likely that the change happened by chance. 

One can see that even though the p-value was at 0.01, which is very low, there were still a lot of genes that showed statistical significance (change didn't happen by chance). There are also more genes on the left side cluster, where the fold change has negative value. This indicates that a lot of the genes have higher expression in the mineral cultures. 

In the figure below one can find the statistics of upregulated and downregulated genes in the mineral culture compared to the continuous culture,

![](https://github.com/msuhuh/genome-analysis-vt23/blob/main/analyses/08_differential_expression/up_down_regulation.png)


# Overall conclusion

The pipeline works as the annotated de novo genome of Leptospirillum ferriphillum that was created in this project shows similar values in the quality metrics as in the paper. A synteny comparison was conducted between the assebled genome created in this project and the reference genome used in the paper, and the results showed a high level of similarity. As for the RNA reads, they were quality checked and trimmed, then mapped to the assembled genome and each step showed positive results. The following differential analysis proved that the two different types of culture, continuous vs. mineral, had statisical significance in their different gene expression. 


