* Generate random guides matching a set pattern

This tutorial assumes you've followed the quickstart on the main page: [Quickstart](https://github.com/mckennalab/FlashFry), and indexed a real genome you want to work with, like so (for the human genome):

```
java -Xmx6000m -jar FlashFry-assembly-<version_number_here>.jar \
index \
--tmpLocation ./tmp \
--database hg38_database \
--reference ../genome/hg38.fa \
--enzyme spcas9ngg
```

I've recently added the ability to make patterned random guide sequences to FlashFry. This allows targets to be generated using a set pattern, specified by the [FASTA format](https://en.wikipedia.org/wiki/FASTA_format#Sequence_representation). Some examples are below:

*** Generate a known base editing sequence

Our first example will be a set of targets that can be edited by the ABEMAX construct (see the supplemental figure 8 from this paper for the editing window [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6126947/)).