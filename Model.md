# Model

## Nodes
* Companies
  * Number of employee
  * Logo
  * Subsidiary companies
  * Parent companies
  * Number of films produced

* Movies
  * Budget
  * Revenue box-office
  * Duration

* Actors
  * Number of films played in
  * Famous film (*how to determine a famous film for an actor ?*)
  * Awards

* Film music composer
* Film director
* Film producer

## Relations

* Companies which create movies

  * Companies which product the movie
  * Companies which distribute the movie 

**There is no relation between two companies which co-product or distribute a movie, they are linked through the movie.**

* Movies
  * Actors (who played in)
  * Film music composer (music created by)
  * Film director (directed by)
  * Film producer (produced by)

* Other informations
  * Music composer who frequently worked with a given Film director
  * Music composer who frequently worked for a given studio
  * Film director who frequently worked for a given studio
  * Actor who frequently worked with a given film director
  * Actor who frequently worked with a given actor
  * Actor who worked for a given studio
  * Producer who works with a given film director
  * Producer who works with a given film music composer
  * Producer who works with a given actor
  * Producer who works for a given studio