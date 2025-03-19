# Advanced Snakemake Topics

This wiki page covers advanced concepts in Snakemake that will help you create more sophisticated and scalable workflows.

## 1. Using Wildcards

Wildcards are powerful placeholders that allow you to handle multiple files with similar patterns in a single rule:

```python
samples = ['A', 'B', 'C']

rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)

rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    shell: "wc {input} > {output}"
```

Key points about wildcards:
- Use `{wildcard}` syntax in input/output paths
- Define wildcard values in the `all` rule using `expand()`
- Wildcards must match between input and output
- Use `{wildcard}` to reference wildcard values in shell commands

## 2. Python Integration

### Using Python Instead of Shell Commands

Replace shell commands with Python code using the `run` keyword:

```python
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    run:
        count = sum(1 for _ in open(input[0]))
        with open(output[0], "w") as f:
            f.write(f"{count // 4}\n")
```

### External Python Scripts

For complex scripts, use external Python files with the `script` keyword:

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

## 3. Workflow Visualization

### Creating DAGs

Generate detailed workflow graphs:
```bash
snakemake -s Snakefile --dag | dot -Tpng -o dag.png
```

### Rule Graphs

For complex workflows, create simplified rule graphs:
```bash
snakemake -s Snakefile --rulegraph | dot -Tpng -o rg.png
```

## 4. Post-Execution Actions

### Using Onsuccess

Execute Python code after successful workflow completion:

```python
onsuccess:
    import glob
    with open("out.html", "w") as f:
        for filename in glob.glob("stats/*.txt"):
            with open(filename) as infile:
                f.write(f"{filename}: {infile.read()}<br>")
```

### Using Onerror

Handle workflow failures gracefully:

```python
onerror:
    import sys
    print(f"Workflow failed: {sys.exc_info()[1]}", file=sys.stderr)
```

## 5. Resource Management

### Threads and Resources

Specify resource requirements for rules:

```python
rule align:
    input: "{sample}.fastq"
    output: "{sample}.bam"
    threads: 4
    resources:
        mem_mb=8000
    shell: "bwa mem -t {threads} {input} > {output}"
```

### Cluster Execution

Configure cluster execution in `cluster.yaml`:
```yaml
__default__:
    threads: 4
    mem_mb: 8000
    time: "1:00:00"
```

## 6. Advanced Configuration

### Multiple Config Files

Load different configs based on environment:

```python
import os

if os.environ.get("ENV") == "production":
    configfile: "config/prod.yaml"
else:
    configfile: "config/dev.yaml"
```

### Dynamic Configuration

Generate config values programmatically:

```python
config["samples"] = glob.glob("data/*.fastq")
config["threads"] = min(32, os.cpu_count())
```

## 7. Workflow Modularization

### Including Other Snakefiles

Split large workflows into multiple files:

```python
include: "rules/alignment.smk"
include: "rules/variant_calling.smk"
```

### Subworkflows

Create reusable subworkflows:

```python
subworkflow alignment:
    workdir: "path/to/alignment"
    snakefile: "Snakefile"
    configfile: "config.yaml"
```

## 8. Advanced Best Practices

1. **Use Checkpoints:** For dynamic workflow control
2. **Implement Logging:** Track workflow execution
3. **Handle Temporary Files:** Use `temp()` for cleanup
4. **Version Control:** Track software versions
5. **Error Handling:** Implement robust error recovery
6. **Performance Optimization:** Use appropriate resources
7. **Documentation:** Maintain clear workflow documentation
8. **Testing:** Implement workflow testing strategies

## 9. Example: Complex Workflow

Here's an example combining multiple advanced features:

```python
import os
from pathlib import Path

# Configuration
configfile: "config.yaml"

# Dynamic sample discovery
SAMPLES = [f.stem for f in Path("data").glob("*.fastq")]

# Resource configuration
THREADS = min(32, os.cpu_count())
MEM_PER_THREAD = 2000

rule all:
    input:
        expand("results/{sample}.vcf", sample=SAMPLES),
        "results/summary.html"

rule align:
    input: "data/{sample}.fastq"
    output: temp("aligned/{sample}.bam")
    threads: THREADS
    resources:
        mem_mb=MEM_PER_THREAD * THREADS
    shell: "bwa mem -t {threads} {input} > {output}"

rule call_variants:
    input: "aligned/{sample}.bam"
    output: "results/{sample}.vcf"
    threads: THREADS
    resources:
        mem_mb=MEM_PER_THREAD * THREADS
    shell: "bcftools call -m {input} > {output}"

onsuccess:
    generate_summary()

def generate_summary():
    with open("results/summary.html", "w") as f:
        f.write("<html><body><h1>Workflow Summary</h1>")
        for sample in SAMPLES:
            f.write(f"<h2>{sample}</h2>")
            f.write(f"<p>Variants called: {count_variants(sample)}</p>")
        f.write("</body></html>")
```

> For more information about specific advanced topics, check out the [Snakemake Documentation](https://snakemake.readthedocs.io/en/stable/). 