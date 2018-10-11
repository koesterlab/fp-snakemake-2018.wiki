# Fachprojekt Reproduzierbare Datenanalyse mit Snakemake am Beispiel der Bioinformatik

In der Bioinformatik, aber auch in vielen anderen Wissenschaftszweigen spielt
heutzutage die Analyse von großen Datenmengen eine wichtige Rolle.
Um reproduzierbare und verlässliche Ergebnisse zu erhalten müssen drei Dimensionen
beachtet werden.
Erstens bedarf es einer formalen Beschreibung einer Datenanalyse, welche
automatisiert ausführbar sein muss und dokumentiert aus welchen Schritten die
Analyse besteht und welche Parameter verwendet wurden.
Zweitens muss eine Datenanalyse skalierbar sein, dass heißt sie muss ohne Modifikation
gegebene Resourcen in unterschiedlichen Umgebungen (Workstation, Server,
Cluster, Grid, Cloud) effizient Nutzen können.
Drittens muss sie portierbar sein, dass heißt sie muss ohne großen Aufwand
auf einem neuen, nicht speziell vorbereiteten System lauffähig sein.

Mit [Snakemake](https://snakemake.readthedocs.io) steht ein sehr erfolgreiches
System zur Verfügung welches alle drei oben genannten Anforderungen umsetzt.
Ziel des Fachprojekts ist, in Kleingruppen mit Hilfe von Snakemake Referenzimplementierungen
für typische Datenanalysen aus der Bioinformatik zu erstellen.
Dabei werden zusätzlich zu zentralen Datenanalyse-Paradigmen allgemeine
Fähigkeiten aus den Bereichen Linux-Kommandozeile, Python, R und Visualisierung
erlernt. Außerdem werden zentrale Themen der Bioinformatik aufgegriffen
und vertieft.

# Plan
Das Fachprojekt ist in vier Phasen gegliedert.

## Phase 1
**Erlernen von Snakemake**: Die Teilnehmer lernen den Umgang mit Snakemake Anhand von praktischen Übungen.

## Phase 2
**Erarbeiten von relevanten Themen**: Die Teilnehmer erarbeiten relevante Themen in Kleingruppen und stellen sich diese gegenseitig vor.

## Phase 3

**Implementierung eines Bioinformatik-Workflows**: Die Teilnehmer implementieren eine Bioinformatik-Datenanalyse mit Hilfe von Snakemake.

# Details

## Phase 2:

Vortragsthema | Material | Gruppe
------------- | -------- | ------
Transkriptquantifizierung mit Kallisto (Methodik und Nutzung)      | [1](https://www.nature.com/articles/nbt.3519) | 
Differentielle Expressionsanalyse mit Sleuth (Methodik und Nutzung) | [1](https://www.nature.com/articles/nmeth.4324), [2](https://en.wikipedia.org/wiki/Likelihood-ratio_test) |
Python, Pandas, Matplotlib, Seaborn | [1](https://python.org), [2](https://pandas.pydata.org), [3](https://matplotlib.org), [4](https://seaborn.pydata.org) |
R, ggplot2, dplyr | [1](http://r-project.org/), [2](https://ggplot2.tidyverse.org/), [3](https://dplyr.tidyverse.org) |
Git, Github, Travis CI | [1](https://github.com), [2](https://travis-ci.org) |


