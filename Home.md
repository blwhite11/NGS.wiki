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

* Skipping Exon (SE): we chose a dPSI threshold of 0.55. We can easily distinguish between brain and liver since both replicates in each tissue share similar higher values of dPSI. Thus, we have two clusters of transcripts with alternative inclusion or exclusion in one tissue or another. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847806-16e53100-71c0-11ea-954f-9fe98d9c04a5.PNG">
</p>

* Mutually Exclusive Exon (MX): We had to choose a less restrictive threshold for dPSI: 0.3, since with higher ones we didn't obtain any differential splicing event in this case. Although there are some transcripts that present higher differences between samples, other transcripts have intermediate values so it is more difficult to clearly cluster differential splicing events between tissues. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847889-a25ec200-71c0-11ea-952e-479d16244d3f.PNG">
</p>

* Intron retention (RI): We also chose a threshold for dPSI of 0.3. However we can still differentiate two major clusters of transcripts between tissues. However, we can see bigger differences in dPSI values between replicates of the same tissue. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847829-39774a00-71c0-11ea-93d9-c24fc4883591.PNG">
</p>

* Alternative First Exon (AF): In this case we could choose a higher dPSI value of 0.6. Thus, transcripts are clearly clustered between samples. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77847837-45630c00-71c0-11ea-8b1c-4efd5e451c0d.PNG">
</p>

### 4. Find H3K4me3 peaks shared by brain and liver and the ones exclusively found in each tissue using the narrow peaks found in /tutorial/results using bedtools intersect. Show results using a bar plot colored by the color code used during the hands-on. Palette is available at /tutorial/palettes/palTissue.txt. Any color may be chosen for shared peaks.

H3K4me3 peaks are epigenetic marks usually found in the TSS of genes (promoter regions) and are correlated to active transcription. In our case we found higher number of H3K4me3 peaks in liver than in brain but, interestingly, both tissues share a lot of peaks. Considering that we are analyzing the first days of embryo development, these results could mean that, at this stage, there are a lot of genes related to cell proliferation and tissue growth that are commonly marked in any tissue before a advanced stages of cell differentiation. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77853894-03998c00-71e7-11ea-85b9-177e45bfe05c.PNG">
</p>

### 5. Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (i.e. shared peak, peak exclusively called in brain and peak exclusively called in liver). Discuss the integration of the three datasets in the TSS of the selected cases.

We chose **fibrillarin-like 1 (Fbll1)** to explore the integration of the different data for overexpressed genes in **brain** with specific H3K4me3 peaks in that tissue. RNA-seq data clearly shows that this gene is expressed in brain but not in liver. However, we see H3k4me3 peaks in both tissues, but they are wider and more constant in TSS of brain. ATAC-seq data also shows peaks of open chromatin regions in both tissues, however the signal is higher and more constant in brain, which could explain why Fbl11 gene is expressed in brain but not in liver. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77854246-6e4bc700-71e9-11ea-83bc-8894e5c06e74.PNG">
</p>

**Apolipoprotein A-I (Apoa1)** was choosen as example of one overexpressed gene in **liver** with specific H3K4me3 peaks in that tissue. Apoa1 is a preprotein, but the final encode protein is the major component of plasma high density lipoprotein (HDL). It's a protein related to the metabolism of cholesterol which takes part mainly in liver. In this case we can see different exons in the genes, so it is a beutiful example of how genomic and trasncriptomic data are integrated. We see RNA-seq signals located specifically in exonic regions and mainly in liver samples. H3K4me3 peaks are located around alternative transcription start sites (TSSs) in brain. Moreover, ATAC-seq peaks prove that Apoa1 gene is a region of open chromatin in liver but not in brain, which is related to active transcription. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77854603-773d9800-71eb-11ea-9f70-792874a9bb53.PNG">
</p>

**T-box brain gene 1 (Tbr1)** is a gene expressed in specific lamina in the developing and adult **brain**. This is gene is overexpressed in brain versus liver, however it shares H3K4me3 peaks with liver samples. In fact, in this case we only can appreciate differences in RNA-seq data, rather than in ChIP-seq or even ATAC-seq data, where both brain and liver gene regions seem to be open chromatin. We have to take into account that gene expression is a complex process regulated by multiple cis and trans elements, so we cannot always see a perfect correlation between epigenetic and transcriptomic data. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77855429-ab678780-71f0-11ea-90c5-5f2bc7e353e1.PNG">
</p>

The overexpressed gene in liver with shared peaks was **Carboxypeptidase B2 (plasma) (Cpb2)**, a zinc-dependent metalloprotease that cleaves peptide bonds at the C-terminus of protein substrates. Indeed, RNA-seq data shows that this gene is expressed in liver but not in brain. However, as in the previous example, ChIP-seq and ATAC-seq data don't indicate major interpretable differences between the tissues. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77855532-5415e700-71f1-11ea-9732-b65bc6eeea00.PNG">
</p>

### 6. Show two examples of alternative first exons in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Discuss the integration of the three datasets in the TSS of the selected cases.

Amyloid beta (A4) precursor protein-binding (Apbb1) is an example of a gene that encodes up to nine transcript variants due to alternative splicing events. Its sequence contains an example of differentially alternative first exon event between brain and liver. We can see that whereas the exon 2/15 of the gene is expressed in one out of the two liver replicates, another different exon is expressed in both brain replicates. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77855887-ba036e00-71f3-11ea-8d0a-8ec435aa9fd9.PNG">
</p>

Fibronectin type III domain containing 3A (Fndc3a) also appears in our results as a differential splicing event between brain and liver. However, we cannot visually appreciate major differences in the UCSC browser altough the proportion calculated from the TPM count could be different in the two tissues. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59956254/77856572-5af42800-71f8-11ea-9a13-862a047b7765.PNG">
</p>
