##Erica's Contribution:
# R and Differential Gene Expression Analysis

## Overview


R is commonly used in bioinformatics to analyze gene-expression data. Differential gene expression analysis compares gene-expression levels between groups to identify genes that are significantly upregulated or downregulated.


For Mini Project 2, the comparison was between tumor and control samples:


- Tumor samples: BC-PT1, BC-PT2, and BC-PT3
- Control samples: PN1, PN2, and PN3


## Required R Packages


```r
library(edgeR)
library(limma)
library(tidyverse)
library(ggrepel)
library(pheatmap)


## Install packages only once:
install.packages(c("tidyverse", "ggrepel", "pheatmap"))


if (!requireNamespace("BiocManager", quietly = TRUE)) {
 install.packages("BiocManager")
}


BiocManager::install(c("edgeR", "limma"))


##Load packages each time RStudio is opened:
library(edgeR)
library(limma)
library(tidyverse)
library(ggrepel)
library(pheatmap)


##Checking the Working Directory
##R must be in the folder containing the count file.


getwd()
list.files()
list.files(pattern = "GSE351089")


##If necessary, set the working directory:
setwd("~/Desktop/Bioinformatics/myminiproject2")


## import the Count Matrix; The filename must match exactly.
count_file <- "GSE351089_gene_counts_matrix.txt"


counts_table <- read.delim(
 count_file,
 header = TRUE,
 stringsAsFactors = FALSE,
 check.names = FALSE
)


head(counts_table)
dim(counts_table)
colnames(counts_table)




##Creating the Sample Information ; The sample information must match the order of the count-matrix columns.
sample_info <- data.frame(
 sample = c("BC-PT1", "BC-PT2", "BC-PT3", "PN1", "PN2", "PN3"),
 condition = factor(
   c("tumor", "tumor", "tumor",
     "control", "control", "control"),
   levels = c("control", "tumor")
 )
)


rownames(sample_info) <- sample_info$sample


sample_info




##Always verify the sample order:
colnames(counts_matrix)
rownames(sample_info)


##Filtering and Normalization
##Filtering removes genes with extremely low counts and reduces noise.
dge <- DGEList(
 counts = counts_matrix,
 samples = sample_info
)


keep <- filterByExpr(
 dge,
 group = sample_info$condition
)


dge_filtered <- dge[keep, , keep.lib.sizes = FALSE]


dge_filtered <- calcNormFactors(dge_filtered)




##Creating the Design Matrix
design <- model.matrix(
 ~ condition,
 data = sample_info
)


print(design)
colnames(design)




## for this example specifically, control is the reference group, the coefficient of interest is:
conditiontumor




##Save the design matrix:
write.csv(
 design,
 "GSE351089_step8_design_matrix.csv",
 row.names = TRUE
)


##Voom Quality Weights
##This produces the voom quality-weight plot.
voom_quality <- voomWithQualityWeights(
 dge_filtered,
 design = design,
 normalize.method = "none",
 plot = TRUE
)


##Fitting the Model
fit <- lmFit(
 voom_quality,
 design
)


fit <- eBayes(
 fit,
 robust = TRUE
)


colnames(fit$coefficients)




##Differential-Expression Summary Table
DE_tests <- decideTests(
 fit,
 coef = "conditiontumor",
 adjust.method = "BH",
 p.value = 0.05
)


DE_summary_table <- data.frame(
 result = c(
   "Downregulated",
   "Not significant",
   "Upregulated"
 ),
 number_of_genes = c(
   sum(DE_tests[, "conditiontumor"] == -1),
   sum(DE_tests[, "conditiontumor"] == 0),
   sum(DE_tests[, "conditiontumor"] == 1)
 )
)


print(DE_summary_table)


write.csv(
 DE_summary_table,
 "GSE351089_step12_DE_summary_table.csv",
 row.names = FALSE
)


##Top 10 Differentially Expressed Genes
top10_genes <- topTable(
 fit,
 adjust.method = "BH",
 coef = "conditiontumor",
 number = 10,
 sort.by = "P"
)


top10_genes$gene_id <- rownames(top10_genes)


write.csv(
 top10_genes,
 "GSE351089_step13_top10_genes.csv",
 row.names = FALSE
)


##Complete Results Table
##Step 14 contains results for all genes, including genes that are not statistically significant.
all_genes <- topTable(
 fit,
 adjust.method = "BH",
 coef = "conditiontumor",
 p.value = 1,
 number = Inf,
 resort.by = "P"
)


all_genes$gene_id <- rownames(all_genes)


all_genes <- all_genes[
 , c("gene_id", setdiff(names(all_genes), "gene_id"))
]


head(all_genes, 10)
dim(all_genes)


write.csv(
 all_genes,
 "GSE351089_step14_all_genes_results.csv",
 row.names = FALSE
)


##Common Errors:


##Count file not found; The filename in the R script must exactly match the filename in the folder.
getwd()
list.files()




##Package not found
install.packages("package_name")
library(package_name)


##Coefficient not found
## Check the coefficient name; Use the exact name shown in the output.
Use the exact name shown in the output.


##Plots do not appear
If a plot is stored as an object, use:
print(plot_object)


## Interpreting the Results Columns

When you run `topTable()`, the output columns mean:

| Column | Meaning |
|--------|---------|
| `logFC` | Log2 fold change — positive = upregulated in tumor, negative = downregulated |
| `AveExpr` | Average log2 expression across all samples |
| `t` | t-statistic from the linear model |
| `P.Value` | Raw p-value |
| `adj.P.Val` | P-value adjusted for multiple testing (Benjamini-Hochberg) — use this one |
| `B` | Log-odds that the gene is differentially expressed |

---

## Quality Control — Library Size Barplot

Check that library sizes are roughly similar across samples before analysis.

```r
barplot(
  dge$samples$lib.size / 1e6,
  names.arg = colnames(dge),
  las = 2,
  col = c(rep("tomato", 3), rep("steelblue", 3)),
  ylab = "Library size (millions)",
  main = "Library Sizes per Sample"
)
```

---

## Quality Control — MDS Plot

An MDS plot checks whether samples cluster by condition. Tumor and control samples should separate clearly.

```r
plotMDS(
  dge_filtered,
  col = c(rep("tomato", 3), rep("steelblue", 3)),
  labels = colnames(dge_filtered),
  main = "MDS Plot — Tumor vs Control"
)
legend(
  "topright",
  legend = c("Tumor", "Control"),
  col = c("tomato", "steelblue"),
  pch = 16
)
```

---

## Quality Control — Density Plot

Visualize log-CPM distributions before and after filtering.

```r
library(edgeR)

