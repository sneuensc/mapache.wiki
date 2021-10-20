
<img src="https://live.staticflickr.com/7272/6908853188_618c6767dc_b.jpg" width="500">


Welcome to the wiki page of mapache! 🦝 🎉 

[mapache](https://github.com/sneuensc/mapache) is a pipeline designed to map sequencing reads to one or more reference genomes. 

Initially, the pipeline was aiming at mapping ancient DNA obtained from humans. Along the way, we have had fun with snakemake, and mapache is becoming a more general-purpose mapping pipeline.

# The problem(s)

You've got one or more samples (`SM`).

For each sample, one or more libraries (`LB`) were built.

Each of the libraries was sequenced once or more.

In each sequencing run, you received the `Data` in one or more FASTQ (`FASTQ`) files.

Before having your morning coffee ☕ , you organised this information nicely enough in a table like this:

|SM   |LB      |Data                           |ID             |
|:----|:-------|:------------------------------|:--------------|
|ind1 |lib1_lb |lib1_R1_001.fastq.gz |lib1_R1_001_fq |
|ind1 |lib1_lb |lib1_R1_002.fastq.gz |lib1_R1_002_fq |
|ind1 |lib2_lb |lib2_R1_001.fastq.gz |lib2_R1_001_fq |
|ind1 |lib2_lb |lib2_R1_002.fastq.gz |lib2_R1_002_fq |
|ind2 |lib3_lb |lib3_R1_001.fastq.gz |lib3_R1_001_fq |
|ind2 |lib3_lb |lib3_R1_002.fastq.gz |lib3_R1_002_fq |


Now, you have to map these data to one or more genomes (`genome`). Easy, just a matter of trimming adapters, aligning to the reference(s), filtering for mapping quality, sorting, indexing, merging the right files with proper IDs, identify and remove duplicated reads, realign around indels, fix the md flag. Do not forget to create a nice summary of what happened during the mapping.



# mapache's solution

# Workflow

# What's the thing with the raccoons, you might ask
