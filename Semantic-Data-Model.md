# Semantic Data Model

Our Data Model is based on the [DBpedia](https://wiki.dbpedia.org/) Knowledge Base.

This document defines the Model Resources, which are the RDF graph subjects users can search and obtain information about. Users can navigate from one Resource to another Resource if they are connected by a Relationship.

## Film Production Company

### Definition

Film Production Companies are defined by the following query:

```
SELECT ?company ?name WHERE {
  ?company rdf:type dbo:Company ;
           rdf:type ?o ;
           rdfs:label ?name .
  FILTER regex(str(?o), "WikicatFilmProductionCompaniesOf") .
  FILTER (lang(?name) = "en")
}
```

Film Production Companies can be film Distributors or Studios.

### Information

#### Number of employees

```
SELECT ?n WHERE {
  <uri> rdf:type dbo:Company ;
        dbo:numberOfEmployees ?n .
}
```

Where `uri` is a company resource URI.

### Relationships

#### Films Produced

```
SELECT ?film ?name WHERE {
  ?film rdf:type dbo:Film ;
        dbp:studio <uri> ;
        rdfs:label name .
  FILTER (lang(?name) = "en") .
  OPTIONAL {?film dbo:gross ?gross}
} ORDER BY DESC (xsd:integer(?gross))
```

Where `uri` is a compay resource URI.

#### Films Distributed

```
SELECT ?film ?name WHERE {
  ?film rdf:type dbo:Film ;
        dbo:distributor <uri> ;
        rdfs:label name .
  FILTER (lang(?name) = "en") .
  OPTIONAL {?film dbo:gross ?gross}
} ORDER BY DESC (xsd:integer(?gross))
```

Where `uri` is a compay resource URI.

#### Other ideas (not implemented)

+ Music composers who frequently worked for this studio, how many times ? (for a Studio)
+ Film directors who frequently worked for this studio, how many times ? (for a Studio)
+ Actors who frequently worked for this studio, how many times ? (for a Studio)
+ Film distributors that frequently worked with this studio, how many times ? (for a Studio)
+ Film producers that frequently worked with this studio, how many times ? (for a Studio)
+ Film studios that frequently worked with this distributor, how many times ? (for a Distributor)

## Film

### Definition

Films are defined by the following query:

```
SELECT DISTINCT ?film ?name WHERE {
  ?film rdf:type dbo:Film ;
        dbo:director ?d ;
        rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
ORDER BY ?f
```

Films must have a known director. This condition allows us to discard incorrect results (e.g. a Film Director who is associated to a rdf:type dbo:Film RDF triple. Film Directors are not Films!)

### Information

#### Budget

```
SELECT ?b WHERE {
  <uri> dbo:budget ?b
}
```

Where `uri` is a film resource URI.

#### Box-Office revenue

```
SELECT ?g WHERE {
  <uri> dbo:gross ?g
}
```

Where `uri` is a film resource URI.

#### Running time

```
SELECT ?r WHERE {
  <uri> dbo:runtime ?r
}
```

Where `uri` is a film resource URI.

### Relationships

#### Film Actors

```
SELECT ?actor ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:starring ?actor .
  ?actor rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

#### Film Director

```
SELECT ?director ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:director ?director .
  ?director rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

#### Film Music Composer

```
SELECT ?composer ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:musicComposer ?composer .
  ?composer rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

#### Film Studio

```
SELECT ?studio ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbp:studio ?studio .
  ?studio rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

#### Film Distributor

```
SELECT ?distributor ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:distributor ?distributor .
  ?distributor rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

## Person

### Definition

Persons involved in film-making are resources defined by the role they played in the making of the film. They are of several types:

+ Film Director (has directed at least one film)
  ```
  SELECT DISTINCT ?director ?name WHERE {
    ?f rdf:type dbo:Film ;
       dbo:runtime ?r ;
       dbo:director ?director .
    ?director rdfs:label ?name ;
              rdf:type dbo:Person .
    FILTER (lang(?name) = "en")
  }
  ```
+ Film Music Composer (has composed music for at least one film)
  ```
  SELECT DISTINCT ?musicComposer ?name WHERE {
    ?f rdf:type dbo:Film ;
       dbo:runtime ?r ;
       dbo:musicComposer ?musicComposer .
    ?musicComposer rdfs:label ?name ;
                   rdf:type dbo:Person .
    FILTER (lang(?name) = "en")
  }
  ```
+ Actor (starred in at least one film)
  ```
  SELECT DISTINCT ?actor ?name WHERE {
    ?f rdf:type dbo:Film ;
       dbo:runtime ?r ;
       dbo:starring ?actor .
    ?actor rdfs:label ?name ;
           rdf:type dbo:Person .
    FILTER (lang(?name) = "en")
  }
  ```

### Film Director Relationships

#### (Major) Films he/she directed

```
SELECT ?film ?name WHERE {
  ?film rdf:type dbo:Film ;
        dbo:director <uri> ;
        rdfs:label ?name .
  FILTER (lang(?name) = "en") .
  OPTIONAL {?film dbo:gross ?gross}
} ORDER BY DESC(xsd:integer(?gross))
```

Where `uri` is a film director resource URI.

#### Actors he/she frequently worked with

```
SELECT ?a ?name (COUNT(?f) as ?n) WHERE {
  ?f rdf:type dbo:Film ;
     dbo:director <uri> ;
     dbo:starring ?a .
  ?a rdfs:label ?name .
  FILTER (lang(?name) = "en") .
  FILTER(?a != <uri>) .
}
GROUP BY ?a ?name
ORDER BY DESC(?n)
LIMIT 4
```

Where `uri` is a film director resource URI.

#### Music Composers he/she frequently worked with

```
SELECT ?m ?name (COUNT(?f) as ?n) WHERE {
  ?f rdf:type dbo:Film ;
     dbo:director <uri> ;
     dbo:musicComposer ?m .
  ?m rdfs:label ?name .
  FILTER (lang(?name) = "en") .
  FILTER(?m != <uri>) .
}
GROUP BY ?m ?name
ORDER BY DESC(?n)
LIMIT 4
```

Where `uri` is a film director resource URI.

#### Studios he/she frequently worked for

```
SELECT ?s ?name (COUNT(?f) as ?n) WHERE {
  ?f rdf:type dbo:Film ;
     dbo:director <uri> ;
     dbp:studio ?s .
  ?s rdfs:label ?name .
  FILTER (lang(?name) = "en") .
}
GROUP BY ?s ?name
ORDER BY DESC(?n)
LIMIT 4
```

Where `uri` is a film director resource URI.

### Music Composer Relationships

These queries are very similar to director queries.

#### (Major) Films he/she composed music for

#### Film Directors he/she frequently worked with

#### Studios he/she frequently worked for

### Actor Relationships

These queries are very similar to director queries.

#### Major films he/she starred in

#### Actors he/she frequently starred with in the same film

#### Studios he/she frequently worked for
