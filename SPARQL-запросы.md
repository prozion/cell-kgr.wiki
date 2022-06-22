### Найти все блоки без следствия

<pre>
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
</pre>

### Найти все блоки без причины