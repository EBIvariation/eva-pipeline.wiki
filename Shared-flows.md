This section illustrates sequences of steps that are shared by multiple jobs.

The following flows are currently defined:

* Generate VEP annotation
* Calculate population statistics

Please note this section is a work in progress and more details about the structure of each flow will be added in the future.

## Generate VEP annotation
Variant annotations are generated using [Ensembl VEP](http://www.ensembl.org/info/docs/tools/vep/index.html), a binary completely independent from the EVA pipeline. In fact, one could annotate each study with a different version of VEP.

In order to annotate variants that have been previously loaded, the database is traversed, looking for those lacking an annotation. The output of this is a tab-separated file following the format described [here](http://www.ensembl.org/info/docs/tools/vep/vep_formats.html#default).

In addition to this tab-separated file, the following are also necessary to run VEP:
* A FASTA file containing the sequence matched by the VCF
* A VEP cache containing transcripts location, regulatory regions, SIFT/Polyphen scores, etc.

FASTA files and VEP caches ready to be used together can be found in the Ensembl FTP, [here](ftp://ftp.ensembl.org/pub/release-87/fasta/) and [here](ftp://ftp.ensembl.org/pub/release-87/variation/VEP/).

VEP creates a plain text file with the annotations, which is then read and loaded into the database along with the variants.

<a href="images/annotation_flow.png">[[images/annotation_flow.png|alt=Annotation flow]]</a>
(Click on the diagram for fullscreen view)

## Calculate population statistics

The process for calculating statistics starts selecting a study and an analysis, and then the list of relevant variants are queried. For each variant, genotypes and frequencies are accumulated. Also general variant counts are accumulated. These accumulations are stored in local files, and in a subsequent step, the files are loaded into the MongoDB collections.

<a href="images/stats_flow.png">[[images/annotation_flow.png|alt=Annotation flow]]</a>
(Click on the diagram for fullscreen view)

At the moment, only basic variant and source (file) statistics are calculated:

### Variant statistics 

Variant statistics aggregate _information across samples about a single variant, coming from a single source_ (where source is typically an analysis, roughly a VCF file). The statistics supported are:
- Minor Allele Frequency (MAF, defined as ["second highest frequency"](https://en.wikipedia.org/wiki/Minor_allele_frequency))
- Which one is the MAF allele
- Mininum Genotype Frequency (MGF, defined as the frequency of the genotype with less appearances) 
- Which one is the MGF genotype
- How many missing alleles there are
- How many missing genotypes there are
- Genotype counts (for each genotype, how many appearances are there)


### Source statistics

Source statistics aggregate _information across variants and samples within a single source_. A variant source is typically an analysis, which is roughly equivalent to a single VCF file. The statistics supported are:
- Number of samples
- Number of variants
- Number of indels
- Average quality of the variants

