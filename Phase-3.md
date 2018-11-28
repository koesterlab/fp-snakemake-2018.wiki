In Phase 3 soll ein Snakemake-Workflow implementiert werden, der einen gegebenen RNA-seq-Datensatz auf differentiell exprimierte Transkripte untersucht.

# Milestones

1. Einlesen des Sample-Sheets mit Pandas.
2. Transkriptexpressionen quantifizieren mit Kallisto.
3. Differentielle Expressionsanalyse mit Sleuth.
4. Ausgabe der differentiellen Expressionsanalyse als Tabelle.
5. Volcano-Plot von q-values vs. beta-values.
5. Principal Component Analysis (PCA) der Samples über den Transkriptexpressionen [[scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)).
6. t-SNE-Analysis der Samples über den Transcriptexpressionen [[scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html)].
7. Unsupervised clustering und Darstellung als Heatmap [[ComplexHeatmap](https://bioconductor.org/packages/release/bioc/html/ComplexHeatmap.html)]. Darstellung von Informationen über Samples und Transcripte/Gene als Heatmap-Annotationen (separate, farbkodierte Spalten oder Zeilen).
8. Gene Ontology und Pathway enrichment analysis [[GAGE](https://bioconductor.org/packages/release/bioc/html/gage.html)].
9. Fusion gene detection [[Pizzly](https://github.com/pmelsted/pizzly)].

Die obige Liste kann je nach Fortschritt der Gruppen noch erweitert werden.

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