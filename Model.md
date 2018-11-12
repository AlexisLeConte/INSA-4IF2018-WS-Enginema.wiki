# Model

## Nodes
* Companies
  * Number of employee
  * Logo
  * Subsidiary companies
  * Parent companies
  * Number of films produced
  * Famous film
  * Music composer who frequently worked for this studio
  * Film director who frequently worked for this studio
  * Producer who worked for this studio
  * Actor who worked for this studio

* Movies
  * Budget
  * Revenue box-office
  * Duration

* Actors
  * Number of films played in
  * Famous film
  * Awards
  * Actor who frequently worked with this actor
  * Producer who worked with this actor
  * Studio where worked this actor

* Film music composer
  * Famous film
  * Producer who works with this film music composer
  * Film director who works with this film music composer
  * Studio where worked this film music composer
* Film director
  * Famous film
  * Music composer who frequently worked with this film director
  * Actor who frequently worked with this film director
  * Producer who worked with this film director
  * Studio where worked this film director
* Film producer
  * Famous film
  * Actor who frequently worked with this film producer
  * Music composer who worked with this film producer
  * Studio where worked this film producer
  * Film director who worked with this film producer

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