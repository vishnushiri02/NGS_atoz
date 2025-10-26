# One liners 

- Used to, know how many reads were processed during the alignment step. Processing the log file 
```bash
gawk -v sum=0 'match($0,/Processed\s+([0-9]+)/,sr){sum = sum+sr[1]}END{print sum}' sam/*.log
```
- Columnwise appending the file
```bash
paste -d "\t" SRR769545_mem_flagstat.txt SRR769545_sw_flagstat.txt SRR769545_aln_flagstat.txt >all_flag_stat.tsv
```

- Prepending to a file - alternate ways.
Writes to a temp file and renames the file to the original file.
```bash
awk 'BEGIN{print "BWA-mem \t BWA-SW \t BWA-ALN \n"}{print $0}'all_flag_stat.tsv > temp && mv temp all_flag_stat.tsv

(printf "Hisat2\n" ; samtools flagstat SRR769545_hisat2.sam) > SRR769545_hisat2_flagstat.txt

```
