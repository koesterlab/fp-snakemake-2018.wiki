In Phase 3 soll ein Snakemake-Workflow implementiert werden, der einen gegebenen RNA-seq-Datensatz auf differentiell exprimierte Transkripte untersucht. 

# Gruppen

| Gruppe | Mitglieder |
| ------ | ---------- |
| 1      | Jana, Antonie, Sophie, Ludmila |
| 2      | Ole, Dennis, Hatim, Joel |
| 3      | Matthias, Chralotte, Jin |
| 4      | Tobias, Timo, Lebatt |

# Milestones
Die Liste kann je nach Fortschritt der Gruppen noch erweitert werden.

## Einlesen von Sample-Informationen mit Pandas.

Der sample-sheet hat eine Zeile pro Sample, mit den Spalten name, fq1, fq2. Alle weiteren Spalten beschreiben Variablen für die Differentielle Expressionsanalyse.

## Transkriptexpressionen quantifizieren mit Kallisto.

Um kKmpatibilität mit Sleuth herzustellen, sollte folgendes Environment verwendet werden:
```
channels:
  - conda-forge
  - bioconda
dependencies:
  - kallisto =0.44
  - hdf5 =1.8.17
```

## Differentielle Expressionsanalyse mit Sleuth.

Um Kompatibilität mit Kallisto herzustellen, sollte folgendes Environment verwendet werden:
```
channels:
  - conda-forge
  - icm-iconics
  - bioconda
dependencies:
  - r-sleuth =0.30
  - bioconductor-rhdf5lib =1.4
  - bioconductor-rhdf5 =2.26
```

## Boxenplots der (normalisierten) Counts aller Samples

### Tool
[Seaborn](https://seaborn.pydata.org/generated/seaborn.boxenplot.html#seaborn.boxenplot)

### Beispiel
![](http://genomicsclass.github.io/book/pages/figure/normalization-unnamed-chunk-13.png)

## p-value Histogramm

### Tool
[Seaborn](https://seaborn.pydata.org/generated/seaborn.distplot.html#seaborn.distplot)

### Beispiel
![](http://varianceexplained.org/figs/2014-12-15-interpreting-pvalue-histogram/reg_pvalues-1.png)

## Stripchart der top20 differentiell exprimierten Gene.

Die x-Achse stellt die Expression da. Jede Zeile auf der y-Achse entspricht einem Transcript. Jeder Punkt repräsentiert ein Sample. Die Punkte sollten nach Condition unterscheidbar sein (Marker-Style oder Farbe).

### Tool
[Seaborn](https://seaborn.pydata.org/generated/seaborn.stripplot.html#seaborn.stripplot)

### Beispiel
Vorsicht der unten stehende Plot zeigt zwar ein Stripchart, aber nicht zu differentiellen Transcriptexpressionen. Deswegen brauchen die Achsenbeschriftungen nicht beachtet werden.

![](http://www.bioscirep.org/content/ppbioscirep/38/5/BSR20171716/F2.large.jpg?width=800&height=600&carousel=1)

## Volcano-Plot von q-values vs. beta-values.

### Tool
[Seaborn](https://seaborn.pydata.org/generated/seaborn.scatterplot.html#seaborn.scatterplot)

### Beispiel
![](http://4.bp.blogspot.com/-EYZaDwXO8UE/U4ZKg4l72fI/AAAAAAABIO0/BLZk-ZXaFsw/s1600/Rplot.png)

## Principal Component Analysis (PCA) der Samples über den Transkriptexpressionen 

### Tool
[scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html).

### Beispiel
![](https://scikit-learn.org/stable/_images/sphx_glr_plot_pca_vs_lda_0011.png)

## t-SNE-Analysis der Samples über den Transcriptexpressionen 

### Tool
[scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html).


## Unsupervised clustering und Darstellung als Heatmap 
Darstellung von Informationen über Samples und Transcripte/Gene als Heatmap-Annotationen (separate, farbkodierte Spalten oder Zeilen).

### Tool
[ComplexHeatmap](https://bioconductor.org/packages/release/bioc/html/ComplexHeatmap.html). 

### Beispiel
![](https://els-jbs-prod-cdn.literatumonline.com/cms/attachment/b429cda5-0cf3-4409-8ecc-886902c029c8/gr1.jpg)

## Gene Ontology und Pathway enrichment analysis 

### Tool
[GAGE](https://bioconductor.org/packages/release/bioc/html/gage.html).

### Beispiel
![](http://1.bp.blogspot.com/-B2RpdsObR2c/VmHPdH95nrI/AAAAAAACcKI/2LnZWbxPPu0/s1600/hsa04142.pathview.png)

## Fusion gene detection und Visualisierung

### Tool
[Pizzly](https://github.com/pmelsted/pizzly).



# Bemerkungen

* Einige Schritte laufen für jedes Sample, einige über alle Samples. Macht euch dies für jeden Schritt im vorhinein klar.
* In eckigen Klammern finden sich Vorschläge für Pakete die benutzt werden können um die Schritte zu implementieren.
* Bis auf 1. sollte jeder Schritt in Form von (mind.) einer Snakemake-Regel implementiert werden.
* Sofern Skriptsprachen wie R oder Python verwendet werden, soll die Regel auf ein Skript verweisen (mit Hilfe der [script-directive](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html#external-scripts)).
* Jede Regel soll auf ein [Conda-Environment verweisen](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#integrated-package-management) welches die benötigte Software definiert.
* Der Aufbau des Workflows sollte sich nach der [Best-Practice-Struktur](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#distribution-and-reproducibility) richten.
* Zur Erinnerung: Sleuth berechnet Effektgrößen (beta-values), die die Stärke einer differentiellen Expression beschreiben, sowie einen p-Wert (p-value) der beschreibt ob der Effekt signifikant ist. Da dies für sehr viele Transkripte passiert, müssen die p-values für multiples Testen korrigiert werden. Das Resultat sind sogenannte q-values, die beschreiben wie sicher man sein kann, dass das der Effekt keine falsche Beobachtung ist.

# Testdaten

Es empfiehlt sich möglichst früh Travis CI aufzusetzen. Dazu ist ein kleiner Testdatensatz sinnvoll, der sich [hier](https://github.com/snakemake-workflows/ngs-test-data) findet. Ein Beispiel für einen vollständigen Snakemake-Workflow mit Travis-CI-basierten Tests findet sich [hier](https://github.com/snakemake-workflows/dna-seq-gatk-variant-calling).

# Beispieldaten
Zusätzlich zu den minimalen Testdaten, sollte der Workflow regelmäßig (aber außerhalb von Travis) auf den echten Beispieldaten aus dem Sleuth-Tutorial ausgeführt werden. Diese finden sich unter `/home/fp5-ws18/data`.

* Dort findet sich ein sample sheet `samples.tsv` welches auf die entsprechenden FASTQ-Dateien verweist. Dieses könnt ihr direkt verwenden, da es absolute Pfade zu den FASTQ-Dateien definiert. 
* Des weiteren gibt es dort bereits einen Kallisto-Index `homo_sapiens_transcriptome.idx` für das gesamte menschliche Transkriptom, den ihr direkt aus eurem Workflow benutzen könnt (er wäre zu groß für eure Home-Verzeichnisse).