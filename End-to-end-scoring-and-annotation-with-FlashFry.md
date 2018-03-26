## Overview

In this tutorial, we'll walk through the full process of scoring and annotation for a candidate region of the human genome. Many of the steps here take a significantly longer time than the quickstart tutorial, but it allows you to walk through the full FlashFry process on real data. We'll use FlashFry to score the _MYC_ protein coding region, including its up and downstream regions. We'll then annotate this will ChromHMM annotations, and look at the distribution of scores we get back to design a potential knockout. 

First, you'll want to index a copy of the human genome. We'll be working with `hg38.fa`. This takes about an hour and a half on my Google cloud machine. 

```
java -Xmx6000m -jar FlashFry-assembly-1.7.8.jar \
--analysis index \
--tmpLocation ./tmp \
--database hg38_database \
--reference ../genome/hg38.fa \
--enzyme spcas9ngg
```
## Discovering sites in the _MYC_ coding region 
Now we need a region to score. Here I've pulled the 5' UTR, coding, and 3' region of the _MYC_ gene using the [UCSC genome browser](https://genome.ucsc.edu/cgi-bin/hgc?hgsid=661569967_1JaAYrAJBCPz6pMt0PDveP0Irm6y&g=htcDnaNearGene&i=uc022bbe.2&c=chr8&l=127735433&r=127740477&o=knownGene&hgSeq.promoter=on&boolshad.hgSeq.promoter=0&hgSeq.promoterSize=1000&hgSeq.utrExon5=on&boolshad.hgSeq.utrExon5=0&hgSeq.cdsExon=on&boolshad.hgSeq.cdsExon=0&hgSeq.utrExon3=on&boolshad.hgSeq.utrExon3=0&hgSeq.intron=on&boolshad.hgSeq.intron=0&hgSeq.downstream=on&boolshad.hgSeq.downstream=0&hgSeq.downstreamSize=1000&hgSeq.granularity=gene&hgSeq.padding5=0&hgSeq.padding3=0&boolshad.hgSeq.splitCDSUTR=0&hgSeq.casing=exon&boolshad.hgSeq.maskRepeats=0&hgSeq.repMasking=lower&submit=submit) as a fasta file. This would be the same procedure for any other gene of interest. The first FlashFry step is to find sites within this region:

```
java -Xmx4g -jar FlashFry-assembly-1.7.8.jar \
 --analysis discover \
 --database ../hg38_database \
 --fasta myc.fasta \
 --output myc.fasta.sites
```

Here we find 1206 potential Cas9 targets in the approximately 7K _MYC_ sequence, including 1000 bases upstream and downstream of the coding sequence. We next want to score the sites, including annotation with an associated BED file

## Scoring

```
java -Xmx4g -jar FlashFry-assembly-1.7.8.jar \
 --analysis score \
 --input myc.fasta.sites \
 --output myc.fasta.sites.scored \
 --scoringMetrics doench2014ontarget,doench2016cfd,dangerous,hsu2013,minot,bedannotator \
 --database ../hg38_database \
--inputAnnotationBed chromeHMM:wgEncodeAwgSegmentationChromhmmGm12878.bed \
--transformPositions mapping.bed
```
Here we needed to design a mapping file (`mapping.bed`) that tells FlashFry how to map the chromosomes from our FASTA file, hg38_knownGene_uc022bbe.2, to its location within the human genome. For this to work, there has to be a one-to-one mapping of the sequences we scanned to a location in the genome. In our case this is true, and the sequence header from UCSC actually has all of the information we need. Our fasta header is:

```
>hg38_knownGene_uc022bbe.2 range=chr8:127734434-127741477 5'pad=0 3'pad=0 strand=+ repeatMasking=none
```

From which we can make a simple BED file that maps our region to the genome:

```
chr8    127734434       127741477       hg38_knownGene_uc022bbe.2
```
This BED file has the genome location in the standard tab-separated BED format, followed by the first space-separated chromosome name from our FASTA file, in this case, hg38_knownGene_uc022bbe.2. With this file, our targets will all be remapped to their in-genome location. 



