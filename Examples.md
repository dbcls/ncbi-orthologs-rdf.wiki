**エンドポイント** https://rdfportal.org/ncbi/sparql

**クエリ例1** :
ヒトの遺伝子(NCBI Gene 128, 217)を、マウスのオーソログ遺伝子にマッピングする

```sparql
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX orth: <http://purl.org/net/orth#>
PREFIX : <https://dbcls.github.io/ncbigene-rdf/ontology.ttl#>

SELECT ?human_gene_id ?mouse_gene_id
WHERE {
  VALUES ?human_gene { ncbigene:128 ncbigene:217 }
  ?human_gene orth:hasOrtholog ?mouse_gene .
  ?human_gene :taxid taxid:9606 ;
      dct:identifier ?human_gene_id .
  ?mouse_gene :taxid taxid:10090 ;
      dct:identifier ?mouse_gene_id .
}
```

| human_gene_id	| mouse_gene_id |
| - | - |
| 217	| 11669 |
| 128	| 11532 |

**クエリ例2** : Gene symbolも欲しい場合
```sparql
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX orth: <http://purl.org/net/orth#>
PREFIX : <https://dbcls.github.io/ncbigene-rdf/ontology.ttl#>

SELECT *
WHERE {
  VALUES ?human_gene { ncbigene:128 ncbigene:217 }
  ?human_gene orth:hasOrtholog ?mouse_gene .
  ?human_gene :taxid taxid:9606 ;
      rdfs:label ?human_symbol .
  ?mouse_gene :taxid taxid:10090 ;
      rdfs:label ?mouse_symbol .
}
```
| human_gene   | mouse_gene     | human_symbol | mouse_symbol |
| - | - | - | - |
| ncbigene:217 | ncbigene:11669 | ALDH2        | Aldh2        |
| ncbigene:128 | ncbigene:11532 | ADH5         | Adh5         |
