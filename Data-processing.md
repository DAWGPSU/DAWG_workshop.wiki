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