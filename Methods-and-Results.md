In the paper by Christel et al.; Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum, which can be found [here](https://journals.asm.org/doi/10.1128/AEM.02091-17), the researchers performed whole genome sequencing using two PabBio SMRT cells to get short reads of the DNA strain of Leptospirillum ferriphilum. 

# Genome Assembly

## Canu

#### Method
In this project, the following was made to assemble the genome:
De novo assembly was done with the software Canu since the DNA was sequenced using PacBio. Usually quality control and preprocessing of the reads would have to be made but since Canu covers this there was no need to do it before using the software. In the following command one can see the Canu pipeline that was used: 

`canu -d $out_folder -p assembly_canu genomeSize=2.58m useGrid=false maxThreads=4 -raw -pacbio $in_file`

where `-d` is the directory where the output will be sent to, `-p` is the prefix that the outouts will have, `genomeSize` is the estimated genome size of 2.58 million bp (as mentioned in the paper), `useGrid=fale` is an instruction that tells Canu not to distribute the computational workload across multiple computing nodes, `maxThreads=4` tells Canu to use a maximum of four CPU cores, `-raw` tells Canu that the input files are raw reads, and `-pacbio` tells Canu that the reads are from PacBio. 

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
The software QUAST was used to generate a summary report of different metrics, plots of Nx, NGx, Cumulative length, GC content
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


