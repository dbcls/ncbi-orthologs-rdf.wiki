エンドポイント https://rdfportal.org/ncbi/sparql

クエリ:
ヒトの遺伝子(NCBI Gene 128, 217)を入力として、マウスのオーソログ遺伝子を取得する
```sparql
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX orth: <http://purl.org/net/orth#>
PREFIX : <https://dbcls.github.io/ncbigene-rdf/ontology.ttl#>

SELECT *
WHERE {
  VALUES ?human_gene { ncbigene:128 ncbigene:217 }
  ?human_gene orth:hasOrtholog ?mouse_gene .
  ?human_gene :taxid taxid:9606 ;
      rdfs:label ?human_symbol ;
      dct:description ?human_description .
  ?mouse_gene :taxid taxid:10090 ;
      rdfs:label ?mouse_symbol ;
      dct:description ?mouse_description .
}
```