# **(First Version - To Be modified)**

> Le tutoriel suivant nécessite d'avoir snakemake installé

Snakemake permet de réaliser des workflows structurés et reproductibles. Un workflow est représenté par un **graphe dirigé acyclique** (DAG), ce qui signifie qu'il suit un sens unique sans boucle infinie. Snakemake offre également la possibilité d’exécuter des étapes en parallèle pour optimiser le traitement.

> Dans cet exemple, nous allons créer un workflow inspiré de celui vu en cours.

# Première étape : Préparer les commandes shell souhaitées

Ici, nous souhaitons effectuer un mapping de plusieurs séquences. Les commandes shell nécessaires sont les suivantes :

```
# Créer un répertoire
mkdir -p mapped_sample

# Construire l'index de la séquence de référence
bwa index phiX174.fa

# Effectuer le mapping sur les deux fichiers FastQ en entrée
bwa mem phiX174.fa A.fastq.gz | samtools view -Sb - > A.bam
bwa mem phiX174.fa B.fastq.gz | samtools view -Sb - > B.bam
```

Pour automatiser ces commandes, nous les transformons en une boucle shell avec des variables :

```
#!/bin/sh
REF="phiX174.fa"
ODIR="mapped_sample"
SAMPLES=$(ls *.fastq.gz)

# Créer un répertoire
mkdir -p $ODIR

# Construire l'index de la référence
bwa index $REF

# Effectuer le mapping sur chaque fichier FastQ
for var in $SAMPLES; do
    TARGET=${var/.fastq.gz/.bam}
    bwa mem $REF $var | samtools view -Sb - > $ODIR/$TARGET
done
```

# Deuxième étape : Transformer en fichier Makefile

Une fois les commandes définies, nous les structurons en un fichier Makefile pour gérer les dépendances :

Avantages du Makefile :

* Gère automatiquement les dépendances entre les règles.
* Évite de relancer une tâche si le fichier cible existe déjà.

> Le Makefile est utile uniquement pour préparer et organiser les commandes de base, mais il n'est pas nécessaire dans une approche avec Snakemake.

J'adapte mon code dans un fichier makefile : 

```
SAMPLES = sampleA sampleB
ODIR = "mapped_sample"
FASTQS = $(patsubst %,%.fastq.gz,$(SAMPLES))
BAMS = $(patsubst %,$(ODIR)/%.bam,$(SAMPLES))
INDEX = phiX174.fa.bwt
REFERENCE = phiX174.fa

# Main rule
all: $(BAMS)

# bwa mapping
$(ODIR)/%.bam: %.fastq.gz $(INDEX) $(ODIR)
    bwa mem $(REFERENCE) $< | samtools view -Sb - > $@

$(ODIR):
    mkdir -p $(ODIR)

# bwa index
$(INDEX): $(REFERENCE)
    bwa index $<
```

# Troisième étape : Transformer en Snakefile

Nous adaptons maintenant notre Makefile en **Snakefile** pour exploiter la puissance de Snakemake.

Le Snakefile reprend la structure des règles, mais avec des fonctionnalités avancées de Snakemake :
* **Rules** : chaque règle décrit un ensemble de fichiers d’entrée, de sortie et de commandes.
* **Wildcards** : permettent de généraliser les règles et d’adapter les workflows pour différents fichiers en entrée.
* **Parallelisation** : Snakemake exécute automatiquement les étapes indépendantes en parallèle en fonction des dépendances du workflow.

> pour plus de détails sur le squelette du snakefile, consultez la page [construction-snakefile](https://github.com/Antoine2596/Hackathon_LMMM/wiki/Snakemake-construction-snakefile)

Nous avons donc pour finir un snakefile tel que le suivant : 

```
SAMPLES = ["sampleA", "sampleB"]

rule all:
    input: expand("mapped_sample/{sample}.bam", sample=SAMPLES)

rule bwa_index:
    input: "phiX174.fa"
    output: "phiX174.fa.bwt"
    shell: "bwa index {input}"

rule bwa_mapping:
    input:
        ref="phiX174.fa",
        index="phiX174.fa.bwt",
        fastq="{sample}.fastq.gz"
    output: "mapped_sample/{sample}.bam"
    shell:
        "bwa mem {input.ref} {input.fastq} | samtools view -Sb - > {output}"
```

# Exécution du workflow

Pour exécuter ce workflow, utilisez la commande suivante :

`snakemake --cores 1`

Vous pouvez augmenter le nombre de cœurs pour paralléliser davantage en fonction des ressources disponibles, par exemple `--cores 4` pour exécuter jusqu'à 4 règles en parallèle.

> Le fichier Snakemake doit être nommé `Snakefile` (sans extension) pour que Snakemake le reconnaisse automatiquement lorsque la commande snakemake est exécutée dans le même répertoire. Alternativement, si tu utilises un autre nom (comme workflow.smk par exemple), tu devras spécifier le nom du fichier en utilisant l'option -s, comme ceci : `snakemake -s workflow.smk`

## Options et extensions

Snakemake offre de nombreuses options pour personnaliser les workflows :

* **Logging** : capturez les informations de sortie et d’erreur de chaque règle dans un fichier de log.
* **Benchmarking** : ajoutez la directive benchmark pour suivre le temps et la mémoire utilisée pour chaque règle.
* **Conteneurs** : utilisez des conteneurs Singularity ou Docker pour assurer la reproductibilité de l’environnement logiciel.

## Avantages supplémentaires de Snakemake

* Reprise automatique en cas d’interruption : seules les étapes incomplètes ou modifiées seront relancées.
* Gestion des clusters : Snakemake peut exécuter des workflows sur des clusters de calcul en utilisant des systèmes de gestion de tâches tels que SLURM ou SGE.
* Modularité : les règles peuvent être externalisées et incluses depuis des fichiers séparés, facilitant la réutilisation du code entre différents workflows.
