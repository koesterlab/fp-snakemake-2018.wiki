In Phase 3 soll ein Snakemake-Workflow implementiert werden, der einen gegebenen RNA-seq-Datensatz auf differentiell exprimierte Transkripte untersucht.
Folgendes muss implementiert werden:

1. Einlesen des Sample-Sheets mit Pandas.
2. Transkriptexpressionen quantifizieren mit Kallisto.
3. Differentielle Expressionsanalyse mit Sleuth.
4. Ausgabe der differentiellen Expressionsanalyse als Tabelle.
5. Principal Component Analysis (PCA) der Samples über den Transkriptexpressionen [(scikit-learn)[https://scikit-learn.org/stable/]).
6. t-SNE-Analysis der Samples über den Transcriptexpressionen [(scikit-learn)[https://scikit-learn.org/stable/]).
7. Unsupervised clustering und Darstellung als Heatmap [(ComplexHeatmap)[https://bioconductor.org/packages/release/bioc/html/ComplexHeatmap.html]].
8. Gene Ontology and Pathway enrichment analysis [(GAGE)[https://bioconductor.org/packages/release/bioc/html/gage.html]].
9. Fusion gene detection [(Pizzly)[https://github.com/pmelsted/pizzly]).