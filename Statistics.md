# Statistics
By default the pipeline computes intermediate summary statistics of the mappings to better evaluate the final results. In addition a few optional statistics are offered to be computed on the final bam file of the sample and/or library level.

**stats**
These parameters allow to define which statistics should be computed and the time and memory allocation
```
run_damage: 'False'         infer the deamination pattern ['False']; Options: 'False' (or anything), 'mapDamage', 'bamdamage'
run_depth: True             run the script deptyh.py and report coverage statistics [False]
run_bammds: False           run bammds (not yet implemented)

## bamdamage 
bamdamage_fraction: 0       fraction/number of alignments to consider to infer the damage pattern
                            0: use all (default)
                            <1:  a fraction of the total number of alignments to consider 
                            >=1: absolute number of alignments to consider
                            
## memory (default 2GB)
fastqc_mem
samtools_flagstat_mem
multiqc_mem
depth_mem

## runtime (default 1h)
fastqc_time
samtools_flagstat_time
multiqc_time
depth_time
```
