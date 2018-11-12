# System Design

## System Architecture

### Java Web Application

The System is a Java Web Application (built with Maven), made of two parts:
+ front-end: A JavaScript/HTML/CSS page makes asynchronous HTTP requests to the System back-end ;
+ back-end: A Java Servlet (deployed on a Tomcat Server) uses the Jena Framework to make requests to DBpedia.

Using a Servlet between our web page and DBpedia allows us to keep some data in the Servlet's memory, which is very convenient:
+ We make less DBpedia queries, so we spend less time querying the same data multiple times ;
+ We can match User queries and DBpedia Resources with more sophisticated methods than a regex, for instance with a Levenshtein Distance algorithm if the User made a typo.

### Data Transfer Specifications

Every data transfer must be formatted in Json, and must observe the following rules:
+ Requests must contain a field named `action`, used to specify the request type ;
+ Answers must contain a field named `response-type`, used to specify the type of the response. This field has value `error` if the request couldn't be satisfied by the server ;
+ Answers should contain a field named `response-content`, to hold the response content.

## User Interface



## Use Cases

![/wiki/use-cases.png](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/use-cases.png)

### UC1 - Search Suggested Resource

#### Description

When the page loads, nothing is displayed in the Graph Area, but some query suggestions appear in the Side Panel. These suggestions are selected randomly from all the resources the Servlet has access to.

Users can click on a suggestion to make their first query, which triggers UC3.

#### System Sequence

+ Servlet Initialization: Resource names and URIs are collected from DBpedia and stored locally
+ Index.html loads: An asynchronous HTTP GET request is made to the Servlet
  + field `action` has value `load-suggestions`
+ The Servlet selects randomly 5 resources and packs their name + uri into a Json reponse to send to the web page
  + field `response-type` has value `suggestions`
  + field `response-content` contains a list of suggestions
    + for each suggestion, there are three fields: `resource-name`, `resource-type` and `resource-uri`
    + `resource-type` has for value one of `company`, `film` or `person`
+ Resources names and types are displayed in the client's Side Panel
+ The User clicks on a Resource Name
+ A new request is sent to the Servlet (cf. UC3)

### UC2 - Search Resource Name

#### Description

The User types a resource name (Company/Film/Person) using the Search Bar and hits enter (or the Search Button). This clears the Graph Area and the Side Panel. Results are displayed in the Side Panel, as in UC1.

Then, the User clicks on a resource, which triggers UC3.

#### System Sequence

+ Servlet Initialization: Resource names and URIs are collected from DBpedia and stored locally
+ The User hits enter in the Search Bar, or clicks the Search Button
+ An asynchronous HTTP GET request is made to the Servlet
  + field `action` has value `query-by-name`
  + field `query` has for value the text typed by the user
+ The Servlet matches the query with the resource names stored locally and returns the best matches to the web page
  + the first pass of the matching algorithm tries to find the resource names that contain the query keywords
  + the second pass of the matching algorithm applies the Levenshtein Distance and returns the best results
  + field `response-type` has value `query-results` or `no-result` if no results were found
  + field `response-content` contains the query results
    + for each result, there are three fields: `resource-name`, `resource-type` and `resource-uri`
    + `resource-type` has for value one of `company`, `film` or `person`
+ The number of results is displayed in the client's Side Panel
+ Resources names and types are displayed in the client's Side Panel
+ The User clicks on a Resource Name
+ A new request is sent to the Servlet (cf. UC3)

### UC3 - Search Resource URI

#### Description

#### System Sequence

### UC4 - Show Me More About This

#### Description

Details Side Panel and Wikipedia redirection

*Will be designed and implemented in Iteration 2.*

#### System Sequence

*Will be designed and implemented in Iteration 2.*


3. The action makes a SPARQL request with JENA to search all the company/film/producer that contains the text sent in the request and get [TO BE COMPLETED]
4. With the result of the request, we make a data structure in JSON that the servlet send to the web page to make the graph with arbor.js

### Use case 2 : Click on a node

* Description :

The User has already displayed a graph and he clicks on a node of this graph. This allows to "move" the graph, i.e. center the graph on this new node and display all the links of this node. This action send a request to the servlet to get the new graph focused on the node clicked

* Servlet sequence :

Same as UC1