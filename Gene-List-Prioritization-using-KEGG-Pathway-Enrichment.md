## Required File

From the previous step, you should have a tsv from the pathway enrichment analysis against KEGG. For this example, we will call this file  
`kegg_protein_enrichment.tsv`

## Extract pathway IDs from tsv and generate gene list

Place the tsv into your working directory (otherwise specify the path) and extract the pathway labels

``` R
file = "kegg_protein_enrichment.tsv"
kegg.pathways = load.WebGestalt(file,'Kegg')
```
  
Now we can use the list of pathways to generate a gene list.
``` R
KEGGgene.ids = get.genes.kegg(kegg.pathways)
```

## Create prioritized gene list from transcriptomic data

First load the gene data, which in this example will be Catteno_array.csv