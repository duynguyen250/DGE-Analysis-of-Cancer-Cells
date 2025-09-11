# Differential Gene Expression Analysis of Various Cancer Cell Lines

Link to dataset: [https://www.kaggle.com/datasets/alexandervc/scrnaseq-collection-of-cancer-cell-lines]

## Description of the Dataset

The data comes from Kaggle containing single-cell RNA sequencing (scRNA-seq) data
from a collection of 43 distinct cancer cell lines with 17 unique types of cancer. For each of the
43 cell lines, there are associated UMI, CPM, and H5AD files. In this project, we will use the
UMI data CSV text files. Each UMI file represents cell lines of a specific cancer type in which a
column represents a cell and row represents a gene. Each cell represents the raw count. The
number of cells of UMI data ranges from 300 to 1815 and contains 30314 similar genes.
  

## Methodologies
In this paper, we tackled two questions namely:
1. How different are the most highly expressed genes and pathway between cancer of
similar types (Central Nervous System, Large Intestine, and Lung)?
2. How different is the specified cancer pathways expressed differently between cancer of
different types?

Question 1 is answered using UMAP on cell lines of a the same type of cancer. Then through differential gene expression, we identified the top ten most higly expressed genes. Using these genes, we then performed enrichment analysis
to determine the pathways. 

Question 2 is answered using UMAP on cell lines of all cancer cell lines. Through UMAP we want to identify cell lines in a cluster and their common pathways.

   
Please refer to the Rmarkdown named "[Final Project.Rmd](https://github.com/duynguyen250/DGE-Analysis-of-Cancer-Cells/blob/main/Final%20Project.Rmd)" for more detailed on the analysis of question 1.

Please refer to the Rmarkdown named "[Final Project Q2.Rmd](https://github.com/duynguyen250/DGE-Analysis-of-Cancer-Cells/blob/main/Final%20Project%20Q2.Rmd)" for more detailed on the analysis of question 2.

Please refer to the PDF file named "[Final Report.pdf](https://github.com/duynguyen250/DGE-Analysis-of-Cancer-Cells/blob/main/Final%20Report.pdf)" for comprehensive details of the project.

## Authors

* **Duy Nguyen**



