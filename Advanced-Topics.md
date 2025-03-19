# Advanced Topics

## Overview

This guide explores advanced features of Snakemake, building upon the basic concepts covered in previous sections. We'll focus on practical examples and advanced functionality.

## Example Workflow

Let's create a workflow that performs quality control (QC) on input FastQ files using FastQC. This tool takes a `{sample}.fastq.gz` file as input and generates two output files: `{sample}_fastqc.html` and `{sample}_fastqc.zip`.

### Basic Snakefile

```python
samples = ['A', 'B']

rule all:
    input:
        expand("fastqc/{sample}_fastqc.html", sample=samples)

rule fastqc:
    input: "{sample}.fastq.gz"
    output:
        html="fastqc/{sample}_fastqc.html",
        zip="fastqc/{sample}_fastqc.zip"
    shell:
        "fastqc {input} -o fastqc"
```

> **Note**: When specifying multiple outputs, separate them with commas.

## Advanced Features

### Logging

FastQC generates extensive output that can clutter the console. To capture standard and error output in a log file, specify a `log` field in the rule:

```python
samples = ['A', 'B']

rule all:
    input:
        expand("fastqc/{sample}_fastqc.html", sample=samples)

rule fastqc:
    input:
        "{sample}.fastq.gz"
    output:
        html="fastqc/{sample}_fastqc.html",
        zip="fastqc/{sample}_fastqc.zip"
    log:
        "logs/{sample}.log"
    shell:
        "fastqc {input} -o fastqc >{log} 2>&1"
```

### Multithreading

Snakemake allows parallel execution of independent tasks in the DAG using the `--cores` option:

```bash
snakemake --cores 8
```

You can also specify threads for individual rules:

```python
rule fastqc:
    input:
        "BLA"
    output:
        "BLI"
    threads: 4
    shell:
        "fastqc -t {threads} {input} > {output}"
```

### Flexible Parameters

Use the `params` field to make rules more configurable:

```python
samples = ['A', 'B']

rule all:
    input:
        expand("fastqc/{sample}_fastqc.html", sample=samples)

rule fastqc:
    input:
        "{sample}.fastq.gz"
    output:
        html="fastqc/{sample}_fastqc.html",
        zip="fastqc/{sample}_fastqc.zip"
    params:
        nogroup=False
    threads: 4
    log:
        "logs/{sample}.log"
    run:
        if params.nogroup:
            shell("fastqc {input} -o fastqc -t {threads} --nogroup >{log} 2>&1")
        else:
            shell("fastqc {input} -o fastqc -t {threads} >{log} 2>&1")
```

> **Note**: The `--nogroup` option in FastQC disables sequence quality grouping in the output report. By default, FastQC groups reads with similar quality scores, which is useful for very large datasets by reducing graph size and speeding up analysis. Enabling `--nogroup` displays each quality score individually, providing a more detailed view of quality distribution but at the cost of increased computation time and file size.

### Benchmarking

Measure rule performance using the `benchmark` directive:

```python
samples = ['A', 'B']

rule all:
    input:
        expand("fastqc/{sample}_fastqc.html", sample=samples)

rule fastqc:
    input:
        "{sample}.fastq.gz"
    output:
        html="fastqc/{sample}_fastqc.html",
        zip="fastqc/{sample}_fastqc.zip"
    threads: 4
    benchmark:
        repeat("benchmarks/{sample}.txt", 5)
    log:
        "logs/{sample}.log"
    shell:
        "fastqc {input} -o fastqc -t {threads} >{log} 2>&1"
```

### Rule Reuse and External Files

Snakemake allows rule reuse through external files:

1. Create a file (e.g., `rule.smk`) containing the rule:
```python
rule test:
    input: "a.txt"
    output: "b.txt"
    run:
        with open(output[0], "w") as fout:
            fout.write("example")
```

2. Include the rule in your main Snakefile:
```python
rule all:
    input: "b.txt"

include: "rule.smk"
```

### Wrappers

Use existing wrappers to replace the `run` section:

```python
rule bamtools_index:
    input:
        "{sample}/bamtools/{sample}.sorted.bam"
    output:
        "{sample}/bamtools/{sample}.sorted.bai"
    log:
        "{sample}/bamtools/bamtools_index.log"
    wrapper:
        "main/wrappers/bamtools/index"
```

#### Using Wrappers

Specify a wrapper prefix to locate and use wrappers:
* Online: `snakemake -s Snakefile --wrapper-prefix https://raw.githubusercontent.com/sequana/sequana-wrappers/`
* Local: `snakemake -s Snakefile --wrapper-prefix git+file:local_repository`

### Singularity Containers

Add the `container` field to use Singularity containers:

```python
samples = ['A', 'B']

rule all:
    input:
        expand("fastqc/{sample}_fastqc.html", sample=samples)

rule fastqc:
    input:
        "{sample}.fastq.gz"
    output:
        html="fastqc/{sample}_fastqc.html",
        zip="fastqc/{sample}_fastqc.zip"
    threads: 4
    log:
        "logs/{sample}.log"
    container:
        "https://zenodo.org/record/5708811/files/fastqc0.11.9.img"
    shell:
        """fastqc {input} -o fastqc -t {threads} >{log} 2>&1"""
```

To execute the Snakefile using containers, add the `--use-singularity` option:
```bash
snakemake -s Snakefile -c 1 --use-singularity
```