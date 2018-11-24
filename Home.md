# Welcome to the IF-4-WS-Enginema wiki!

## Introduction

Enginema is a Semantic Search Engine for the Film Industry, developed by 6 INSA students for a college project during a couple of weeks.

The idea of the project is to answer Film Industry related questions such as "Who contributed to the making of my favorite film ?", "Who did they frequently work with ?"...

Our goal is to allow users to *explore* Film Industry actors and their relationships, and to prioritize the most relevant results:
* Random search suggestions are displayed when the page loads to stimulate users' curiosity
* Users can search resources from a search bar
  * Search results are sorted by relevance
  * Relevance is defined by how well results match the user's query
  * Making typos is perfectly fine, but can affect the order of the results
  * A color code allows users to quickly spot results of different types (films, companies, persons)
* Users can show detailed information about a result by clicking on it
  * Information about the selected result and all of its relationships is displayed in a side panel
  * The most important relationships between the result and other resources are displayed in a graph
* It is possible to navigate from the selected result to related resources by clicking on the graph or on any other resource that appears in the side panel

Search Suggestions:

![/wiki/search-suggestions.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/search-suggestions.png)

Query Results:

![/wiki/search-morgan-freeman.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/search-morgan-freeman.png)

Details:

![/wiki/details-morgan-freeman.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/details-morgan-freeman.png)

![/wiki/details-morgan-freeman-2.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/details-morgan-freeman-2.png)

Semantic information is obtained from the DBpedia RDF Knowledge Base using SPARQL queries. Queries are sent to the DBpedia SPARQL endpoint by a Java Servlet using the Jena framework.

## Table of Content

### Semantic Data Model

The Semantic Data Model defines what our Search Engine is about, i.e. our vision of the Film Industry: resources we are interested in, information we find relevant about these resources, and the relationships between these resources.

Definitions include the SPARQL queries we used to fetch information from DBpedia.

### System Design

The System Design documentation includes a number of specifications we designed and later relied on while implementing the System. This page is a good start to get an overview of the project's architecture before you dive into the code and start adding new features.

Specifications include:
* The overall System Architecture ;
* A User Interface mockup ;
* A Use Case diagram ;
* A detailed description of each Use Case ;
* A detailed description of the System Sequence for each Use Case.

We didn't include a Class Diagram, because we didn't use Object Oriented Design so much.
