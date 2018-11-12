# USE CASES

## Use case 1 : Text search

* Description :

The user types a company/film/producer name in the search bar. When he clicks on "search" or when he presses the enter key, we send an ajax request to the servlet containing the text typed by the user and the parameters of the request (to be determined later). The servlet response should allow us to draw the graph with arbor.js, containing an array of node with links between nodes.

## Use case 2 : Click on a node

* Description :

The user has already displayed a graph and he clicks on a node of this graph. This allows to "move" the graph, i.e. center the graph on this new node and display all the links of this node. This action send a request to the servlet to get the new graph focused on the node clicked

