

<!---
$$ mkdir -p test/MouseWGBS_APCminTumorVsNormal/out_pileup
-->
```bash
$ biscuit-develop pileup -i test/MouseWGBS_APCminTumorVsNormal/raw_bam/tumor.bam test/MouseWGBS_APCminTumorVsNormal/raw_bam/normal.bam -r ~/references/mm10/mm10.fa -g chr19:1-3100000 -o test/MouseWGBS_APCminTumorVsNormal/out_pileup/pileup.vcf
```
this generates test/MouseWGBS_APCminTumorVsNormal/out_pileup/pileup.vcf and
test/MouseWGBS_APCminTumorVsNormal/out_pileup/pileup.vcf.stats
<!---
## test/MouseWGBS_APCminTumorVsNormal/out_pileup/pileup.vcf vs test/MouseWGBS_APCminTumorVsNormal/golden_pileup/pileup.vcf
-->


