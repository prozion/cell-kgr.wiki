Для поиска данных и связей в базе данных на основе онтологии, применяется специальный язык запросов [SPARQL](https://ru.wikipedia.org/wiki/SPARQL)

### Найти все блоки без следствия:

```
prefix : <https://purl.org/agingontology/hasd#>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?s ?name ?ageFrom ?ageTo ?system
WHERE {
	?s rdf:type :HASDNode .
	filter not exists {?s :followsTo ?o } .
        ?s :name ?name .
	?s :ageFrom ?ageFrom .
	?s :ageTo ?ageTo .
	?s :system ?system .
 }
```

### Найти все блоки без причины:

```
prefix : <https://purl.org/agingontology/hasd#>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?o ?name ?ageFrom ?ageTo ?system
WHERE {
	?o rdf:type :HASDNode .
	filter not exists {?s :followsTo ?o } .
	?o :name ?name .
	?o :ageFrom ?ageFrom .
	?o :ageTo ?ageTo .
	?o :system ?system .
 }
```


## SPARQL запросы в редакторе [[Protege]]
![protege1](https://user-images.githubusercontent.com/443224/175043008-3de6d99e-ae2c-458e-a566-3e2b5a1081a9.png)

## SPARQL запросы в [[GraphDB]]
![graphdb1](https://user-images.githubusercontent.com/443224/176135436-1b9a34c1-7508-478f-bc97-956332449fa2.png)

