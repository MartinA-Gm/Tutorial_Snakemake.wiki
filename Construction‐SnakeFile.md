# Constructing a Snakefile

This wiki page guides you through creating a basic `Snakefile` that matches our tutorial example, explaining the structure and essential elements of a Snakemake workflow.

## 1. Introduction to the Snakefile

In Snakemake, workflows are defined in a file named `Snakefile`. This file contains a series of rules that specify how to transform input files into output files, effectively outlining the steps of your data analysis pipeline.

## 2. Project Structure

Our tutorial uses a simple project structure:
```
my_project/
│── data/
│   └── input.txt
│── Snakefile
│── config.yaml
```

- `data/`: Stores input data files
- `Snakefile`: Contains the workflow rules
- `config.yaml`: Configuration file for customizable parameters

## 3. Anatomy of a Rule

Each rule in Snakemake consists of several key components:

- **Name:** A unique identifier for the rule
- **Input:** The file(s) required for the rule to run
- **Output:** The file(s) produced by the rule
- **Shell Command:** The command executed to transform the input into the output

The first rule is conventionally called `all` and represents the final target of the workflow. It has no output, and its input corresponds to the expected final result of the pipeline.

## 4. Example Rules from Our Tutorial

```python
configfile: "config.yaml"

rule all:
    input: config["output_file"]

rule process_data:
    input: config["input_file"]
    output: config["output_file"]
    shell:
        "awk '{print $1, $1}' {input} > {output}"
```

This example shows:

1. **Configuration Loading:** `configfile: "config.yaml"` loads parameters from our config file
2. **The `all` Rule:** Defines the final target using the output file from config
3. **The `process_data` Rule:** 
   - Reads from the input file specified in config
   - Uses `awk` to duplicate each line
   - Writes to the output file specified in config

## 5. Configuration File

Our tutorial uses a `config.yaml` file to make the workflow more flexible:

```yaml
input_file: "data/input.txt"
output_file: "data/output.txt"
```

This allows us to:
- Easily change input/output file paths
- Share the same workflow with different configurations
- Keep file paths in one central location

## 6. Running the Workflow

To execute the workflow, use these commands:

- **Dry Run:** Check the workflow without running it
  ```bash
  snakemake -n
  ```

- **Execute Workflow:** Run the workflow with one core
  ```bash
  snakemake -j1
  ```

- **Show Commands:** Display executed shell commands
  ```bash
  snakemake -p
  ```

- **Visualize DAG:** Generate a workflow diagram
  ```bash
  snakemake --dag | dot -Tpng > dag.png
  ```

## 7. Understanding the Example

Our tutorial's workflow:
1. Takes a simple text file (`data/input.txt`) containing:
   ```
   A
   B
   C
   ```
2. Uses `awk` to duplicate each line
3. Produces an output file (`data/output.txt`) with:
   ```
   A A
   B B
   C C
   ```

## 8. Best Practices

1. **Use Configuration Files:** Makes workflows more maintainable and reusable
2. **Start with `all` Rule:** Always define your final target first
3. **Clear Rule Names:** Use descriptive names that explain the rule's purpose
4. **Document Dependencies:** Clearly specify input and output files
5. **Test with Dry Run:** Always check your workflow before running it

> For more advanced topics and complex workflow examples, visit the [Advanced Topics Wiki](https://github.com/MartinA-Gm/Tutorial_Snakemake/wiki/Advanced%E2%80%90Topics).