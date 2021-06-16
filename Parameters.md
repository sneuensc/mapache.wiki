# Parameters

*GENOME*

Reference genome (one or multiple) to which the libraries are mapped. 'maleChr' and 'femaleChr' allow to specify the sex chromosomes (if applicable) to infer the sex. 'maleChr' is the 
```
SAMPLES: config/samples.txt

GENOME: 
    hg19: 
        fasta: /work/FAC/FBM/DBC/amalaspi/popgen/shared_ressources/reference_human/hs.build37.1/hs.build37.1.fa 
        maleChr: "Y"
        femaleChr: "X"
```


**adapter_removal (optional)**

Run AdapterRemoval which allows to
- remove adapters (default),
- remove low quality forgoing and trailing bases (default),
- remove a fixed number of forgoing and trailing bases (parameters --trim5p and --trim3p)
- collapse paired-end reads (parameter --collapse)

```
run_adapter_removal:        should AdapterRemoval be run [True]
adaptrem_params:            any additional parameter [--minlength 30]
threads_adaptrem:           number of threads [4]
```


**mapping**

The following mappers are available (default bwa_aln)
Available mappers:
- bwa_aln
- bwa_mem
- bowtie2

```
mapper:                     which mapper to use [bwa_aln] (available: bwa_aln, bwa_mem, bowtie2)
bwa_aln_params:             any additional parameter [-l 1024]
bwa_samse_params:           any additional parameter [-n 3]
bwa_mem_params:             any additional parameter []
bowtie2_params:             any additional parameter []
threads_mapping:            number of threads [4]
```


**samtools_sort**

Bam files are sorted.
```
threads_sort:               number of threads [4]
```


**samtools_filter**

Bam files are filtered for mapping quality (qualiuty is taken formthe sample file. 
Non-mapping reads and low quality mappings are stored in a separate bam file (nothing is lost).
```
threads_filter:             number of threads [4]
```


**merge_bam_fastq2library**

Merge the fastq based bam files to the library level. If only a single bam file is present it is symlinked.
```
threads_merge: number of threads [4]
```


**remove_duplicates (optional)**

Remove duplicates or store them in a separate bam file.
```
run_remove_duplicates:      should RemoveDuplicates be run [True] 
rmdup_params:               any additional parameter [REMOVE_DUPLICATES=true]
threads_rmdup:              number of threads [4]

## to store the duplicates in a separate bam file:
## in this case parameter 'rmdup_params' has NOT to be set to 'REMOVE_DUPLICATES=true'
run_extract_duplicates:     True
threads_extract_duplicates: 4
```


**mapDamage_stats and mapDamage_rescale (optional)**

Compute deamination pattern (default) and rescale the bam file if desired (not done by default).
```
run_mapDamage_rescale:      should the bam file be rescaled [False]
mapDamage_params:           any additional parameter []
```


**merge_bam_library2sample**

Merge the library based bam files to the sample level. If only a single one is present it is symlinked.
```
threads_merge:              number of threads [4] (same as for rule merge_bam_fastq2library)
```


**realign and samtools_index (optional)**

Index the bam file realing reads around indels
```
run_realign:                should GATK IndelRealigner be run [True]

```

**samtools_calmd (optional)**

Re-compute the md flag
```
run_compute_md:             should samtools calmd be run [True]
threads_calmd:              number of threads used  [4]
```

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

**Resource allocations for cluster**

If a job fails it can be re-launched automatically. The number of trials can be defined by the parameter 
*--restart-times* (In the profile axiom it is set to 3 trails). If the job fails due to resource allocations 
it is wise to increase the resource allocations iteratively for each trail:

*Memory allocation*

The following parameters may be used to specify the memory allocation. All allocations are in GB.
```
## memory allocation
foo_mem:                    memory allocation in GB for the inital run (default 4)

## specifyint increment for memory allocation
foo_mem_increment:          amount of memory to increase by each failure of the job (default same as foo_mem)
memory_increment_ratio:     this is a global parameter and specifies the ratio of the inital memory allocation 'foo_mem' 
                            to use as increment if the increment is not directly specifies with 'foo_mem_increment':
                            foo_mem_increment = memory_increment_ratio * foo_mem
                            set to 1: foo_mem_increment = foo_mem  (default)
                            set to 0: foo_mem_increment = 0        (no change)
```

*Runtime allocation*

The following parameters may be used to specify the runtime allocation. All allocations are in hours.
```
## memory allocation
foo_time:                   runtime allocation in hours for the inital run (default 12)

## specifyint increment for runtime allocation
foo_time_increment:         runtime in hours to increase by each failure of the job (default same as foo_time)
runtime_increment_ratio:    this is a global parameter and specifies the ratio of the inital runtime allocation 'foo_time' 
                            to use as increment if the increment is not directly specifies with 'foo_time_increment':
                            foo_time_increment = runtime_increment_ratio * foo_time
                            set to 1: foo_time_increment = foo_time  (default)
                            set to 0: foo_time_increment = 0         (no change)
```
