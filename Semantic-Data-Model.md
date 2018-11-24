# Semantic Data Model

Our Data Model is based on the [DBpedia](https://wiki.dbpedia.org/) Knowledge Base.

Model Resources are the graph nodes users can search and obtain information about. Users can navigate from one Resource to another Resource if they are connected by a Relationship.

Resources directly connected to the current (focused) Resource are shown in the graph.

## Model Resources

### Film Production Company

#### Definition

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

#### Information

##### Number of employees

```
SELECT ?n WHERE {
  <uri> rdf:type dbo:Company ;
        dbo:numberOfEmployees ?n .
}
```

Where `uri` is a company resource URI.

#### Relationships

##### Films Produced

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

##### Films Distributed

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

##### Other ideas (not implemented)

+ Music composers who frequently worked for this studio, how many times ? (for a Studio)
+ Film directors who frequently worked for this studio, how many times ? (for a Studio)
+ Actors who frequently worked for this studio, how many times ? (for a Studio)
+ Film distributors that frequently worked with this studio, how many times ? (for a Studio)
+ Film producers that frequently worked with this studio, how many times ? (for a Studio)
+ Film studios that frequently worked with this distributor, how many times ? (for a Distributor)

### Film

#### Definition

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

#### Information

##### Budget

```
SELECT ?b WHERE {
  <uri> dbo:budget ?b
}
```

Where `uri` is a film resource URI.

##### Box-Office revenue

```
SELECT ?g WHERE {
  <uri> dbo:gross ?g
}
```

Where `uri` is a film resource URI.

##### Running time

```
SELECT ?r WHERE {
  <uri> dbo:runtime ?r
}
```

Where `uri` is a film resource URI.

#### Relationships

##### Film Actors

```
SELECT ?actor ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:starring ?actor .
  ?actor rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

##### Film Director

```
SELECT ?director ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:director ?director .
  ?director rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

##### Film Music Composer

```
SELECT ?composer ?name WHERE {
  <uri> rdf:type dbo:Film ;
        dbo:musicComposer ?composer .
  ?composer rdfs:label ?name .
  FILTER (lang(?name) = "en")
}
```

Where `uri` is a film resource URI.

##### Film Studio



##### Film Distributor

Where `uri` is a film resource URI.

### Person

#### Definition

Persons involved in film-making are resources defined by the role they played in the making of the film. They are of several types:

+ Film Director (has directed at least one film)
+ Film Music Composer (has composed music for at least one film)
+ Film Producer (has produced at least one film)
+ Actor (starred in at least one film)

The corresponding Relationships will be described later.

#### Information - Film Director

+ Number of films he produced
+ Major film
+ Actors he frequently worked with
+ Music Composers he frequently worked with
+ Producers he frequently worked with
+ Studios he frequently worked for

#### Information - Film Music Composer

+ Number of films he composed music for
+ Major film
+ Producers he frequently worked with
+ Film Directors he frequently worked with
+ Studios he frequently worked for

#### Information - Film Producer

+ Number of films he produced
+ Major film
+ Actors he frequently worked with
+ Music Composers he frequently worked with
+ Film Directors he frequently worked with
+ Studios he frequently worked for

#### Information - Actor

+ Number of films he starred in
+ Major films
+ Awards
+ Actors he frequently worked with
+ Producers he frequently worked with
+ Studios he frequently worked for

## Relationships (Keywords)

Relationships are the links between Resources that allow the user to navigate in the graph.

### Film was produced by Studio
`?film dbp:studio ?studio`

Label : `produced` or `produced by`

### Film was distributed by Distributor
`?film dbo:distributor ?distributor`

Label : `distributed` or `distributed by`

### Actor starred in Film
`?film dbo:starring ?actor`

Label : `starred` or `starred in`

### Music Composer composed music for Film
`?film dbo:musicComposer ?composer`

Label : `music composer of` or `music composed by`

### Director directed Film
`?film dbo:director ?director`

Label : `directed` or `directed by`

### Producer produced Film
`?film dbo:producer ?producer`

Label : `produced` or `produced by`

### Company is subsidiary of Company
`?`

### Company is parent company of Company
`?`
