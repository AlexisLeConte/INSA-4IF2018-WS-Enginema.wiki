# System Design

## Use Cases

![](https://github.com/AlexisLeConte/IF-4-WS-Project/blob/master/wiki/use-cases.png)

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