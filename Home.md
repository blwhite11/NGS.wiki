# Practical NGS processing and Analysis

### 1. Perform differential expression analysis between brain and liver using the EdgeR. Present results using a heatmap with hierarchical clustering in rows and columns and colored classification of differentially expressed genes (DEGs), i.e. overexpressed in brain versus liver and the other way around.

The differential expression analysis shows 118 overexpressed genes in brain versus liver and 107 overexpressed genes in liver versus brain. Thus, we obtained 225 DEGs in total. 

The heatmap shows that these differentially expressed genes allows us to differentiate between the analyzed tissues since the overexpressed genes in one of the tissues are barely expressed in the other one. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845512-c06ff680-71af-11ea-81dc-2045ebf1553a.PNG">
</p>

### 2. Perform gene ontology enrichment analysis of the two sets of DEGs using the command line wrapper of GOstats R package for biological processes. Plot results using any graphical representation and discuss results.

Gene ontology enrichment analysis of overexpressed genes in liver versus brain: 
<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845834-1fcf0600-71b2-11ea-85c6-3c65f685869a.PNG">
</p>

Gene ontology enrichment analysis of overexpressed genes in brain versus liver: 
<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845832-1e054280-71b2-11ea-9d2e-28f2eae01e33.PNG">
</p>