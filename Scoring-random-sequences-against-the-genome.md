# Score random sequences

In this mini-tutorial, we'll generate some random CRISPR sequences, and score them against the genome of interest (in this case we'll use the human HG38 genome). There are a couple of reasons you might want to do something like this. Maybe you want some control guides that you know aren't going to hit important (or any) genes in your genome, or maybe you're making an array of sequences for something like our GESTALT lineage tracing effort. Most 20mers won't be an exact hit against the genome (just by chance), but there is a much higher probability that you'll have significant off-targets, so it's worth checking. Regardless of the reason, all of this can be done using FlashFry and the command line. The general steps go like this:

1. Index your genome with FlashFry (if you haven't already)
2. Generate a number of random sequences
3. Find off-targets for those guides in your target genome
4. Score the random sequences with various metrics

## Index your genome

First, you'll want to index a copy of the human genome. We'll be working with `hg38.fa`. This takes about an hour and a half on my Google cloud instance to make the index. In the rest of this tutorial, we'll use FlashFry version 1.8.3, but this should work for this version (and future versions) of FlashFry, or at least look really similar. 

First, make a temporary directory to use for this run. Something like :
```
mkdir ./tmp
```
Then using your downloaded version of FlashFry, make the index:

```
java -Xmx6000m -jar FlashFry-assembly-<version>.jar \
index \
--tmpLocation ./tmp \
--database hg38 \
--reference hg38.fa \
--enzyme spcas9ngg
```
Lastly if things look good, remove the tmp dir:

```
rm -r ./tmp
```


## Generate random sequences
Now we need random guides that we can score. We can do this using the using FlashFry's random generator function. Here we'll generate 5000 random sequences, which should be plenty for most applications. We'll add 10 bases of random sequence context on each side (which is required for some on-target scoring metrics), and we'll exclude generated sequences that contain more than one PAM (--onlyUnidirectional):
```
java -jar FlashFry-assembly-<version>.jar \
random \
--outputFile 5000_guides.fasta \
--enzyme spcas9ngg \
--randomCount 5000 \
--sequenceContextLeft 10 \
--sequenceContextRight 10 \
--onlyUnidirectional

```

## Off-target discovery

Now we want to find any off-targets for these random guides against the genome of interest. We'll use the human index we've created with the random guide FASTA from the last step. The command will look like this:

```
java -Xmx4g -jar FlashFry-assembly-<version>.jar \
 discover \
 --database hg38 \
 --fasta 5000_guides.fasta \
 --output 5000_guides.fasta.off_targets
```

## Scoring

Now we want to take these off-target scores and use them to tally aggregate scores for each target. This will be combined with on-target metrics and other design checks to find good targets:
```
java -Xmx4g -jar FlashFry-assembly-<version>.jar \
 score \
 --input 5000_guides.fasta.off_targets \
 --output 5000_guides.fasta.off_targets.scores \
 --scoringMetrics doench2014ontarget,doench2016cfd,dangerous,hsu2013,minot \
 --database hg38
```

The resulting table (5000_guides.fasta.off_targets.scores) can then be loaded into R or Python/Pandas, and used to select targets to use in your screen or barcode design. It's worth noting important fields such as 'dangerous_in_genome' which indicates the number of perfect matches in the genome, as well as common scoring schemes such as hsu2013 which indicate the specificity of the target.