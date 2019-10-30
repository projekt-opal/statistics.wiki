Get all graphs
```
SELECT ?g 
WHERE {
GRAPH ?g { }
}
```

Count triples
```
SELECT  (COUNT(?s) AS ?triples)
WHERE
  { GRAPH ?g
      { ?s  ?p  ?o }
  }
```