SPARQL
```sparql
#!/usr/bin/env spang2
# @endpoint https://rdfportal.org/ncbi/sparql
# @option -vac

PREFIX orth: <http://purl.org/net/orth#>
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dct: <http://purl.org/dc/terms/>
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