# Before filtering
logCPM_raw <- cpm(dge, log = TRUE)
plot(density(logCPM_raw[, 1]), main = "Log-CPM Density", xlab = "log-CPM")
for (i in 2:ncol(logCPM_raw)) lines(density(logCPM_raw[, i]), col = i)

# After filtering
logCPM_filtered <- cpm(dge_filtered, log = TRUE)
plot(density(logCPM_filtered[, 1]), main = "Log-CPM Density (Filtered)", xlab = "log-CPM")
for (i in 2:ncol(logCPM_filtered)) lines(density(logCPM_filtered[, i]), col = i)
```

---

## Volcano Plot

A volcano plot shows logFC on the x-axis and significance on the y-axis. Requires `ggplot2` and `ggrepel`.

```r
library(ggplot2)
library(ggrepel)

# Add significance labels
all_genes$significance <- "Not Significant"
all_genes$significance[all_genes$adj.P.Val < 0.05 & all_genes$logFC > 1]  <- "Upregulated"
all_genes$significance[all_genes$adj.P.Val < 0.05 & all_genes$logFC < -1] <- "Downregulated"

# Label top 10 genes
all_genes$label <- ifelse(all_genes$gene_id %in% top10_genes$gene_id, all_genes$gene_id, "")

ggplot(all_genes, aes(x = logFC, y = -log10(adj.P.Val), color = significance, label = label)) +
  geom_point(alpha = 0.6, size = 1.5) +
  geom_text_repel(size = 3, max.overlaps = 20) +
  scale_color_manual(values = c(
    "Upregulated"     = "tomato",
    "Downregulated"   = "steelblue",
    "Not Significant" = "grey60"
  )) +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed", color = "black") +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "black") +
  labs(
    title = "Volcano Plot — Tumor vs Control",
    x     = "Log2 Fold Change",
    y     = "-log10 Adjusted P-value",
    color = "Expression"
  ) +
  theme_minimal()
```

---

## Heatmap of Top DE Genes

A heatmap shows expression patterns of the top DE genes across all samples. Requires `pheatmap`.

```r
library(pheatmap)

# Get log-CPM values for top DE genes
top_gene_ids <- rownames(top10_genes)
logCPM_top   <- cpm(dge_filtered, log = TRUE)[top_gene_ids, ]

# Annotate columns by condition
col_annotation <- data.frame(
  Condition = sample_info$condition,
  row.names = rownames(sample_info)
)

