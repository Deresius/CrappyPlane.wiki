# CrappyPlane User Stories

## Story 1 - As a Player, I want to fly a plane, so that I can get a score for my distance.
### Acceptance Criteria
1. Plane flies forward (not actually forward on the screen, it will remain centered as level moves around it).
2. Each unit of distance is worth one point.
### Acceptance Tests
* Plane flies forward
  + Given the plane is flying, when time progresses, then the plane moves forward.

* Distance units are worth one point
  + Given the plane is progressing, when the plane moves forward a unit of distance, then a point is awarded to the player (counting up on screen).



## Story 2 - As a Player, I want a background, so that I may visualize the plane moving forward.
### Acceptance Criteria
1. As the plane is flying, a background scrolls by.
### Acceptance Tests
* Background Scrolls
  + Given the plane is flying, when time progresses, then the background scrolls left.
