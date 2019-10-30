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

Get all predicates
```
SELECT DISTINCT  ?predicate
WHERE
  { GRAPH ?g
      { ?s  ?predicate  ?o }
  }
ORDER BY ?predicate
```