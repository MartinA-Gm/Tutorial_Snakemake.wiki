# Basic Snakefile Construction

## Overview

This guide walks you through creating a basic `Snakefile` that matches our tutorial example, explaining the structure and essential elements of a Snakemake workflow.

## Project Structure

Our tutorial uses a simple project structure:

```
my_project/
├── data/
│   └── input.txt
├── Snakefile
└── config.yaml
```

* `data/`: Stores input data files
* `Snakefile`: Contains the workflow rules
* `config.yaml`: Configuration file for customizable parameters

## Snakefile Components

### Basic Structure

A Snakefile contains a series of rules that specify how to transform input files into output files. Each rule consists of several key components:

* **Name**: A unique identifier for the rule
* **Input**: The file(s) required for the rule to run
* **Output**: The file(s) produced by the rule
* **Shell Command**: The command executed to transform the input into the output

### The `all` Rule

The first rule is conventionally called `all` and represents the final target of the workflow. It has no output, and its input corresponds to the expected final result of the pipeline.

## Example Workflow

### Snakefile

```python
configfile: "config.yaml"

rule all:
    input: config["output_file"]

rule process_data:
    input: config["input_file"]
    output: config["output_file"]
    shell:
        "awk '{{print $1, $1}}' {input} > {output}"
```

### Configuration File

Our tutorial uses a `config.yaml` file to make the workflow more flexible:

```yaml
input_file: "data/input.txt"
output_file: "data/output.txt"
```

## Running the Workflow

### Basic Commands

* **Dry Run**: Check the workflow without running it
  ```bash
  snakemake -n
  ```

* **Execute Workflow**: Run the workflow with one core
  ```bash
  snakemake -j1
  ```

* **Show Commands**: Display executed shell commands
  ```bash
  snakemake -p
  ```

* **Visualize DAG**: Generate a workflow diagram
  ```bash
  snakemake --dag | dot -Tpng > dag.png
  ```

## Example Data

Our tutorial's workflow processes a simple text file:

### Input (`data/input.txt`)
```
A
B
C
```

### Output (`data/output.txt`)
```
A A
B B
C C
```

## Best Practices

1. **Use Configuration Files**: Makes workflows more maintainable and reusable
2. **Start with `all` Rule**: Always define your final target first
3. **Clear Rule Names**: Use descriptive names that explain the rule's purpose
4. **Document Dependencies**: Clearly specify input and output files
5. **Test with Dry Run**: Always check your workflow before running it

## Next Steps

For more advanced topics and complex workflow examples, visit the [Advanced Topics](Advanced-Topics) page.