pheatmap(
  logCPM_top,
  annotation_col  = col_annotation,
  scale           = "row",
  cluster_cols    = TRUE,
  cluster_rows    = TRUE,
  show_rownames   = TRUE,
  show_colnames   = TRUE,
  main            = "Top 10 DE Genes — Heatmap"
)
```

---

## MA Plot

An MA plot shows average expression (x) vs. log fold change (y). Points should be centered around 0.

```r
plotMA(fit, coef = "conditiontumor", main = "MA Plot — Tumor vs Control")
abline(h = 0, col = "red", lty = 2)
```

---

## Saving Plots

### Save as PNG
```r
png("volcano_plot.png", width = 1800, height = 1600, res = 200)
# paste your plot code here
dev.off()
```

### Save as PDF
```r
pdf("heatmap.pdf", width = 8, height = 6)
# paste your plot code here
dev.off()
```

### Save a ggplot object
```r
ggsave("volcano_plot.png", plot = last_plot(), width = 8, height = 6, dpi = 300)
```

---

## Gene Annotation with biomaRt

The results table uses gene IDs. This adds human-readable gene symbols.

```r
# Install if needed:
# BiocManager::install("biomaRt")
library(biomaRt)

mart <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")

annotation <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol", "description"),
  filters    = "ensembl_gene_id",
  values     = all_genes$gene_id,
  mart       = mart
)

# Merge annotation with results
all_genes_annotated <- merge(
  all_genes,
  annotation,
  by.x = "gene_id",
  by.y = "ensembl_gene_id",
  all.x = TRUE
)

head(all_genes_annotated)

write.csv(
  all_genes_annotated,
  "GSE351089_all_genes_annotated.csv",
  row.names = FALSE
)
```

---

## GO Enrichment Analysis

After identifying DE genes, GO analysis finds which biological processes are enriched.

```r
# Install if needed:
# BiocManager::install("clusterProfiler")
# BiocManager::install("org.Hs.eg.db")
library(clusterProfiler)
library(org.Hs.eg.db)

# Get significantly upregulated genes
sig_genes <- all_genes$gene_id[all_genes$adj.P.Val < 0.05 & all_genes$logFC > 1]

# Run GO enrichment
go_results <- enrichGO(
  gene          = sig_genes,
  OrgDb         = org.Hs.eg.db,
  keyType       = "ENSEMBL",
  ont           = "BP",          # Biological Process
  pAdjustMethod = "BH",
  pvalueCutoff  = 0.05
)

# View results
head(as.data.frame(go_results))

# Dot plot
dotplot(go_results, showCategory = 15, title = "GO Biological Process Enrichment")

# Save results
write.csv(as.data.frame(go_results), "GO_enrichment_results.csv", row.names = FALSE)
```

---

## Reproducibility — Session Info

Always save session info at the end of your script so you can report exact package versions.

```r
sessionInfo()

# Or save it to a file:
writeLines(capture.output(sessionInfo()), "session_info.txt")
```

---

## Additional Common Errors

### Sample order mismatch
The column order of the count matrix must exactly match the row order of `sample_info`.
```r
# Check they match:
all(colnames(counts_matrix) == rownames(sample_info))
# Should return TRUE — if FALSE, reorder one of them
```

### Factor levels not set correctly
If your reference group is wrong, logFC will be flipped.
```r
# Check levels — the first level is the reference:
levels(sample_info$condition)
# Should show: "control" "tumor"

# Fix if needed:
sample_info$condition <- relevel(sample_info$condition, ref = "control")
```

### Object not found after closing RStudio
R does not auto-save objects between sessions. Re-run the full script from the top each time.

### Warning: "Partial NA coefficients"
Usually caused by genes with zero variance. These are automatically excluded by `eBayes()` — not an error.


## Checking Objects

ls() - List objects in the environment
class(object_name) - Show the object type
str(object_name) - Show the structure of an object
head(object_name) - Show the first six rows
tail(object_name) - Show the last six rows
dim(object_name) - Show the number of rows and columns
names(object_name) - Show the names of elements or columns

Example: head(object_name, 10) - Show the first 10 rows
## Assigning Values to Objects

Use <- to assign information to an object.

number <- 25
name <- "sample1"

The object can be used later:

number + 5
name

Use descriptive object names:
- sample_information
- count_matrix
- analysis_results

Avoid unclear names such as x, data1, or thing.

## Common Data Types

numeric - Numbers
character - Text
logical - TRUE or FALSE values
factor - Categorical information
data.frame - Data organized into rows and columns

Example:

number <- 10
text <- "hello"
logical_value <- TRUE

We can use class() to check the data type of an object.

Example:

class(number)
class(text)
class(logical_value)
