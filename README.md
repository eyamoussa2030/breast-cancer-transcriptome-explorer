# Breast Cancer Transcriptome Explorer

*Discovering gene-expression patterns in breast cancer*

**Live site:** https://eyamoussa2030.github.io/breast-cancer-transcriptome-explorer/

An interactive stand page for a bioinformatics project: what changes in the RNA of a breast tumour, and can gene activity alone recover the known cancer subtypes?

## What's on the site

- **Map of the samples (PCA):** each dot is one of 1,211 real samples, coloured by tumour/normal, PAM50 subtype or k-means cluster.
- **Gene explorer:** pick a gene (ESR1, ERBB2, MKI67…) and see its activity in normal tissue and in each subtype.
- **Mini-game "Up or down?":** guess whether a gene is more or less active in the tumour, then see the real answer from the data.
- **How the analysis was built:** the 7 steps, each with a small preview.

The page works on phones and has a stand mode (full screen, auto tour) and an English/French switch.

## Data

| Dataset | Source | Used for |
|---|---|---|
| `TCGA.BRCA.sampleMap/HiSeqV2` | TCGA, via [UCSC Xena](https://xenabrowser.net/) | Gene expression: 20,530 genes × 1,218 samples, bulk RNA-seq (Illumina HiSeq), log2(RSEM normalized count + 1) |
| `BRCA_clinicalMatrix` | TCGA, via UCSC Xena | PAM50 subtype of each sample (`PAM50Call_RNAseq`) |
| `MSigDB_Hallmark_2020` | MSigDB (Broad Institute), via [Enrichr](https://maayanlab.cloud/Enrichr/) | 50 Hallmark pathways for enrichment |

Samples kept: 1,097 primary tumours (barcode code `01`) and 114 normal breast tissues (`11`). 7 metastases (`06`) were excluded.

## Methods

1. **Load** the expression matrix and keep tumours and normal tissues.
2. **Filter** genes: keep a gene if its value is above 1 in at least 10% of samples → 18,218 genes.
3. **Select** the 2,000 most variable genes.
4. **PCA** on standardized values → PC1 15.1% + PC2 11.6% = 26.7% of variance.
5. **k-means** (k = 5) → one cluster holds all 114 normal tissues, another 137 of the 141 basal-like tumours (adjusted Rand index vs PAM50 = 0.42).
6. **Differential expression** tumour vs normal: Welch's t-test per gene, Benjamini–Hochberg correction, adjusted p < 0.05 and |log2 fold change| > 1 → 1,416 up, 2,806 down.
7. **Pathway enrichment** (hypergeometric test, background = 18,218 genes) → top hits: E2F targets (×5.2) and G2/M checkpoint (×4.9).

Tools: Python, pandas, NumPy, SciPy, scikit-learn.

## Limitations

- A learning project, **not a medical tool**.
- The data are already normalized; reference tools such as DESeq2 work on raw counts, so p-values here are approximate.
- Bulk RNA-seq: normal breast tissue contains more fat, which explains part of the down-regulated genes.
- Differences are associations, not causes.

## Files

- `index.html` — the whole site (data included), no install needed.
- `qr-code.png` — QR code to the live site, for posters.

## Author

Eya Moussa
