# Quality control

After you receive your sequence files from the sequencer, you first need to check the quality of your data. Then, you need to remove non-biological sequences from your file (i.e., Illumina adapter, index sequences, etc.)

## Quality check

### fastqc

Fastqc is a quality control tool for high throughput sequence data. It provides a simple way to do quality checks on your raw sequence files before and after adapter removal. Fastqc provides an HTML report to visualize your data's quality. 

1. Installation ([fastqc](https://anaconda.org/bioconda/fastqc))
```
mamba install -c bioconda fastqc
```

2. Running fastqc using the command line
```
fastqc <your fastq file> -o <output directory>
```

3. Check your results
You can check the .html file (fastqc report)

<img width="562" alt="image" src="https://user-images.githubusercontent.com/126822453/224386472-809db0b8-09c4-4dd8-ba7d-ab193cade698.png">

Basic statistics show an overall explanation of your file, such as file type, the total number of sequences, sequence length, and %GC.

<img width="613" alt="image" src="https://user-images.githubusercontent.com/126822453/224386683-ffca6637-ee43-4092-887f-4362811e0640.png">

Per base sequence quality is important to check quality scores over each position of your sequences. Illumina sequences tend to acquire lower-quality bases further from the beginning.

<img width="612" alt="image" src="https://user-images.githubusercontent.com/126822453/224387134-7c7bef64-b5d6-471b-95b0-43dc6dcf437f.png">

Adapter content indicates known adapter sequences in your data. 


## Adapter removal

AdapterRemoval removes adapter seqeunces from FASTQ files while also trim low quality bases. This program can process both single end and paired end data. It can also be used to merge overlapping paired-ended reads into (longer) consensus sequences. Furthermore, AdapterRemoval can generate a consensus adapter sequence for paired-ended reads. The program can also demultiplex data. 

In short, AdapterRemoval is a comprehensive tool that exhibits good performance in terms of sensitivity and specificity. 

To run AdapterRemoval on a single sample 
```  
AdapterRemoval --file1 P1_PortugeseKing.pair1_100k.fastq --file2 P1_PortugeseKing.pair2_100k.fastq --trimns \
--trimqualities --minquality 20 --collapse --minlength 25 \
--output1 P1_PortugeseKing_trimmed_R1.fastq --output2 P1_PortugeseKing_trimmed_R2.fastq \
--outputcollapsed P1_PortugeseKing_trimmed_merged.fastq --settings P1_PortugeseKing_AdapterRemoval.txt;done;

AdapterRemoval --file1 P2_PortugeseKing.pair1_100k.fastq --file2 P2_PortugeseKing.pair2_100k.fastq --trimns \
--trimqualities --minquality 20 --collapse --minlength 25 \
--output1 P2_PortugeseKing_trimmed_R1.fastq --output2 P2_PortugeseKing_trimmed_R2.fastq \
--outputcollapsed P2_PortugeseKing_trimmed_merged.fastq --settings P2_PortugeseKing_AdapterRemoval.txt;done;
```

To run AdapterRemoval in a loop  

```
arr=(
"P1_PortugeseKing"
"P2_PortugeseKing")

for i in "${arr[@]}";
 do
        echo "$i"
AdapterRemoval --file1 "$i".pair1_100k.fastq --file2 "$i".pair2_100k.fastq --trimns \
--trimqualities --minquality 20 --collapse --minlength 25 \
--output1 "$i"_trimmed_R1.fastq --output2 "$i"_trimmed_R2.fastq \
--outputcollapsed "$i"_trimmed_merged.fastq --settings "$i"_AdapterRemoval.txt;done;
```

Run AdapterRemoval in a pbs script

First, create a text document and give it a .pbs extension
```
nano adapterremoval.pbs
```
Next, paste the following code into the document. Note: your -A option will be diffierent. The lsw132_d_g_sc_default is an allocation that is specific to my lab's group. You will have to change this in order for the code to work. I also created a conda environment for AdapterRemoval to run. You will also need to change the path for where you want the script to be ran. 
```
#!/bin/bash
#PBS -l nodes=1:ppn=4
#PBS -l walltime=10:00:00
#PBS -l pmem=60gb
#PBS -A lsw132_d_g_sc_default

# AdapterRemoval on NextSeq data

set -uex

#activating AdapterRemoval enviornment
module load anaconda3

source activate AdapterRemoval

# you will need to uncomment and change $PATH to match your path where you store your files 
#cd $PATH

arr=(
"P10_PortugeseKing"
"P11_EBC1_PortugeseKing"
"P12_EBC2_PortugeseKing"
"P1_PortugeseKing"
"P2_PortugeseKing"
"P3_PortugeseKing"
"P4_PortugeseKing"
"P6_PortugeseKing"
"P7_PortugeseKing"
"P8_PortugeseKing"
"P9_PortugeseKing")

## This script uses a for loop to run the pipeline on each sample in the working directory
for i in "${arr[@]}";
 do
        echo "$i"
AdapterRemoval --file1 "$i".pair1.fastq --file2 "$i".pair2.fastq --trimns \
--trimqualities --minquality 20 --collapse --minlength 25 \
--output1 "$i"_trimmed_R1.fastq --output2 "$i"_trimmed_R2.fastq \
--outputcollapsed "$i"_trimmed_merged.fastq --settings "$i"_AdapterRemoval.txt;done
```
Once you are happy with the script, you need to save and close out. 
To run a pbs script, use the following code: 
```
qsub -A lsw132_d_g_sc_default adapterremoval.pbs
```

Once the script is submitted, you can then check whether the script is being runned. 
```
qstat -n1tu svw5689
```
You will need to change the Penn State Access ID (i.e. svw5689) to match yours. This will show you something like this: 
```
                                                                                  Req'd       Req'd       Elap
Job ID                  Username    Queue    Jobname          SessID  NDS   TSK   Memory      Time    S   Time
----------------------- ----------- -------- ---------------- ------ ----- ------ --------- --------- - ---------
41967608.torque01.util  svw5689     batch    adapterremoval    --      1      4      60gb  10:00:00 Q 
```
If the letter under is a Q, it means that your script is being queued. If it is a R, the script is being ran. If it is a C, it means that the script was cancelled and there were an error.

Once the adapters for all your samples have been removed, you are now read to perform taxonomic alignment and other downstream analyses (e.g., phylogenomics). 
