# 1. Select an Expression Data Set

### Duration: Estimated 3 hours. Took 3 hours.

### Objective: Find a dataset of gene expression from scientific experiments.

Dataset found: GSE198919

This dataset is about Bulk RNAseq data of juvenile Myelomonocytic leukemia(JMML) patients, healthy prenatal and postnatal samples. This dataset was interesting to me because JMML is thought be onset in prenatal state (Cavé H et al). I thought this dataset will give some relevant information about it.

# 2. Clean the data and map to HUGO symbols

### Duration: Estimated 2 days. Took 2 days.

### Objective: Clean outliers and map the gene names in dataset into HUGO symbols

Most of the gene names were in HUGO symbols system. However, some other genes were in other systems such as GenBank. I filtered out with only HUGO gene symbols. 

# 3. Apply Normalization

### Duration: Estimated 2 days. Took 2 days.

### Objective: Adjust variations in the dataset.

I applied normalization factors on dataset using DGEList.

# 4. Interpret, and document

### Duration: Estimated one day. Took one day.

### Objective: Interpretation of dataset result.

I created a counts per million(CPM) boxplot using cpm function of edgeR package. Then I created a density plot of CPM for every sample then filtered out outliers. I also created multidimensional plot to compare the counts clearly. Finally, I created a biological coefficient of variation plot and mean-variance relation plot to see how much variation is in the samples of the dataset.

## References
Cavé H, Strullu M, Caye A, Arfeuille C. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE198919. APHP Hôpital Robert Debré. 2022. 