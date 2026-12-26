# Gene expression in breast tumours and paired normal tissue (GSE15852)

**BS Final Year Project ()**

## Question
Which genes and pathways differ between breast tumour and normal tissue from the same patient?

## Data
- GEO: [GSE15852](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE15852), Affymetrix U133A microarray
- 43 tumour samples and 43 paired normal samples (43 patients)

## Steps
1. Load data with GEOparse
2. Match pairs by the patient code in the sample titles; log2 transform
3. Quality check (boxplot, PCA)
4. Quantile normalisation (limma)
5. One probe per gene (highest average expression): 12,548 genes
6. Paired analysis with limma (`~ patient + condition`)
7. Volcano plot and heatmap
8. Pathway over-representation with gseapy (GO BP 2023, Reactome 2022, KEGG 2021), using all tested genes as background

## Results
Significant = adjusted p < 0.05 and at least 2-fold change.

- 205 genes changed: 84 higher and 121 lower in tumour
- Higher in tumour: keratin genes such as KRT19, KRT18 and KRT7
- Lower in tumour: fat-related genes such as RBP4, CFD and LEP
- Pathways, higher in tumour: keratinization, intermediate filament organization, negative regulation of locomotion
- Pathways, lower in tumour: fat cell differentiation, PPAR signaling, lipid metabolism

![PCA](results/4_PCA_normalised.png)
![Volcano plot](results/5_volcano.png)
![Heatmap](results/6_heatmap.png)

## Limitations
- The differences may partly reflect different amounts of epithelial and fat cells in the samples
- Tumour subtypes were not analysed separately
- No laboratory validation

## Files
- `GSE15852_paired.ipynb`: full analysis
- `results/`: tables and figures

## Tools
Python (pandas 2.2.3, GEOparse 2.0.4, gseapy 1.3.2, scikit-learn, matplotlib, seaborn), R 4.5.3 (limma 3.68.5)

I used AI tools to help write the code and explanations. I ran the analysis in Google Colab.
