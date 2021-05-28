## Installing mapache
```
    git clone https://github.com/sneuensc/mapache.git
    cd mapache
```

## Running test
* running it locally with conda environment
```
    conda activate mapache
    snakemake -j 1
```

* running it on a SLURM cluster
```
    conda activate mapache
    sankemake --profile wally2
```

## running it on a SLURM clsuter with rule based conda environments and modules
```
    snakemake --use-conda --use-envmodules --profile wally2
```