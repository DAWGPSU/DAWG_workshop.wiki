# Taxonomy alignment

![image](https://user-images.githubusercontent.com/126822453/224412074-57b8f510-9c95-41d8-a3b5-1f368e3a01cd.jpeg)

Many bioinformatics tools have been developed to classify the taxonomic profile of metagenomic data. Each tool uses different approaches and databases. Thus, it is important to choose the right tools based on the sample type (i.e., some tools were designed only for human metagenomics samples). A few benchmarking papers can be referenced and help you decide which tool would be best for your interest. Here, we are comparing multiple tools regarding their usage and results. Note that we are not recommending certain tools superior to others. 

Resrouces: 

https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1646-y

https://www.sciencedirect.com/science/article/pii/S0092867419307755

https://www.nature.com/articles/nmeth.4458

# MALT 

# Kraken2 (and Bracken)

[Kraken 2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1891-0) is the newest version of Kraken, a taxonomic classification system using exact k-mer matches to achieve high accuracy and fast classification speeds. This classifier matches each k-mer within a query sequence to the lowest common ancestor (LCA) of all genomes containing the given k-mer. The k-mer assignments inform the classification algorithm.

[Bracken](https://peerj.com/articles/cs-104/) (Bayesian Reestimation of Abundance with KrakEN) is a highly accurate statistical method that computes the abundance of species in DNA sequences from a metagenomics sample. Braken uses the taxonomy labels assigned by Kraken, a highly accurate metagenomics classification algorithm, to estimate the number of reads originating from each species present in a sample. Kraken classifies reads to the best matching location in the taxonomic tree, but does not estimate abundances of species. We use the Kraken database itself to derive probabilities that describe how much sequence from each genome is identical to other genomes in the database, and combine this information with the assignments for a particular sample to estimate abundance at the species level, the genus level, or above. Combined with the Kraken classifier, Bracken produces accurate species- and genus-level abundance estimates even when a sample contains two or more near-identical species.

![image](https://user-images.githubusercontent.com/126822453/224414518-95ed53a1-5d3f-4c26-949f-a1dfa541f54b.png)


**NOTE: This tutorial actively mirrored their official [published protocol](https://www.nature.com/articles/s41596-022-00738-y)**

<img width="612" alt="image" src="https://user-images.githubusercontent.com/126822453/224414630-3430b44d-4cd1-46bb-aff2-2bdd0b2c64a6.png">

**Installation**
```
mamba install -c bioconda kraken2
mamba install -c bioconda bracken
```

**Database**

One of the disadvantage of using Kraken2 is their huge size of database. They also allow to use custom database which could be smaller (but not complete), or also provide pre-built database. Several prebuilt Kraken 2 databases are available at https://benlangmead.github.io/aws-indexes/k2. The most commonly used database is the standard Kraken 2 database (which includes RefSeq archaea, bacteria, viruses, plasmid complete genomes, UniVec Core and the most recent human reference genome, GRCh38).

Use pre-build database (recommended)

1. Go to https://benlangmead.github.io/aws-indexes/k2
2. Right click on database you desired (HTTPS URL), click "Copy link"

<img width="612" alt="image" src="https://user-images.githubusercontent.com/126822453/224418603-064355be-6cb6-460a-8a54-d2732153ff72.png">

3. Download database using wget in your command line and unzip

```
mkdir kraken2_database # Create folders for database
cd kraken2_database # change directory to kraken2_database
wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20221209.tar.gz # Download standard database
tar -xzvf k2_standard_20221209.tar.gz # Decompress your database
```

If you want to build a standard/custom database (Refseq complete genome database), you can create Kraken2 database
```
kraken2-build --standard --db <desired db name>
```

OR if you want to build one or more reference libraries 
```
kraken2-build --download-taxonomy --db <desired db name>
kraken2-build --download-library bacteria --db <desired db name>
```

**Classification**

Run Kraken2 to classify all reads in each sample
```
kraken2 --db kraken2_database <sample_pair1.fastq file> <sample_pair2.fastq.file> 
        --output <FILENAME> --paired --classified-out <FILENAME_CLASSIFIED> --threads 20

--output : output file name as FILENAME
--paired : input files have paired-end reads
--classified-out : print classified sequences to FILENAME_CLASSIFIED
```

You will get two ouput files from Kraken2 
```
.kraken2 # a standard Kraken2 output
.k2report # a Kraken2 report file
```

**Bracken**

run bracken for abundance estimation of microbiome samples
```
bracken -d kraken2_database -i <.k2report file from the previous step> -r <read_length>
        -l <taxonomic_level> -o BRACKEN_OUTPUT -t NUM_THREADS

-d: name of database
-i: input kraken2 report file
-r: read length (i.e., 150 or 250)
-l: taxonomic level [Default = 'S', Options = 'D','P','C','O','F','G','S']
-o: Bracken_output prefix
-t: number of threads
```

**Results report**

TBD

**Create biom file from multiple Kraken2/Bracken reports**

```
mamba install -c bioconda kraken-biom ## Install kraken-biom
kraken-biom S1.report S2.report S3.report --max P --min S ## change the max and min taxonomic level as phylum(P) and species(S)
```

# mOTU

mOTU


# MetaPhlAn

...