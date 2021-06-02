## Software requirements
* snakemake = 6.4.1
* adapterremoval = 2.3.2
* bwa = 0.7.17
* bowtie2 = 2.4.4
* fastqc = 0.11.9
* gatk = 3.8
* mapdamage2 = 2.2.1
* multiqc = 1.10.1
* picard = 2.25.5
* samtools = 1.12
* R = 4.0
  * r-ggplot2
  * r-rcolorbrewer
  * r-reshape

## Getting started on Curnagl (UNIL cluster):
1. get access to curnagl ([How to connect](https://wiki.unil.ch/ci/books/service-de-calcul-haute-performance-%28hpc%29/page/curnagl#bkmrk-how-to-connect))
2. get started with conda \
The commands below are enough to set conda up. In case of, the entire DCSR documentation is here ([How to](https://wiki.unil.ch/ci/books/service-de-calcul-haute-performance-%28hpc%29/page/using-conda-and-anaconda)).
* initialize conda
```
     module load gcc miniconda3
     conda init bash # when asked for password ignore it (ctrl-c)
```
 * configure conda
```
     echo "pkgs_dirs:" > ~/.condarc
     echo "  - /work/FAC/FBM/DBC/amalaspi/popgen/sneuensc/conda/pkgs" >>  ~/.condarc ## adapt the path
     echo "envs_dirs:" >>  ~/.condarc
     echo "  - /work/FAC/FBM/DBC/amalaspi/popgen/sneuensc/conda/envs" >>  ~/.condarc  ## adapt the path
     echo "channels:" >>  ~/.condarc
     echo "  - conda-forge" >>  ~/.condarc
     echo "  - bioconda" >>  ~/.condarc
     echo "  - defaults " >>  ~/.condarc
```

## Create conda environment for mapache

1. create new conda environment containing mamba
```
     conda create -n base-mamba -c conda-forge mamba
```
2. install conda environment for mapache
* activate mamba environment
```
     conda activate base-mamba
```


## Installing mapache
```
    git clone https://github.com/sneuensc/mapache.git
    cd mapache

    mamba env create -n mapache --file mapache-env.yaml
```

