## Overview
Snakemake is a workflow management system that requires proper installation to function effectively. The recommended installation method is via Conda or Mamba, which also facilitate the management of workflow dependencies.

## Prerequisites:
Before installing Snakemake, ensure you have the following:
* "Conda-based Python Distribution: It's essential to have a Conda-based Python3 distribution installed. The recommended choice is Miniforge, which provides the required Python and Conda commands." (Source: [Documentation-Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html))
* Mamba (Optional but Recommended): Mamba is a faster alternative to Conda's default package manager. If you're using a Conda distribution other than Mambaforge, you can install Mamba with:
`conda install -n base -c conda-forge mamba`

## Installation Steps:

### Installation using Mamba
Mamba is faster that conda and is better at resolving conflict with dependencies.

1. **Install Mamba:** 

If not already installed, add Mamba to your Conda setup:

```conda install -n base -c conda-forge mamba```

2. **Create a Snakemake Environment:**

It's best practice to use isolated environments:

`mamba create -c conda-forge -c bioconda -n snakemake snakemake`

3. **Activate the Environment:**

Before using Snakemake, activate the environment:

`mamba activate snakemake`

### Installation using Conda
Conda is well known and is easily usable by new users/developers.

1. **Créer un environnement Conda pour Snakemake :** 
```
conda create -c conda-forge -c bioconda -n snakemake snakemake
```
Cette commande crée un nouvel environnement appelé snakemake et y installe Snakemake ainsi que ses dépendances.

2. **Activer l'environnement Snakemake :** 
```
conda activate snakemake
```
Votre prompt devrait maintenant indiquer que vous êtes dans l'environnement snakemake.

### Installation using Pip
If you prefer using `pip`, ensure you have Python 3.6 or higher installed. Then, run:

`pip install snakemake`

### Verification
After installation, verify by checking the Snakemake version: 

`snakemake --version`

A successful installation will display the installed Snakemake version.

## Additional Resources:

Documentation SnakeMake : [https://snakemake.readthedocs.io/en/stable/getting_started/installation.html](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

Snakemake is available on [PyPi](https://pypi.org/project/snakemake/) as well as through [Conda](https://conda.pydata.org/) and also from source code.

Documentation Conda: [https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html)


## Important Notes for macOS

* **Apple Silicon vs. Intel:** Make sure to download the Miniconda version that corresponds to your Mac's architecture (Apple Silicon or Intel).
* **zsh vs. bash:** macOS has used zsh as the default shell since macOS Catalina. If you are using bash, make sure to use the correct `conda init command`.
* **Path issues:** If conda is not being found after install and terminal restart, ensure that the miniconda3/bin folder is in your path. You can add it manually to your .zshrc or .bash_profile file.

