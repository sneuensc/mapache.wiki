# Parameters
## Introduction 
The pipeline can be parameterized using a configuration file in the `yaml` format. Below the available parameters are described. As arguments the default values are shown. If a parameter does not appear in the configuration file the default argument is applied. A minimal configuration file must contain the following parameters (all other parameters have default values):
```
GENOME: 
    hg19: 
        fasta: path_to_reference/foo.fasta
```
 
## Available parameters

### SAMPLES
Specifies the location of the sample file. By default, it is at `config/samples.txt`

```
SAMPLES: config/samples.txt

```
###  GENOME

Reference genome (one or multiple) to which the libraries are mapped. `femaleChr` and `maleChr` allow to specify the sex chromosomes (if applicable) to infer the sex. `fasta` may be an absolute or relative path.
```
GENOME: 
  hg19:                                             ## prefix for the reference genome
    fasta: path_to_reference/foo.fasta              ## reference genome
    femaleChr: X                                    ## female chromosome name (homogametic sex)
    maleChr: Y                                      ## male chromosome name (heterogametic sex)
```

### indexing
Reference genome(s) and bam files have to be indexed. If the indexes of the reference genome(s) are already present (next to the reference genome), then the indexes are not created, but the present indexes 'symlinked'.

```
indexing:
  bwa_params: ''                                    ## parameters for 'bwa index'
  bowtie2_params: ''                                ## parameters for 'bowtie2-build'
  samtools_params: ''                               ## parameters for 'samtools faidx'
  threads: 1                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 2                                           ## runtime allocation for queuing system in minutes
```

### adapter_removal (optional)

Run AdapterRemoval which allows to
- remove adapters (default),
- remove low quality forgoing and trailing bases (default),
- remove a fixed number of forgoing and trailing bases (parameters --trim5p and --trim3p)
- collapse paired-end reads (parameter --collapse)

```
adapter_removal: 
  run: True                                         ## should AdapterRemoval be run?
  params: '--minlength 30 --trimns --trimqualities' ## parameters for AdapterRemoval
  threads: 4                                        ## number of threads
  mem: 4                                            ## memory allocation for queuing system in GB
  time: 30                                          ## runtime allocation for queuing system in minutes
```


### mapping

The following mappers are available (default bwa_aln)
Available mappers:
- bwa_aln
- bwa_mem
- bowtie2

```
mapping:
  mapper: bwa_aln                                   ## mapper (available: bwa_aln, bwa_mem, bowtie2)
  bwa_aln_params: '-l 1024'                         ## parameter for 'bwa aln'
  bwa_samse_params: '-n 3'                          ## parameter for 'bwa samse' and 'bwa sampe'
  bwa_mem_params: ''                                ## parameter for 'bwa mem'
  bowtie2_params: ''                                ## parameter for 'bowtie2'
  threads: 4                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 30                                          ## runtime allocation for queuing system in minutes
```


### sorting

Parameters to define the sorting of the bam file.
```
sorting:
  threads: 4                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 10                                          ## runtime allocation for queuing system in minutes
```


### filtering

Bam files are filtered for mapping quality (quality is taken form the sample file (column 'MAPQ'). Non-mapping reads and reads with a mapping qulaity below the threshold are stored in a separate bam file called 'low-quality'.
```
filtering:
  threads: 4                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 2                                           ## runtime allocation for queuing system in minutes
```


### merging
Merging of bam files happens twice:
- fastq to library
- library to sample

Merging is done using <samtools> if multiple files have to be merged. If only a single bam file is present it is 'symlinked'.
```
merging:
  threads: 4                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 2                                           ## runtime allocation for queuing system in minutes
```


### remove_duplicates (optional)

Remove duplicates or store them in a separate bam file.
```
markduplicates:
  run: True                                         ## should MarkDuplicates be run?
  keep_duplicates: False                            ## should the duplicates be stored in an exctra bam file? 
                                                    ##   If this is desired, then the next parameter <params> should not 
                                                    ##   contain 'REMOVE_DUPLICATES=true'.
  params: 'REMOVE_DUPLICATES=true'                  ## parameters for markDuplicates
  threads: 4                                        ## number of threads
  mem: 16                                           ## memory allocation for queuing system in GB
  time: 2                                           ## runtime allocation for queuing system in minutes
```

### mapDamage_rescale (optional)
Allows to rescale mapping quality based on the damage pattern. Please note that the inference of the damage pattern wihtout rescaling has to be defined under the parameter <stats> (see below).

```
mapdamage:
  run_rescale: False                                ## should the bam file be rescaled due to the damage pattern?
  params: ''                                        ## paramters for mapDamage
  threads: 1                                        ## number of threads (only single threaded)
  mem: 8                                            ## memory allocation for queuing system in GB
  time: 2                                           ## runtime allocation for queuing system in minutes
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
foo_mem:                    memory allocation in GB for the initial run (default 4)

## specifyint increment for memory allocation
foo_mem_increment:          amount of memory to increase by each failure of the job (default same as foo_mem)
memory_increment_ratio:     this is a global parameter and specifies the ratio of the initial memory allocation 'foo_mem' 
                            to use as increment if the increment is not directly specifying with 'foo_mem_increment':
                            foo_mem_increment = memory_increment_ratio * foo_mem
                            set to 1: foo_mem_increment = foo_mem  (default)
                            set to 0: foo_mem_increment = 0        (no change)
```

*Runtime allocation*

The following parameters may be used to specify the runtime allocation. All allocations are in hours.
```
## memory allocation
foo_time:                   runtime allocation in hours for the initial run (default 12)

## specifyint increment for runtime allocation
foo_time_increment:         runtime in hours to increase by each failure of the job (default same as foo_time)
runtime_increment_ratio:    this is a global parameter and specifies the ratio of the initial runtime allocation 'foo_time' 
                            to use as increment if the increment is not directly specifies with 'foo_time_increment':
                            foo_time_increment = runtime_increment_ratio * foo_time
                            set to 1: foo_time_increment = foo_time  (default)
                            set to 0: foo_time_increment = 0         (no change)
```
