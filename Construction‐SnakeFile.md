# Constructing a Snakefile

This wiki page guides readers in creating a basic `Snakefile`, the core component of a Snakemake workflow, by introducing the structure and essential elements of a rule.

## 1. Introduction to the Snakefile

In Snakemake, workflows are defined in a file named `Snakefile`. This file contains a series of rules that specify how to transform input files into output files, effectively outlining the steps of your data analysis pipeline.

## 2. Anatomy of a Rule

`rule` is a keyword that defines a step in Snakemake. The relationship between rules is determined by their input and output files. Input/output files are specific files. The first rule is conventionally called `all` and represents the final step of the workflow. It has no output, and its input corresponds to the expected final result of the pipeline.

To summarize, each rule should at least consist of:

- **Name:** a unique identifier for the rule.
- **Input:** the file(s) required for the rule to run.
- **Output:** the file(s) produced by the rule.
- **Shell Command:** the command executed to transform the input into the output.

## 3. Example of a Simple Rule

```python
rule all:
    input:
        "output/hello.txt"

rule copy_file:
    input: "data/hello.txt"
    output: "output/hello.txt"
    shell: "cp {input} {output}"
```

This example shows two rules:

- The `all` rule expects the file `output/hello.txt` as its final output.
- The `example_rule` copies the input file to the output location.

## 4. Creating a DAG

To generate a graph of your workflow, including all samples:

```bash
snakemake -s Snakefile --dag | dot -Tpng -o dag.png
```

For complex workflows with many samples, a simplified rule graph can be generated:

```bash
snakemake -s Snakefile --rulegraph | dot -Tpng -o rg.png
```

## 5. Using Wildcards

To scale workflows, Snakemake offers wildcards (placeholders):

```python
samples = ['A', 'B']

rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)

rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    shell: "wc {input} > {output}"
```

Wildcards allow the same rule to handle multiple files. For large sample lists, use the `expand()` function.

## 6. Python Instead of Shell

You can replace shell commands with Python code using the `run` keyword:

```python
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    run:
        count = sum(1 for _ in open(input[0]))
        with open(output[0], "w") as f:
            f.write(f"{count // 4}\n")
```

For more complex scripts, use an external Python file with the `script` keyword:

```python
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    script: "script.py"
```

In `script.py`, use the `snakemake` namespace:

```python
count = sum(1 for _ in open(snakemake.input[0]))
with open(snakemake.output[0], "w") as f:
    f.write(f"{count // 4}\n")
```

## 7. Using Onsuccess

The `onsuccess` option can be used to execute Python code after successful workflow completion:

```python
onsuccess:
    import glob
    with open("out.html", "w") as f:
        for filename in glob.glob("stats/*.txt"):
            with open(filename) as infile:
                f.write(f"{filename}: {infile.read()}<br>")
```

This example generates an HTML summary report.

> For more advanced details, visit the [Advanced Topics Wiki](https://github.com/MartinA-Gm/Tutorial_Snakemake/wiki/Advanced%E2%80%90Topics).