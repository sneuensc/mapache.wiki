# Welcome to the mapache wiki!

# Installation:
Requirements:
* Snakemake
* Mamba (if conda environments are used)

## Getting started on Curnagl (UNIL cluster):
1. get access to curnagl ([How to connect](https://wiki.unil.ch/ci/books/service-de-calcul-haute-performance-%28hpc%29/page/curnagl#bkmrk-how-to-connect))
2. initialize conda ([How to](https://wiki.unil.ch/ci/books/service-de-calcul-haute-performance-%28hpc%29/page/using-conda-and-anaconda))
3. create new conda environment containing mamba:
 * $ module load gcc miniconda3
 * $ conda init bash # when asked for password ignore it (ctrl-c)
 * configure conda:
echo "pkgs_dirs:" > ~/.condarc `
  `echo " - /work/FAC/FBM/DBC/amalaspi/popgen/sneuensc/conda/pkgs" >> > ~/.condarc ## adapt the path`
  `echo "envs_dirs:" >> > ~/.condarc `
  `echo "  - /work/FAC/FBM/DBC/amalaspi/popgen/sneuensc/conda/envs" >> > ~/.condarc  ## adapt the path`
  `echo "channels:" >> > ~/.condarc `
  `echo "  - conda-forge" >> > ~/.condarc `
  `echo "  - bioconda" >> > ~/.condarc `
  `echo "  - defaults " >> > ~/.condarc `

## activate snakemake

