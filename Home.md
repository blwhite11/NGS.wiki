# Practical NGS processing and Analysis

### 1. Perform differential expression analysis between brain and liver using the EdgeR. Present results using a heatmap with hierarchical clustering in rows and columns and colored classification of differentially expressed genes (DEGs), i.e. overexpressed in brain versus liver and the other way around.

The differential expression analysis shows 118 overexpressed genes in brain versus liver and 107 overexpressed genes in liver versus brain. Thus, we obtained 225 DEGs in total. 

The heatmap shows that these differentially expressed genes allows us to differentiate between the analyzed tissues since the overexpressed genes in one of the tissues are barely expressed in the other one. Moreover, most of the overexpressed genes in either liver or brain are **protein coding genes**. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845512-c06ff680-71af-11ea-81dc-2045ebf1553a.PNG">
</p>

### 2. Perform gene ontology enrichment analysis of the two sets of DEGs using the command line wrapper of GOstats R package for biological processes. Plot results using any graphical representation and discuss results.

* Gene ontology enrichment analysis of overexpressed genes in liver versus brain: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845834-1fcf0600-71b2-11ea-85c6-3c65f685869a.PNG">
</p>

The liver plays a central role in all metabolic processes in the body. Thus, Gene Ontology of DEGs in liver shows enrichment in multiple metabolic pathways related to metabolism of proteins, fatty acids, sterols, among others.W We also have to take into account that we are analyzing mouse embryo samples at 12.5 days of development, period when a lot of metabolic processes are active to provide energy and molecules to the growing tissues.

The greater enriched pathway in liver is the **negative regulation of blood coagulation (hemostasis)**. Liver synthesizes coagulation factors, anticoagulants, proteins involved in fibrinolysis and the platelet production regulator, thrombopoeitin, from megakaryocytes. Indeed, chronic liver diseases, such as cirrhosis, can be accompained by an [imbalance in coagulation cascades](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6136435/#!po=6.00000)

Moreover, we can see an enriched pathway related to the metabolism of fatty acids: **acylglycerol catabolism**. Acylglycerols are part of fatty acids, which can be originated in liver from [dietary or endogenous sources](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6376873/). Fatty acid catabolism is the mechanism by which the body accesses energy stored as triglycerides. Lipid endogenous stores are mobilize by breaking down triglycerides into [free fatty acids and glycerols](https://bio.libretexts.org/Courses/University_of_California_Davis/BIS_105%3A__Biomolecules_and_Metabolism_(Murphy)/Fatty_Acids/Catabolism).

Another interesting pathway is **acute-phase response**. Acute-phase response is refered to the reaction of liver to an increase of inflammatory molecules in the body (such as cytokines) in response to injury.  Liver produces acute-phase proteins (APPs) which leads to fever and amplification of the [immune response](https://onlinelibrary.wiley.com/doi/abs/10.1002/%28SICI%291096-9896%28199703%29181%3A3%3C257%3A%3AAID-PATH756%3E3.0.CO%3B2-U). 

The rest of enriched pathways are also related to metabolism: sterol transport, hyaluronan metabolism, organic substance metabolism. We can also find other pathway related to hemostasis: [plasminogen activation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6099326/). 

* Gene ontology enrichment analysis of overexpressed genes in brain versus liver: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77845832-1e054280-71b2-11ea-9d2e-28f2eae01e33.PNG">
</p>

Overexpressed genes in brain form part of two major pathways: **head development** and **positive regulation of nucleic acid-templated transcription**. Both pathways are related to development processes. 

Head development pathway includes processes related to the differentiaton or morphogenesis of cells and anatomical structures of the nervous system. On the other hand, nucleic acid-templated transcription pathway involve processed needed for cell division and differentiation, characteristic processes of embryonic development. 

### 3. Analyze differential splicing using SUPPA between brain and liver for skipping exon, intron retention, mutually exclusive exon and alternative first exon. Plot top results using heatmaps. Different thresholds may be chosen for each event type.

We apply the same p-value threshold of 0.05 for the differential splicing analysis between brain and liver for the four alternative splicing events. However, we choose different thresholds for dPSIs values. For some events we could choose more restrictive threshold (higher ones). Higher values of dPSI imply higher proportion of transcripts supports inclusion or exclusion of particular exon. This threshold also affects the heatmap, since with higher dPSI values we can observe more pronounced differences in splicing between tissues. 

* Skipping Exon (SE):

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847806-16e53100-71c0-11ea-954f-9fe98d9c04a5.PNG">
</p>

MX:

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847889-a25ec200-71c0-11ea-952e-479d16244d3f.PNG">
</p>

RI:

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847829-39774a00-71c0-11ea-93d9-c24fc4883591.PNG">
</p>

AF: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847837-45630c00-71c0-11ea-8b1c-4efd5e451c0d.PNG">
</p>


