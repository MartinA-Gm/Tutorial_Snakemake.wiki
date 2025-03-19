# Glossary

## A

### **Ambiguous Rule**
A situation where Snakemake cannot determine which rule to use because multiple rules could produce the same output. This is resolved by making wildcard patterns more specific or using unique rule names.

## B

### **Benchmark**
A feature in Snakemake that measures and records the performance metrics (time, memory usage) of rule execution.

### **Bootstrap**
The process of initializing a Snakemake environment with required dependencies, often using Conda or Mamba.

## C

### **Conda**
A package and environment management system that Snakemake can use to manage dependencies.

### **Container**
A standardized unit of software that packages up code and all its dependencies, ensuring consistent execution across different environments.

### **CPU**
Central Processing Unit. In Snakemake, you can specify CPU requirements for rules using the `threads` parameter.

## D

### **DAG (Directed Acyclic Graph)**
A visual representation of your workflow showing the dependencies between rules and their execution order. Snakemake uses DAGs to determine the optimal execution order.

### **Dry Run**
A mode in Snakemake (`snakemake -n`) that shows what would be executed without actually running the commands.

## E

### **Environment**
A self-contained directory containing a specific Python installation and packages. Snakemake can use Conda environments to ensure reproducibility.

### **Expand**
A Snakemake function that generates lists of filenames by replacing wildcards with values from a list.

## F

### **FastQC**
A quality control tool for high throughput sequence data, often used in bioinformatics workflows.

### **Footer**
A section at the bottom of a Snakemake log file containing summary information about the workflow execution.

## G

### **Glob**
A pattern matching syntax used in file paths. Snakemake supports glob patterns in input and output specifications.

## H

### **Hash**
A unique identifier for files in Snakemake, used to track changes and determine if rules need to be re-run.

## I

### **Input**
Files or data required by a rule to execute. Specified in the `input` section of a rule.

## J

### **Job**
A single execution of a rule. Snakemake manages multiple jobs and their dependencies.

## L

### **Log**
A record of the execution of a rule, including standard output and error messages.

## M

### **Mamba**
A faster alternative to Conda for package management, recommended for Snakemake workflows.

### **Memory**
The amount of RAM required for a rule. Can be specified using the `resources` parameter.

## O

### **Output**
Files or data produced by a rule. Specified in the `output` section of a rule.

## P

### **Parameters**
Configurable values in a workflow, often stored in a config file.

### **Pipeline**
A series of data processing steps, defined by rules in a Snakefile.

## R

### **Rule**
A basic building block in Snakemake that defines how to transform input files into output files.

### **Resources**
System requirements for a rule, such as memory and CPU cores.

## S

### **Shell Command**
The command executed by a rule to transform inputs into outputs.

### **Snakefile**
The main configuration file for a Snakemake workflow, containing all rules and workflow logic.

## T

### **Threads**
The number of CPU cores allocated to a rule for parallel processing.

### **Temporary Files**
Files that are only needed during workflow execution and can be deleted afterward.

## W

### **Wildcard**
A placeholder in file names that allows rules to work with multiple files matching a pattern.

### **Workflow**
A complete data analysis pipeline defined by rules in a Snakefile.

## Y

### **YAML**
A human-readable data format often used for configuration files in Snakemake workflows. 