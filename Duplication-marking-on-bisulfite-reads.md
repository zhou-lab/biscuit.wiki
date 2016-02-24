## Duplicate-marking on bisulfite reads

Compared with non-bisulfite treated sequencing, PCR-duplication can be further resolved using bisulfite conversion strand information (T-rich or A-rich). In BISCUIT, one read is not considered the duplicate of another if the two reads are on different conversion strands. 

The following command mark duplicates in before.bam
```Shell
biscuit markdup before.bam after.bam
```

BISCUIT support bisulfite conversion strand information inferred from multiple existing aligners, including

| aligner  | tag name  | tag candidates  |
|----------|-----------|-----------------|
| BWA-meth | YD        | f/r             |
| Bismark  | XG        | CT/GA           |
| bsmap    | ZS        | +/- (first slot)|
