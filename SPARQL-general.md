Get all graphs
```
SELECT ?g 
WHERE {
GRAPH ?g { }
}
```

Get all concepts/types
```
SELECT DISTINCT  ?concept
WHERE
  { GRAPH ?g
      { []  a                     ?concept }
  }
ORDER BY ?concept
```

Count triples
```
SELECT  (COUNT(?s) AS ?triples)
WHERE
  { GRAPH ?g
      { ?s  ?p  ?o }
  }
```