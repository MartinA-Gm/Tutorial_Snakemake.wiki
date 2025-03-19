# Troubleshooting Guide

## Common Issues and Solutions

### Installation Problems

#### Conda/Mamba Installation Issues
* **Problem**: Conda command not found
  * **Solution**: Ensure Conda is properly initialized in your shell
  * **Fix**: Run `conda init` for your shell (bash/zsh) and restart the terminal

* **Problem**: Environment creation fails
  * **Solution**: Try using Mamba instead of Conda
  * **Fix**: Install Mamba with `conda install -n base -c conda-forge mamba`

#### Snakemake Installation Issues
* **Problem**: Snakemake not found after installation
  * **Solution**: Activate the correct environment
  * **Fix**: Run `conda activate snakemake` or `mamba activate snakemake`

### Workflow Execution Issues

#### DAG Generation Problems
* **Problem**: "Missing input files" error
  * **Solution**: Check file paths and wildcards
  * **Fix**: Verify input files exist and match the specified patterns

* **Problem**: "Ambiguous rule" error
  * **Solution**: Check for conflicting wildcards
  * **Fix**: Make wildcard patterns more specific or use unique rule names

#### Resource Management
* **Problem**: Out of memory errors
  * **Solution**: Adjust resource allocation
  * **Fix**: Use `--resources` flag or specify memory requirements in rules

* **Problem**: Too many open files
  * **Solution**: Increase system limits
  * **Fix**: Use `ulimit -n` to increase file descriptor limit

### Configuration Issues

#### Config File Problems
* **Problem**: Config file not found
  * **Solution**: Check file path and permissions
  * **Fix**: Ensure config file exists and is readable

* **Problem**: Invalid YAML syntax
  * **Solution**: Validate YAML structure
  * **Fix**: Use a YAML validator to check syntax

### Cluster/Cloud Issues

#### Job Submission Problems
* **Problem**: Jobs not starting on cluster
  * **Solution**: Check cluster configuration
  * **Fix**: Verify cluster profile settings and permissions

* **Problem**: Resource allocation issues
  * **Solution**: Review resource specifications
  * **Fix**: Adjust memory and CPU requirements in cluster profile

## Debugging Tips

### Using Snakemake Debug Options
* `--debug`: Print detailed debug information
* `--verbose`: Show more detailed output
* `--printshellcmds`: Print shell commands before execution
* `--debug-dag`: Print DAG debugging information

### Common Debugging Commands
```bash
# Check workflow without execution
snakemake -n

# Show detailed execution plan
snakemake --debug-dag

# Print shell commands
snakemake --printshellcmds

# Show detailed output
snakemake --verbose
```

## Getting Help

If you're still experiencing issues:
1. Check the [Snakemake documentation](https://snakemake.readthedocs.io/en/stable/)
2. Search for similar issues on [GitHub](https://github.com/snakemake/snakemake/issues)
3. Ask for help on the [Snakemake Google Group](https://groups.google.com/forum/#!forum/snakemake)
4. [Open an issue](https://github.com/MartinA-Gm/Tutorial_Snakemake/issues) in this tutorial's repository 