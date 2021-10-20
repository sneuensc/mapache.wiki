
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


Now, you have to map these data to one or more genomes (`genome`). Easy, it's just a matter of trimming adapters, aligning to the reference(s), filtering for mapping quality, sorting, indexing, merging the right files with proper IDs, identify and remove duplicated reads, realign around indels, fix the md flag. Do not forget to create a nice summary of what happened during the mapping. Now you can go ahead with your project.

👂🏽 you wanted reads with a mapping quality of 20, not just 30?

Easy, it's just a matter of finding the files right before you filtered for mapping quality. Then, filtering for mapping quality of 20, sorting, indexing, merging the right files with proper IDs, identify and remove duplicated reads, realign around indels, fix the md flag. Do not forget to create a nice summary of what happened during the mapping. Now you can go ahead with your project.

👂🏽 the adapters you specified at the beginning were wrong?

Easy, it's just a matter of setting the right adapters, trimming adapters, aligning to the reference(s), filtering for mapping quality (remember: 20!), sorting, indexing, merging the right files with proper IDs, identify and remove duplicated reads, realign around indels, fix the md flag. Do not forget to create a nice summary of what happened during the mapping. Now you can go ahead with your project.

👂🏽 you've got more money to sequence more of that amazing sample?

Good to hear! You may repeat the steps above and merge the corresponding files, but also update your report.

However, if you sequenced more of the same library, it is better if you merge the BAM files before removing duplicates. Then it is just a matter of identifying and removing duplicated reads, realign around indels, fix the md flag. Do not forget to update that nice summary of what happened during the mapping. Now you can go ahead with your project.


# mapache's solution
We use the workflow management system [snakemake](https://snakemake.readthedocs.io/en/stable/) to automatise the mapping pipeline and generate statistics related to the mapping.



|genome |SM   | reads_raw| reads_trim| trim_prop| mapped_raw| duplicates| duplicates_prop| mapped_unique| length_reads_raw| length_reads_trimmed| length_mapped_raw| length_mapped_unique| endogenous_raw| endogenous_unique|Sex                                      | read_depth|
|:------|:----|---------:|----------:|---------:|----------:|----------:|---------------:|-------------:|----------------:|--------------------:|-----------------:|--------------------:|--------------:|-----------------:|:----------------------------------------|----------:|
|hg19   |ind1 |      7485|       7485|         1|         57|         10|       0.1754386|            47|         47.37214|             47.37214|          41.75439|             42.40426|      0.0076152|         0.0062792|XX |      6e-07|
|hg19   |ind2 |      3672|       3672|         1|         21|          4|       0.1904762|            17|         47.00000|             47.00000|          38.38095|             38.88235|      0.0057190|         0.0046296|XY |      2e-07|


# Workflow

# What's the thing with the raccoons, you might ask
