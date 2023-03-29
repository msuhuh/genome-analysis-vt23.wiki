## Aim of the Project
The aim of this project is to study the Leptospirillum ferriphilum and analyze the whole genome sequencing data of the bacteria to gain insights into how it adapts in different environments with its genetic material. Simply put, what are the genes involved in Leptospirillum ferriphilum's acidophilic, mineral-oxidizing lifestyle?

## Type of Analysis (in chronological order)

#### 1. Quality Control, Reads Preprocessing, Genome assembly
The software that will be used for the genome assembly will be Canu since we're working with PacBio sequences. Since the software covers quality control and preprocessing of the reads there won't be any other softwares used fo these steps. Canu will be used for all these three steps. 

#### 2. Assembly evaluation
After the genome has been assembled it needs to be quality assesed, which will be done with the software Quast. 

#### 3. Assembly annotation
Prokka will then be used to annotate the structure and function of the genetic material. 

#### 4. Synteny comparison
After the annotation there will be a comparison with a closely related genome with perhaps blastn to study the synteny. 

#### 5. Mapping and Gene Expression Analysis
The final part in this project will be to to map the RNA-seq to the now annotated genome with the BWA software, and then analyse the gene expression with Htseq which will count the ammount of reads that map to each gene. 


## Time Plan
The deadline of this project is the 17th of May. Therefore, the timeplan will be divided into weeks.

#### Week 1 (27-31 of March)
The plan is to do the quality control, preprocessing, and the assembly with Canu the first week. In the student manual it says it will take around 11,5 hrs to run Canu.

#### Week 2 (3-7 of April, "easter break")
There is supposed to be a scheduled easter break this week but if the work from week 1 isn't done yet the plan is to finish it this week. 

#### Week 3 (10-14 of April)
The assembly evalution with Quast will be done here since it shoudl take eless than 15 minutes according to the manual. It could be interesting to check MUMmerplot as well to evaluate the assembly since this software only should take less than 5 minutes and will give more input to the evaluation. After the evaluation the annotation will also be done in this week since this process also takes just a few minutes. If everything goes as planned then the BWA software for mapping will be run as well since this process takes around 5 hrs. It would be optimal to do it this week since the next week also has another long analysis step (differential expression with Htseq).


#### Week 4 (17-21 of April)
In this week the plan is to run the differential expression with Htseq  which will take arounf 8 hrs. If everything goes as planned all runs should be done by this. This might be to optimistic, but this is the preliminary goal. 

#### Week 5, 6, 7, 8 (24 of April to 17 of May)
Here the data analysis together with the development of the wiki page for the results and dicussion will be made. Everything in the project should be done by the 17th of May. 


## Types of data in this project
I'm a bit unsure about the amount of data that will be used in this project and will hence document it for presentation through the working process. 


## Data Organization
The data will be organized following the guidelines which have been given through the lectures. My data will be in excel with csv format. I will not use spaces, and instead "-" to name my files. It's important to have one sample per row and variables in the columns in my data. Also, it's of great importance to separate my the code and data into different repositories and use compressed data files so I can store them in the home page. 




