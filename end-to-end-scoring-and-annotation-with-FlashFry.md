In this tutorial, we'll walk through the full process of scoring and annotation for a candidate region of the human genome. Many of the steps here take a significantly longer time than the quickstart tutorial, but it allows you to walk through the full FlashFry process on real data. We'll use FlashFry to score the _MYC_ protein coding region, including its up and downstream regions. We'll then annotate this will ChromHMM annotations, and look at the distribution of scores we get back to design a potential knockout. 

First, you'll want to index a copy of the human genome. We'll be working with `hg38.fa`. This takes about an hour and a half on my Google cloud machine. 

`
java -Xmx6000m -jar FlashFry-assembly-1.7.8.jar \
--analysis index \
--tmpLocation ./tmp \
--database hg38_database \
--reference ../genome/hg38.fa \
--enzyme spcas9ngg
`
* _MYC_ transcript scoring. 
Now we need a region to score. Here I've pulled the 5' UTR, coding, and 3' region of the _MYC_ gene using the [UCSC genome browser](https://genome.ucsc.edu/cgi-bin/hgc?hgsid=661569967_1JaAYrAJBCPz6pMt0PDveP0Irm6y&g=htcDnaNearGene&i=uc022bbe.2&c=chr8&l=127735433&r=127740477&o=knownGene&hgSeq.promoter=on&boolshad.hgSeq.promoter=0&hgSeq.promoterSize=1000&hgSeq.utrExon5=on&boolshad.hgSeq.utrExon5=0&hgSeq.cdsExon=on&boolshad.hgSeq.cdsExon=0&hgSeq.utrExon3=on&boolshad.hgSeq.utrExon3=0&hgSeq.intron=on&boolshad.hgSeq.intron=0&hgSeq.downstream=on&boolshad.hgSeq.downstream=0&hgSeq.downstreamSize=1000&hgSeq.granularity=gene&hgSeq.padding5=0&hgSeq.padding3=0&boolshad.hgSeq.splitCDSUTR=0&hgSeq.casing=exon&boolshad.hgSeq.maskRepeats=0&hgSeq.repMasking=lower&submit=submit) as a fasta file. This would be the same procedure for any other gene of interest. The first FlashFry step is to find sites within this region:

```
java -Xmx4g -jar FlashFry-assembly-1.7.8.jar \
 --analysis discover \
 --database ../hg38_database \
 --fasta myc.fasta \
 --output myc.fasta.sites
```

Here we find 1206 potential Cas9 targets in the approximately 7K _MYC_ sequence, including 1000 bases upstream and downstream of the coding sequence. We next want to score the sites, including annotation with an associated BED file:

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



