biscuit index and biscuit align adapt the bwa index and bwa mem for bisulfite-treated short reads

## Design

- assymmetric scoring for C to T and G to A in mapping.
- produce consistent mapping quality calculation with destination strand specification.
- produce consistent NM and MD tags under assymmetric scoring.
- produce ZR and ZC tags for retention count and conversion count
- separate seeding for parent and daughter strands for mapping efficiency
- disk-space-economic indices with no need to store a bisulfite converted reference.
- BWA-mem-like parameters visible to the users.
- no separate installation of BWA. Dependencies easily met.
- robust to OS build, more stable multi-threading
- Optional parent strand and daughter strand restriction for both single- and paired-end reads.
- Optional BSW/top/BSC/bottom strand restriction, tightly integrated in mapping.

## Distinguishing decoy chromosomes

A la BWA, BISCUIT makes a distinction of a primary chromosome from an alternative/decoy chromosome. For human and mouse, the inference is turned on by default. This results a preferred alignment of read to the primary chromosomes. This can be turned off through a `-i` option.

The logic of inference is the following: If the chromosome names are like chr1, chr2, ..., then chromosomes with name pattern `chrUn`, `_random`, `_hap`, `_alt` are set as ALT chromosomes.

## Insert size

Important here: insert size/TLEN is printed in different ways from BWA. Here the tlen is the actual insert size:

reverse mate read's right-most coordinate - forward mate read's left-most coordinate.

## Tags

There are specific tags that are output by BISCUIT:

- XA: location of the suboptimal alignments
- XB: integer pair. The first in pair indicates the number of suboptimal mapping in the primary/non-decoy chromosomes. The second in pair indicates the number of suboptimal mapping in the ALT/decoy chromosomes. E.g., `10,5` means 10 suboptimal alignment exists on primary/non-decoy chromosomes and 5 exists on ALT/decoy chromosomes.
- ZC: number of cytosine conversion
- ZR: number of cytosine retention
- AS: best alignment score
- XS: suboptimal alignment score. This is usually equal or under AS. In rare cases, pairing would yield a suboptimal alignment score higher than AS.
- NM: number of mismatches. This excludes cytosine conversions.
- MD: location of the mismatches, following samtools convention.
- PA: ratio of score (AS) / alt_score (XS), the higher the ratio, the more accurate the position
- SA: other parts of a chimeric primary mapping
- YD: bisulfite conversion strand label, `f` for forward/Watson and `r` for reverse/Crick, a la BWA-meth.


