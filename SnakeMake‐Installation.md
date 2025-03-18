# Installation de Snakemake sur macOS

Ce guide vous explique comment installer Snakemake sur macOS, en utilisant Conda.

> Documentation SnakeMake : [https://snakemake.readthedocs.io/en/stable/getting_started/installation.html](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

> Snakemake is available on [PyPi](https://pypi.org/project/snakemake/) as well as through [Conda](https://conda.pydata.org/) and also from source code. You can use one of the following ways for installing Snakemake.

## Vérification de Conda

Tout d'abord, vérifions si Conda est déjà installé :
```
$ conda --version
```
Si vous obtenez un message d'erreur indiquant que `conda: command not found`, vous devez installer Conda.

## Installation de Conda (Miniconda)

L'installation conda ne sera pas traité dans ce wiki. Veuillez vous référez à la documentation.

> Documentation Conda: [https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html)


## Installation de Snakemake

1. Créer un environnement Conda pour Snakemake : 
```
conda create -c conda-forge -c bioconda -n snakemake snakemake
```
Cette commande crée un nouvel environnement appelé snakemake et y installe Snakemake ainsi que ses dépendances.

2. Activer l'environnement Snakemake : 
```
conda activate snakemake
```
Votre prompt devrait maintenant indiquer que vous êtes dans l'environnement snakemake.


3. Vérifier l'installation de Snakemake :

```
snakemake --help
```
Si Snakemake est installé correctement, vous verrez les options de la commande.

## Utilisation et Désactivation

* Pour utiliser Snakemake, assurez-vous que l'environnement snakemake est activé.

* Pour désactiver l'environnement et revenir à votre environnement de base, exécutez :
```
conda deactivate
```

## Notes importantes pour macOS

* Apple Silicon vs. Intel : Assurez-vous de télécharger la version de Miniconda qui correspond à l'architecture de votre Mac (Apple Silicon ou Intel).
* zsh vs. bash : macOS utilise zsh comme shell par défaut depuis macOS Catalina. Si vous utilisez bash, assurez-vous d'utiliser la bonne commande conda init.
* Path issues: If conda is not being found after install and terminal restart, ensure that the miniconda3/bin folder is in your path. You can add it manually to your .zshrc or .bash_profile file.

