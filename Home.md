```
$ c gene_orthologs.gz l gz l ./biin/extract_human_mouse.pl
```

# Pages
[human-mouse/wiki#one-to-one](https://github.com/bioal/human-mouse/wiki#one-to-one)
* __16,776:__ one-to-one pairs in __NCBI Orthologs__
  * __15,679:__ preserved from __HomoloGene__
  * __112:__ included in one-to-many or many-to-many __HomoloGene__
  * __985:__ new __NCBI Orthologs__ pairs
* __Table:__ [human_mouse.tsv](https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/human_mouse.tsv)

# Memo

vertebrates, insects etc. のゲノム
* All vs all の生物種でリンクがあるわけではない
* リファレンスゲノム(ヒトなど)の遺伝子をハブとして、新しいゲノムの遺伝子へリンクしている

For 19,584 human genes, orthologous genes were identified in other organisms

List of 578 organisms:
* https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/ncbi_orthologs_human.organism_list.tsv

Number of organisms that have orthologs for each of the 19,584 human genes
* https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/ncbi_orthologs_human.count_organisms.tsv

Binary profile for each human gene (19,584 rows x 578 columns)
* https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/ncbi_orthologs_human.binary_pattern

Orthologous genes for each human gene (19,584 rows x 578 columns)
* https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/ncbi_orthologs_human.gene_ids
