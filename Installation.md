# Installation Guide

## Overview

Snakemake is a workflow management system that requires proper installation to function effectively. The recommended installation method is via Conda or Mamba, which also facilitate the management of workflow dependencies.

## Prerequisites

Before installing Snakemake, ensure you have the following:

* **Conda-based Python Distribution**: It's essential to have a Conda-based Python3 distribution installed. The recommended choice is Miniforge, which provides the required Python and Conda commands.
* **Mamba** (Optional but Recommended): Mamba is a faster alternative to Conda's default package manager. If you're using a Conda distribution other than Mambaforge, you can install Mamba with:
  ```bash
  conda install -n base -c conda-forge mamba
  ```

## Installation Methods

### Using Mamba (Recommended)

Mamba is faster than conda and better at resolving dependency conflicts.

1. **Install Mamba** (if not already installed):
   ```bash
   conda install -n base -c conda-forge mamba
   ```

2. **Create a Snakemake Environment**:
   ```bash
   mamba create -c conda-forge -c bioconda -n snakemake snakemake
   ```

3. **Activate the Environment**:
   ```bash
   mamba activate snakemake
   ```

### Using Conda

1. **Create a Snakemake Environment**:
   ```bash
   conda create -c conda-forge -c bioconda -n snakemake snakemake
   ```

2. **Activate the Environment**:
   ```bash
   conda activate snakemake
   ```

### Using Pip

If you prefer using `pip`, ensure you have Python 3.6 or higher installed. Then, run:

```bash
pip install snakemake
```

## Verification

After installation, verify by checking the Snakemake version:

```bash
snakemake --version
```

A successful installation will display the installed Snakemake version.

## Platform-Specific Notes

### macOS

* **Apple Silicon vs. Intel**: Make sure to download the Miniconda version that corresponds to your Mac's architecture (Apple Silicon or Intel).
* **zsh vs. bash**: macOS has used zsh as the default shell since macOS Catalina. If you are using bash, make sure to use the correct `conda init` command.
* **Path issues**: If conda is not being found after install and terminal restart, ensure that the miniconda3/bin folder is in your path. You can add it manually to your `.zshrc` or `.bash_profile` file.

## Additional Resources

* [Snakemake Documentation](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
* [Snakemake on PyPI](https://pypi.org/project/snakemake/)
* [Conda Documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html)

