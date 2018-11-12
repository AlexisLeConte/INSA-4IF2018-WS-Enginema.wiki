# System Design

## System Architecture

### Java Web Application

The System is a Java Web Application (built with Maven), made of two parts:
+ front-end: A JavaScript/HTML/CSS page makes asynchronous HTTP requests to the System back-end ;
+ back-end: A Java Servlet (deployed on a Tomcat Server) uses the Jena Framework to make requests to DBpedia.

Using a Servlet between our web page and DBpedia allows us to keep some data in the Servlet's memory, which is very convenient:
+ We make less DBpedia queries, so we spend less time querying the same data multiple times ;
+ We can match user queries and DBpedia Resources with more sophisticated methods than a regex, for instance with a Levenshtein Distance algorithm if the user made a typo.

### Data Transfer Specifications

Every data transfer must be formatted in Json, and must observe the following rules:
+ Requests must contain a field named `action`, used to specify the request type ;
+ Answers must contain a field named `response-type`, used to specify the type of the response. This field has value `error` if the request couldn't be satisfied by the server ;
+ Answers should contain a field named `response-content`, to hold the response content.

## User Interface

*TODO: Add UI Mockups*

## Use Cases

![/wiki/use-cases.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/use-cases.png)

### UC1 - Search Suggested Resource

#### Description

When the page loads, nothing is displayed in the Graph Area, but some query suggestions appear in the Side Panel. These suggestions are selected randomly from all the resources the Servlet has access to.

Users can click on a suggestion to make their first query.

#### System Sequence

+ Servlet Initialization: Resource names and URIs are collected from DBpedia and stored locally
+ Index.html loads: An asynchronous HTML GET request is made to the Servlet
  + field `action` has value `load-suggestions`
+ The Servlet selects randomly 5 resources and packs their name + uri into a Json reponse to send to the web page
  + field `response-type` has value `suggestions`
  + field `response-content` contains a list of suggestions
    + for each suggestion, there are two fields: `resource-name` and `resource-uri`
+ Resources names are displayed in the client's Side Panel
+ The User clicks on a Resource Name
+ A new request is sent to the Servlet (cf. UC3)

### UC2 - Search Resource Name

#### Description

#### System Sequence

### UC3 - Search Resource URI

#### Description

#### System Sequence






### Use case 1 : Text search

* Description :

The user types a company/film/producer name in the search bar. When he clicks on "search" or when he presses the enter key, we send an ajax GET request to the servlet containing the text typed by the user and the parameters of the request (to be determined later). The servlet response should allow us to draw the graph with arbor.js, containing an array of node with links between nodes.

* Servlet sequence :

1. The request contains the text typed by the user in the search bar as a parameter of the GET request
2. The servlet uses the "query-by-name" action
3. The action makes a SPARQL request with JENA to search all the company/film/producer that contains the text sent in the request and get [TO BE COMPLETED]
4. With the result of the request, we make a data structure in JSON that the servlet send to the web page to make the graph with arbor.js

### Use case 2 : Click on a node

* Description :

The user has already displayed a graph and he clicks on a node of this graph. This allows to "move" the graph, i.e. center the graph on this new node and display all the links of this node. This action send a request to the servlet to get the new graph focused on the node clicked

* Servlet sequence :

Same as UC1