
<!-- 
$$$ mkdir -p test/Smadh3_chr19_chrM/output_epiread
@@ biscuit : biscuit-develop
@@ mouseSmadh3.vcf.gz : test/Smadh3_chr19_chrM/raw_pileup/Smadh3_chr19_chrM.vcf.gz
@@ mm10.fa : /home/wanding.zhou/references/mm10/mm10.fa
@@ mouseSmadh3.bam : test/Smadh3_chr19_chrM/raw_bam/WGBS_Smadh3_chr19_chrM.bam
@@ snp.bed : test/Smadh3_chr19_chrM/out_epiread/Smadh3_chr19_chrM.snp.bed
@@ epiread.gz : test/Smadh3_chr19_chrM/out_epiread/epiread.gz
@@ epiread_paired.gz : test/Smadh3_chr19_chrM/out_epiread/epiread_paired.gz
-->
```bash
$$+ biscuit vcf2bed -t snp mouseSmadh3.vcf.gz >snp.bed
$$+ biscuit epiread -n 3 -r mm10.fa -i mouseSmadh3.bam -B snp.bed -q 20 | gzip -c >epiread.gz
# collating paired epireads
$$+ zcat epiread.gz | sort -k2,2 -k3,3n | awk 'BEGIN{qname="";rec=""}qname==$2{print rec"\t"$5"\t"$6"\t"$7"\t"$8;qname=""}qname!=$2{qname=$2;rec=$1"\t"$4"\t"$5"\t"$6"\t"$7"\t"$8;pair=$3}' | sort -k1,1 -k3,3n | gzip -c >epiread_paired.gz
```
<!-- 
##compare test/Smadh3_chr19_chrM/out_epiread/epiread_paired.gz vs test/Smadh3_chr19_chrM/golden_epiread/epiread_paired.gz
##compare test/Smadh3_chr19_chrM/out_epiread/epiread_paired.gz vs test/Smadh3_chr19_chrM/golden_epiread/epiread_paired.gz
##compare test/Smadh3_chr19_chrM/out_epiread/Smadh3_chr19_chrM.snp.bed vs test/Smadh3_chr19_chrM/golden_epiread/Smadh3_chr19_chrM.snp.bed
-->
