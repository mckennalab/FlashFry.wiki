FlashFry generates output at the discovery and the scoring phase. Both output is tab-delimited and can be analyzed in programs such as Excel or R. The goal was to make the output easy to work with and flexible to the addition of future fields. The common columns were also intended to be easy to work with on the command line with tools like grep, i.e. fields that could be TRUE/FALSE are generally encoded with unique tags (OVERFLOW/OK). 

## Common output fields 

The following fields are common to both the discovery and scoring phase of the tool. 

**contig** - The chromosome or contig where the CRISPR target was found. This is the contig names as listed in the input FASTA file, even if the target is in the genome you're screening against.

**start** and **stop** - The position of the target within the input FASTA. This will always be oriented on the forward strand (Watson), and the start position will always be a lower number than the stop (even for targets in the reverse orientation). 

**target** - The sequence of the target, oriented in the forward direction even for targets oriented in the reverse direction within the input FASTA file.

**context** - The sequence context around the target (including the target sequence). This is used by various scoring metrics.

**overflow** - Did we stop aggregating off-target sequences when we hit the limit. By default these targets are not passed from the discovery to scoring phase, though there are options to score these sequences, but the resulting scores should not be considered. 

**orientation** - Is the target orientated in the forward or reverse direction in the input FASTA?

Additionally in the discovery phase the follow two fields are included:

**otCount** - The number of off-targets found for this target in the genome database

**offTargets** - The off-target sequence locations. The off-targets are encoded like:

## Off-target formatting

Off-target sequence and (optionally) position are included in the output. We encode this information like the following:

```
GAGTCCGAGCAGGAGAGGCCAGG_1_4,GAGTCCGTGTAGAAGCAGAGGGG_1_4
```
Individual off-target entries are separated with commas. Within each off-targets there are three fields, separated with underscores. The first is the actual sequence, the second in the number of times this off-target exists in the genome, and the third is the number of differences between this off-target and the target of interest. If you've asked for positional information, the output will look as follows:

```
ACTGTCCCAGCAGCAGAAGAGGG_2_4<chr22:48437007^R|chr1:14437007^F>,AGAGGAGGAGGAGAAGAAGAAGG_1_4<chr22:45295512^R>
```

Where individual off-target entries will have an associated list of positions within the genome, separated by the pipe "|" character. The off-target position list will be separated from the sequences by the open and closed bracket characters ("<" and ">"). The position entry contains the chromosome, the start location (on the Watson strand) separated with a colon ":", and the orientation of the off-target separated by a carrot "^". 

## Scoring output

Individual scoring metric outputs are documented individually [here](https://github.com/mckennalab/FlashFry/wiki/Site-scoring).
