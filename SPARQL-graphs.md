Get all graphs
```
SELECT ?g 
WHERE {
GRAPH ?g { }
}
```

Count datasets in all graphs
```
SELECT DISTINCT  (COUNT(?dataset) AS ?datasets)
WHERE
  { GRAPH ?g
      { ?dataset  a  <http://www.w3.org/ns/dcat#Dataset> }
  }
```