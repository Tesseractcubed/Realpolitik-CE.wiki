The title is vague, and I apologize for that, but this is generally a discussion on thought processes and how the components of the program will work together.

Let's start with the non-graphical case.

Fundamentally, a game of diplomacy is a series of phases in a cyclical pattern. Using the default diplomacy map and rules
* In any year:
  * Get Spring Orders
  * Adjudicate
  * Get Spring Retreats
  * Adjudicate / resolve conflicts
  * Get Fall Orders
  * Adjudicate
  * Get Fall Retreats
  * Adjudicate / resolve conflicts
  * Calculate Builds for Winter
  * Receive Build Orders
I want to decouple the adjudication between winter and the rest of the year,