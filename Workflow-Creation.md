# Creating a Workflow

## Overview

This guide demonstrates how to create a structured and reproducible workflow using Snakemake. A workflow is represented by a **Directed Acyclic Graph** (DAG), meaning it follows a single direction without infinite loops. Snakemake also allows parallel execution of steps to optimize processing.

## Prerequisites

* Snakemake must be installed on your system
* Basic understanding of shell commands and workflow concepts

## Step-by-Step Workflow Creation

### Step 1: Prepare Shell Commands

Let's create a workflow for mapping multiple sequences. Here are the required shell commands:

```bash
# Create a directory
mkdir -p mapped_sample

# Build the reference sequence index
bwa index phiX174.fa

# Perform mapping on input FastQ files
bwa mem phiX174.fa A.fastq.gz | samtools view -Sb - > A.bam
bwa mem phiX174.fa B.fastq.gz | samtools view -Sb - > B.bam
```

To automate these commands, we can use a shell script with variables:

```bash
#!/bin/sh
REF="phiX174.fa"
ODIR="mapped_sample"
SAMPLES=$(ls *.fastq.gz)

# Create directory
mkdir -p $ODIR

# Build reference index
bwa index $REF

# Perform mapping on each FastQ file
for var in $SAMPLES; do
    TARGET=${var/.fastq.gz/.bam}
    bwa mem $REF $var | samtools view -Sb - > $ODIR/$TARGET
done
```

### Step 2: Create a Makefile

The next step is to structure these commands into a Makefile to manage dependencies:

```makefile
SAMPLES = sampleA sampleB
ODIR = "mapped_sample"
FASTQS = $(patsubst %,%.fastq.gz,$(SAMPLES))
BAMS = $(patsubst %,$(ODIR)/%.bam,$(SAMPLES))
INDEX = phiX174.fa.bwt
REFERENCE = phiX174.fa

# Main rule
all: $(BAMS)

# bwa mapping
$(ODIR)/%.bam: %.fastq.gz $(INDEX) $(ODIR)
    bwa mem $(REFERENCE) $< | samtools view -Sb - > $@

$(ODIR):
    mkdir -p $(ODIR)

# bwa index
$(INDEX): $(REFERENCE)
    bwa index $<
```

> **Note**: The Makefile is useful for preparing and organizing basic commands but is not necessary when using Snakemake.

### Step 3: Create a Snakefile

Now we adapt our Makefile into a **Snakefile** to leverage Snakemake's power:

```python
SAMPLES = ["sampleA", "sampleB"]

rule all:
    input: expand("mapped_sample/{sample}.bam", sample=SAMPLES)

rule bwa_index:
    input: "phiX174.fa"
    output: "phiX174.fa.bwt"
    shell: "bwa index {input}"

rule bwa_mapping:
    input:
        ref="phiX174.fa",
        index="phiX174.fa.bwt",
        fastq="{sample}.fastq.gz"
    output: "mapped_sample/{sample}.bam"
    shell:
        "bwa mem {input.ref} {input.fastq} | samtools view -Sb - > {output}"
```

## Running the Workflow

To execute the workflow, use:

```bash
snakemake --cores 1
```

You can increase the number of cores for more parallelization based on available resources, e.g., `--cores 4` to run up to 4 rules in parallel.

> **Note**: The Snakemake file must be named `Snakefile` (without extension) for automatic recognition. Alternatively, if using a different name (e.g., `workflow.smk`), specify it with the `-s` option: `snakemake -s workflow.smk`

## Advanced Features

### Logging and Monitoring

* **Logging**: Capture output and error information for each rule in a log file
* **Benchmarking**: Use the benchmark directive to track time and memory usage for each rule
* **Containers**: Use Singularity or Docker containers to ensure software environment reproducibility

### Additional Benefits

* **Automatic Resume**: Only incomplete or modified steps are restarted after interruption
* **Cluster Support**: Execute workflows on compute clusters using job schedulers like SLURM or SGE
* **Modularity**: Rules can be externalized and included from separate files, facilitating code reuse

## Next Steps

For more advanced topics and complex workflow examples, visit the [Advanced Topics](Advanced-Topics) page.
