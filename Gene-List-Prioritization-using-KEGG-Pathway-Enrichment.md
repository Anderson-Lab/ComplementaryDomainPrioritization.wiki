## Required File

From the previous step, you should have a tsv from the pathway enrichment analysis against KEGG. For this example, we will call this file  
`kegg_protein_enrichment.tsv`

## Extract pathway/set labels from tsv

Place the tsv into your working directory (otherwise specify the path) and extract the pathway labels
``` R
file = "kegg_protein_enrichment.tsv"
kegg.pathways = load.WebGestalt(file,'Kegg')