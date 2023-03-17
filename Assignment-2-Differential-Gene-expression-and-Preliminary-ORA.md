# 1. Differential Gene Expression

**Duration: Estimated 3 hours. Took 3 hours.**

**Objective: Differential gene expression analysis**

I conducted differential gene expression analysis on the dataset I used in the assignment 1. The dataset included bulk RNAseq data of Juvenile Myelomonocytic Leukemia(JMML) patients, healthy prenatal, healthy postnatal samples. I applied normalization on this dataset and defined the model design that differentiates JMML samples and control samples. With this model design, I calculated differential expression. From the MDS plot that I created in assignment 1, I suspected differential gene expression between JMML samples and control samples. Therefore, I chose the JMML condition for the factor in my model.

First, I created a MDS plot of RNAseq like the one in assignment 1. Then, I created a heatmap of RNAseq to visualize to get some ideas of differential gene expression. I calculated p-values of the differential gene expression between JMML samples and control samples. With the threshold p-value < 0.05, 5241 genes were expressed differentially significantly. By multiple hypothesis correction methods, the number of genes that were passed was less. For example, the number of genes that passed BH hypothesis method was 2250. Using MA plot, I showed the amount of differentially expressed genes. I highlighted the genes of interest as red. I visualized my top hits using a heatmap. The conditions clustered together. I could see some distinct contrast in some genes between JMML samples and control samples.

# 2. Thresholded over-representation analysis

**Duration: Estimated 3 hours. Took 3 hours.**

**Objective: Over-representation, set enrichment analysis on differentially expressed genes.**

I used edgeR::glmQLFit method to identify upregulated and downregulated set of genes. I chose this method because it was accessible through R packages. I used GO molecular function, GO cellular component and GO biological process as annotation data. The version of them was 2022-12-04. From the set enrichment analysis, 1043 genes were returned. The gene sets returned from the set enrichment analysis on upregulated genes and downregulated genes were different. In the whole genes analysis, the most significant biological terms were cytoplasm, protein binding, cytosol and immune system process. In upregulated genes analysis, similar biological terms were returned. In the downregulated genes, the most biological terms were regulation of cellular process, cytoplasm, anatomical structure morphogenesis. Overall, many significant molecular function, cellular component and biological process by the analysis.

# 3. Interpretation

The genes expressed differentially between JMML and control samples included the oncogenes of JMML, known to contribute to the onset of JMML.<sup>[1]</sup> Several genes such as NF1, Ras family and PTPN11 are usually used to diagnose JMML.<sup>[1]</sup> In the over-representation analysis, these oncogenes were found in differentially expressed genes. In the beyond of this assignment, we can compare this result with other research dataset on JMML. We can also try different thresholds and set enrichment dataset which will result different gene sets..

[1] Bos JL. ras oncogenes in human cancer: a review. Cancer Res. 1989 Sep 1;49(17):4682-9. Erratum in: Cancer Res 1990 Feb 15;50(4):1352.

