# first version: has to be adapted to the topic
> Dans la page wiki [Snakemake-construction-snakefile](https://github.com/Antoine2596/Hackathon_LMMM/wiki/Snakemake%E2%80%90construction%E2%80%90snakefile), nous avons utilisé un workflow avec un script fait maison s’exécutant sur un seul thread. Dans l'exemple 2 du cours Ecampus, nous allons effectuer une vérification de la qualité (QC) des fichiers FastQ en entrée en utilisant l’outil standard FastQC. Cet outil prend un fichier `{sample}.fastq.gz` en entrée et génère deux fichiers de sortie : `{sample}_fastqc.html` et `{sample}_fastqc.zip`.

# Snakemake avancé

Dans cette page, nous allons explorer la construction d'un Snakefile en nous basant sur l'exemple 2 du cours Ecampus "Snakemake". Nous aborderons des concepts tels que la gestion des logs, le multithreading, l'utilisation de paramètres flexibles, et bien plus encore. 

Voici notre nouveau snakefile

```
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

> Il est important de noter qu'on a ici deux output. Pour y arriver il suffit de mettre une virgule entre les deux !! 💯 

## Gestion des logs

Lors de l'exécution du workflow précédent, l'outil **FastQC** affiche de nombreuses informations non essentielles à l'écran. Pour capturer ces sorties standard et d'erreur dans un fichier log, tu peux spécifier un champ `log` dans la règle. Cela permet de rediriger ces messages vers un fichier log dédié. Il est donc possible d'éviter de surcharger la console avec des informations non essentielles et centraliser les messages d'erreur et de progression pour chaque échantillon.

```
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

## Gestion du multithreading

Snakemake permet d'exécuter des chemins indépendants dans le DAG de tâches en parallèle grâce à l'option `--cores`, qui définit le nombre de coeurs à utiliser.

```
snakemake --cores 8
```

Ce paramètre répartit les tâches de manière à utiliser les coeurs disponibles. Cependant, il est aussi possible de spécifier le nombre de threads pour chaque règle individuellement.

Exemple d'une règle `fastqc ` avec spécification des threads :

```
rule fastqc:
    input:
        "BLA"
    output:
        "BLI"
    threads: 4
    shell:
        "fastqc -t {threads} {input} > {output}"
```

## Utilisation de Paramètres Flexibles

Certaines applications ou règles nécessitent des paramètres configurables pour adapter leur comportement. Dans Snakemake, on peut définir ces paramètres en utilisant le champ `params`, ce qui rend les règles plus flexibles et faciles à adapter.

Exemple de règle `fastqc ` avec des paramètres configurables :

```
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

> la partie suivante a été réalisé avec `chatgpt`

### Explication du Code

* **Paramètre `nogroup` :** Ici, le champ `params` définit `nogroup` comme un paramètre configurable. En fonction de sa valeur (True ou False), la commande FastQC est modifiée pour inclure ou non l'option `--nogroup`, qui affecte la façon dont FastQC organise les données de sortie.

* **Condition dans `run` :** La section `run` utilise une condition pour vérifier la valeur de `nogroup` et adapter la commande shell en conséquence.

En configurant des paramètres de cette manière, tu peux facilement modifier le comportement de la règle sans changer le code, simplement en ajustant la valeur de `nogroup`. Cela rend le workflow plus modulaire et adaptable aux besoins spécifiques.

> L’option `--nogroup` dans FastQC désactive le regroupement des séquences par qualité dans le rapport de sortie. Par défaut, FastQC regroupe les lectures ayant des scores de qualité similaires, ce qui est utile pour les ensembles de données très volumineux en réduisant la taille des graphiques et en accélérant l’analyse. En activant `--nogroup`, chaque score de qualité est affiché individuellement dans le rapport, ce qui peut donner un aperçu plus détaillé de la distribution des qualités pour chaque position de lecture, mais au prix de temps de calcul et de taille de fichier accrus.


## Benchmarking des Règles

Snakemake offre la possibilité de mesurer les performances des règles via la directive `benchmark`. Cette directive spécifie le fichier où les résultats de benchmarking sont enregistrés, ce qui est utile pour évaluer le temps d’exécution et l’utilisation des ressources d’une règle.

Il est également possible de répéter un benchmark plusieurs fois pour obtenir une moyenne ou pour des comparaisons de performances.

Exemple de configuration avec `benchmark` :

```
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

## Réutilisation de Règles et Inclusion de Fichiers Externes

Snakemake permet de réutiliser des règles existantes en les définissant dans des fichiers externes et en les incluant dans le Snakefile principal. Cette approche rend le workflow modulaire et facilite la gestion et la réutilisation de règles dans différents pipelines.

### Exemple de Réutilisation de Règles avec `include`

1. **Définition de la règle dans un fichier externe :** Crée un fichier externe, par exemple `rule.smk`, contenant la règle `test`.

```
# Contenu de rule.smk
rule test:
    input: "a.txt"
    output: "b.txt"
    run:
        with open(output[0], "w") as fout:
            fout.write("example")
```

2. **Inclusion de la règle dans le fichier principal :** Dans le Snakefile principal, utilise `include` pour importer la règle depuis le fichier `rule.smk`.

```
rule all:
    input: "b.txt"

include: "rule.smk"
```

## Wrappers

Des règles existantes peuvent être disponibles en ligne et pourraient être réutilisées pour remplacer la section `run`.

Prenons l'exemple de l'indexation d'un fichier BAM avec bamtools. Voici comment définir une règle en utilisant un wrapper :

```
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

### Utilisation des wrappers

Pour utiliser un wrapper dans Snakemake, vous pouvez spécifier un préfixe de wrapper. Cela permet à Snakemake de localiser et d'utiliser les wrappers disponibles en ligne ou dans un dépôt local.
* en ligne : `snakemake -s Snakefile --wrapper-prefix https://raw.githubusercontent.com/sequana/sequana-wrappers/
`
* en local : `snakemake -s Snakefile --wrapper-prefix git+file:local_repository
`


## Utilisation des conteneurs Singularity

Voici la partie qui nous intéresse le plus ! 

Pour utiliser des conteneurs Singularity, ajoutez le champ `container`.

```samples = ['A', 'B']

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

Pour exécuter le Snakefile en utilisant les conteneurs, ajoutez l'option `--use-singularity` :
```
snakemake -s Snakefile -c 1 --use-singularity
```