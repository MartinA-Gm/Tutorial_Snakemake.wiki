# First version has to be modified

> Pour l'explication du squelette d'un snakefile, nous nous baserons sur l'exemple 1 présenté dans le wiki [création-workflow-snakemake](https://github.com/Antoine2596/Hackathon_LMMM/wiki/Snakemake%E2%80%90workflow%E2%80%90creation) et dans le cours Ecampus

# Explication du squelette d'un snakefile

## Rule

`rule` est un mot-clé qui définit une étape dans Snakemake.
La relation entre les règles est déterminée par leurs fichiers d’entrée et de sortie.
Les fichiers d'entrée/sortie sont des fichiers spécifiques.
La première règle est appelée `all` par convention et représente la dernière étape du workflow.
Elle n’a donc pas de sortie, et son entrée correspond au résultat final attendu du pipeline.

```
rule all:
    input:
        "stats/A.txt"

rule count:
    input: "A.fastq"
    output: "stats/A.txt"
    shell: "wc A.fastq > stats/A.txt"
```
## Création d'un DAG

Pour générer une image représentant votre workflow, y compris tous les échantillons :
`snakemake -s Snakefile --dag | dot -Tpng -o dag.png`

Si vous avez de nombreux échantillons, le DAG peut être trop complexe. Une représentation simplifiée, appelée `rulegraph`, montre uniquement les règles (sans afficher le DAG complet avec tous les échantillons) :
`snakemake -s Snakefile --rulegraph | dot -Tpng -o rg.png`

## Les 'wildcards'

Jusqu'à présent, nous avons utilisé un seul échantillon et fixé son nom en dur dans le code, ce qui n'est pas très pratique. Pour paralléliser le workflow, Snakemake propose un mécanisme efficace : les wildcards (jokers).
```
samples = ['A', 'B']
rule all:
    input:
        "stats/A.txt", "stats/B.txt"
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    shell: "wc {input} > {output}"
```
Avec des centaines de fichiers, nous devrions utiliser la fonction `expand` : 

```
samples = ['A', 'B']
rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    shell: "wc {input} > {output}"
```
## Finalisation du workflow d'exemple

Finalisons le pipeline avec une commande shell correcte : 

```
samples = ['A', 'B']
rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    shell:
        """
        wc {input} | awk 'END {{print $1 / 4}}' > {output}
        """
```
Notez la duplication des accolades. La syntaxe réelle d'awk n'utilise qu'une seule accolade. 
Dans Snakemake, puisque l'accolade fait partie de la syntaxe, elle doit être échappée (dupliquée).


## Utilisation de python

Plutot que d'utiliser Shell pour mes commandes, il est possible d'utiliser Python.
Utiliser Python dans une règle est très simple : remplacez `shell` par le mot-clé `run`.

```
samples = ['A', 'B']
rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    run:
        count = 0
        with open(input[0], 'r') as fin:
            for line in fin.readlines():
                count += 1
        with open(output[0], "w") as fout:
            N = int(count / 4)
            fout.write("{}".format(N))
```

Si votre code est complexe, vous pouvez utiliser un script externe : 

```
samples = ['A', 'B']
rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)
rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    script: "script.py"
```

Dans le script, vous devez utiliser l'espace de noms snakemake : 

```
count = 0
with open(snakemake.input[0], 'r') as fin:
    for line in fin.readlines():
        count += 1
with open(snakemake.output[0], "w") as fout:
    N = int(count / 4)
    fout.write("{}".format(N))
```

## Onsuccess

L'option `onsuccess` est une étape optionnelle dans Snakemake que tu peux utiliser pour exécuter du code Python après que toutes les règles ont été complétées avec succès. C’est idéal pour générer des rapports, résumer les résultats, ou signaler des points d’attention.

```
samples = ['A', 'B']

rule all:
    input:
        expand("stats/{sample}.txt", sample=samples)

rule count:
    input: "{sample}.fastq"
    output: "stats/{sample}.txt"
    script: "script.py"

onsuccess:
    # Ce code Python s'exécute lorsque toutes les règles ont été exécutées avec succès
    import glob
    with open("out.html", "w") as fout:
        filenames = glob.glob("stats/*.txt")
        for filename in filenames:
            with open(filename, "r") as res_file:
                res = res_file.read()
            fout.write(f"{filename}: {res}<br>")
```
Ici, l'option `onsuccess` crée un fichier out.html qui liste les résultats de chaque échantillon en affichant le nom du fichier et son contenu. Ce fichier peut être ouvert dans un navigateur pour une vue d'ensemble rapide des résultats.

> Pour plus de détails, voir le wiki [Advanced-snakemake](https://github.com/Antoine2596/Hackathon_LMMM/wiki/Advanced%E2%80%90Snakemake)