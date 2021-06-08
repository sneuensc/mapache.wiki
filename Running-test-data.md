## Running test
* running it locally with conda environment
```
    conda activate mapache
    snakemake -j 1
```

* running it on a SLURM cluster
```
    conda activate mapache
    snakemake --profile wally2
```

* running it on a SLURM cluster with rule based conda environments and modules
```
    snakemake --use-conda --use-envmodules --profile wally2
```

## Creating report
```
    snakemake --report report.html
```


## Creating DAG (directed acyclic graph)
```
    snakemake dag --dag | dot -Tsvg > dag.svg
```


## Creating rule graph
```
    snakemake dag --rulegraph | dot -Tsvg
```

