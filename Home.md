Welcome to DAWG wiki.

[The data analysis working group (DAWG)](https://www.huck.psu.edu/institutes-and-centers/microbiome-center/education/clubs) is a group of students, post-docs, staff, and faculty that come together to analyze high-throughput sequencing data. DAWG meets monthly for a 2-hour workshop provided by DAWG directors. 

While our main goal is to provide training to the Microbiome Center members on how to process and analyze sequencing datasets, we aim to:

* Utilize the skills of our Microbiome Center members to help researchers process and analyze sequencing data, culminating in results for a grant application or publication.
* Provide an opportunity for students/post-docs to further develop skills as group leaders of DAWG by creating and delivering their workshop
* Help build collaborations between members of the Microbiome Center and other Penn State researchers who are interested in microbiome research

This Wiki provides multiple resources that are helpful for someone who is starting to work with microbiome datasets. Contents are organized from DAWG's previous workshops prepared by formal and current DAWG directors. I acknowledged everyone for their hard work.  


**TABLE OF CONTENTS**

* [[Home]]
* Basic resources
  * [[Roar configuration]]
     * [Request Roar account](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#1-request-roar-account)
     * [Access to Roar](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#2-access-to-roar)
       * [Set up ssh connection](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#2-1-set-up-ssh-connection)
       * [ACI shell access](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#2-2-aci-shell-access)
       * [Interactive desktop](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#2-3-interactive-desktop)
         * [Launch Rstudio server](https://github.com/DAWGPSU/DAWG_workshop/wiki/Roar-configuration#launch-rstudio-server)
  * [[Basic Unix command]]
  * [[Submitting Job to Roar]]
    * [Using interactive desktop](https://github.com/DAWGPSU/DAWG_workshop/wiki/Submitting-Job-to-Roar#1-using-interactive-desktop)
    * [Using qsub](https://github.com/DAWGPSU/DAWG_workshop/wiki/Submitting-Job-to-Roar#2-using-qsub)
      * [Interacitve mode](https://github.com/DAWGPSU/DAWG_workshop/wiki/Submitting-Job-to-Roar#2-1-interactive-mode)
      * [Script mode](https://github.com/DAWGPSU/DAWG_workshop/wiki/Submitting-Job-to-Roar#2-2-script-mode)
  * [[Data transfer]]
    * [Using scp](https://github.com/DAWGPSU/DAWG_workshop/wiki/Data-transfer#1-using-scp-secure-copy-command)
    * [Using Roar portal](https://github.com/DAWGPSU/DAWG_workshop/wiki/Data-transfer#2-using-roar-portal)
  * [[Conda installation]]
    * [miniconda3 installation](https://github.com/DAWGPSU/DAWG_workshop/wiki/Conda-installation#1-miniconda3-installation)
      * [mamba installation](https://github.com/DAWGPSU/DAWG_workshop/wiki/Conda-installation#1-1-mamba-installation)
      * [Packages installation](https://github.com/DAWGPSU/DAWG_workshop/wiki/Conda-installation#1-2-package-installation)
---------------------------------
* Metagenomics workshop (In progress)
  * [[Metagnomics background]]
  * [[Data processing]]
    * [Quality Check](https://github.com/DAWGPSU/DAWG_workshop/wiki/Data-processing#quality-check)
    * [Adapter Removal](https://github.com/DAWGPSU/DAWG_workshop/wiki/Data-processing#adapter-removal)
  * [[Taxonomy alignment tools]]
    * [MALT](https://github.com/DAWGPSU/DAWG_workshop/wiki/Taxonomy-alignment-tools#malt)
    * [Kraken2 (and Bracken)](https://github.com/DAWGPSU/DAWG_workshop/wiki/Taxonomy-alignment-tools#kraken2-and-bracken)
    * [mOTU](https://github.com/DAWGPSU/DAWG_workshop/wiki/Taxonomy-alignment-tools#motu)
    * [MetaPhlAn](https://github.com/DAWGPSU/DAWG_workshop/wiki/Taxonomy-alignment-tools#metaphlan)

----------------------------------
* Amplicon sequencing workshop
  * [[Data processing (DADA2)]]
  * [[Basic analyses]]
    * [Overall composition](https://github.com/DAWGPSU/DAWG_workshop/wiki/Basic-analyses#overall-composition)
    * [Alpha diversity](https://github.com/DAWGPSU/DAWG_workshop/wiki/Basic-analyses#alpha-diversity)
    * [Beta diversity](https://github.com/DAWGPSU/DAWG_workshop/wiki/Basic-analyses#beta-diversity)
  * [[Advanced analyses]]
    * [Differential abundance test](https://github.com/DAWGPSU/DAWG_workshop/wiki/Advanced-analyses#differential-abundance-test-aldex2)
    * [Network analysis](https://github.com/DAWGPSU/DAWG_workshop/wiki/Advanced-analyses#network-analysis)
    * [Machine learning](https://github.com/DAWGPSU/DAWG_workshop/wiki/Advanced-analyses#machine-learning)