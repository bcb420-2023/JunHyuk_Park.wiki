# 1. Non-thresholded Gene set Enrichment Analysis

**Duration: Estimated 3 hours. Took 3 hours.**

**Objective: From Assignment 2 ranked set of genes, conduct non-thresholded gene set enrichment analysis(GSEA).**

I conducted non-thresholded GSEA using EnrichmentBrowser R package. The essential functionality for the enrichment analysis of gene expression data is implemented in this R package. I used the current gene sets GO pathways from Bader lab as up to date as 2023-03-02 in gmt file. gmt file format is a table delimited file format that describes gene sets. GSEA in R returned 3571 pathways with p-value lower than 0.05 from this gene sets file and expression data of Juvenile MyeloMonocytic Leukemia(JMML) from GSE198919 dataset from GEO. This non-thresholded GSEA was interesting because R package automated all statistical analysis for every gene and pathway. In thresholded GSEA from assignment 2, 1043 gene sets were returned but non-thresholded GSEA returned 3517 gene sets. Among them, 150 gene sets were overlapped with matching GO term id. Top 5 most significant pathways were cellular response to lectin, stimulatory c-type lectin receptor signaling pathway, biocarta_par1_pathway, heme biosynthesis, muscle myosin complex.

# 2. Visualize GSEA in Cytoscape

**Duration: Estimated 3 hours. Took 3 hours.**

**Objective: With the non-thresholded GSEA results from part 1, visualize in Cytoscape.**

Cytoscape is an open source software platform for visualization of complex data network. It is widely used in bioinformatics to analyse gene sets networks. Cytoscape can take the result from GSEA and automatically visualize using RCy3 R package and running Cytoscape in background. Cytoscape has various application that make network visualization better. I used clustermaker2, enrichmentmap, autoannotate, Legend Creator applications for this assignment. To build cytoscape enrichment map, first, I ran Cytoscape in background. Then I ran enrichment map build command line using RCy3 R package. Then, I applied a specific layout on generated network. I also annotated the network by clustering similar pathways to group into bigger high level pathways. Such automatically generated network was a notable figure for my assignment because it helps me understanding the pathways.

# 3. Interpretation and detailed view of results

**Duration: Estimated 3 hours. Took 3 hours.**

**Objective: Interpret the result of non-thresholded GSEA and compare with initial data.**

Some of the non-thresholded GSEA support the pathology of Juven

R package referneces:
Geistlinger L, Csaba G, Zimmer R (2016). “Bioconductor's EnrichmentBrowser: seamless navigation through combined results of set- & network-based enrichment analysis.” BMC Bioinformatics, 17, 45