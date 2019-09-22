
### --analysis score

- `input (required)` - the input file produced by the `discover` module
- `output (required)` - the scored output file
- `database (required)` - the database of off-target sequences for the genome of interest
- `maxMismatch (optional)` - the maximum number of mismatches in off-targets to consider. This is a way to filter down the mismatch list considered in the `discover` module output (say you ran that with 5 mismatches considered in `discover`, but now you only want to consider 3)
- `scoringMetrics (required)` - which scoring metrics to apply. See below for the supported scoring options.

# Scoring methods

The following scoring options can be supplied to the `--scoringMetrics` command line parameter. I'd recommend reading Read Haeussler et al. for details about scoring schemes, and which are most appropriate given your experimental design [Link](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-1012-2). Some of these scores have command line options of their own, documented below. A reminder that FlashFry currently outputs guides that OVERFLOW. You should exclude these from your analysis, are are only included for completeness (their scores are not valid):

- `hsu2013` (ranking score) - Also known as the crispr.mit.edu score. From the paper "DNA targeting specificity of RNA-guided Cas9 nucleases" Hsu et. al. Nature Biotechnology, 2013 [Pubmed link](https://www.ncbi.nlm.nih.gov/pubmed/23287718) .This score is valid over the NGG and NAG Cas9 targets. Although the original website has some issues, this is probably the most widely used off-target specificity score. Scores range from 0 to 100, higher scores are better. Scores will vary for a guide sequence with the allowed number of mismatches.
 
- `doench2014ontarget` (ranking score) - On-target activity score from "Rational design of highly active sgRNAs for CRISPR-Cas9-mediated gene inactivation". Doench et. al. Nature Biotechnology, 2014 [Pubmed link](https://www.ncbi.nlm.nih.gov/pubmed/25184501). From 0 to 1, higher scores mean more active guide sequence.

- `doench2016cfd` (ranking score) - The Doench 2016 cutting frequency determination score, a measure of how well an off-target candidate in the genome will be cut by your guide. The scores here range from 1 (highly active cutting at the off-target) to 0 (not active). This is calculated for each off-target, and we take the highest score (see FAQ for more details) [Pubmed](https://www.ncbi.nlm.nih.gov/pubmed/26780180)

- `moreno2015` (ranking score) - Moreno-Mateos and Vejnar's CRISPRscan on-target scoring scheme: [Pubmed](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4589495/). Scores range from 1 (highly active at their target) to 0 (not an active cutting guide). Negative values are possible. Read Haeussler et al. for caveats about this score [Link](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-1012-2)

- `rank` (meta score) - This score takes the rank-ordering of any scoring metric included above, finds the median rank, and then ranks all of the guides by their median rank. Scores that are undefined (such as on-target scores that aren't given enough sequence context to score) are tied at the worst rank before calculating the median rank. The top 1000 guides are then ranked using the [Schulze voting method](https://en.wikipedia.org/wiki/Schulze_method). This is intended to help users pick the best aggregate targets across multiple scoring schemes. This is still a bit experimental.

- `bedannotator` - annotate the scored output file with associated annotations from a BED file.
 Additional command line options: 
     - `inputAnnotationBed`: the bed file to pull annotation information from.
     - `transformPositions`: The bedannotator module will attempt to assign annotations by transforming the candidates within the target regions from the bed into the cordinate space specified. Say if you pulled your region from the 1Mb superenhancer region in front of the human MYC gene, which you called `>MYC_Region` in the fasta file. You would then include a BED file where you had a line like `chr8 127000000 128000000 MYC_Region` (seperated by tabs) here, and the bed annotator would transform each candidate guide into this coordinate space using the start and stop of the line as offsets into this space. 
- `dangerous` - annotate sequences that would be difficult to work with. Currently this includes: 
     - `IN_GENOME=X` : The number of times a perfect match target for this guide sequence is seen within the genome of interest. 
     - `GC_X` : flagging sequences that have a high (>75%) or low (<25%) GC content
     - `PolyT` : guide sequences (subsetted from the target sequences) sequences that have four or more thymine (T) bases in a row. Could potentially terminate polIII transcription early (not an issue with other transcription approaches)
- `minot` - a convenience score: what's the minimum distance to the target within the off-target set? encodes both the distance and the number of off-targets at that distance
- `reciprocalofftargets` - mark guides within the target region that are a good off-target to one-another. This can lead to large deletion drop-out, which can confound results

- `JostandSantos` - Implementation of the CRISPRi scoring scheme proposed in [Jost and Santos et al. BioRxiv, 2019](https://www.biorxiv.org/content/10.1101/717389v1). This is a simplified version, where the discovered weights are simply multiplied together for each mismatching base when comparing the guide and off-target. We report two scores, `Jost2019_maxOT` which is the score of the closest off-target we found and `Jost2019_specificityscore` which aggregates all of the off-target scores. For `Jost2019_specificityscore` scores are combined using the equation 1/(1 + sum_over(all_ot_scores)).