## Current
The original design did not have civilian or stealth ships. It looked like this:
![Current Class Diagram](http://i.imgur.com/aKb4LRc.png)
by Daniel Kato

## Expected
The planned design had 1 inherited class. The ship types were stored in separate ArrayList<Coordinate> objects that could be differentiated in JavaScript. This design required extra loop structures for separating the ships by type and did not use inheritance to its potential.
![Expected Class Diagram](http://i.imgur.com/96hEUu4.jpg)

## Implemented
This design has 2 inherited classes and 1 additional class. Removed the extra array lists, and created a new class for stealth ships. The ship subclasses are constructed with different values of the new variable "type". The new class "ShotData" contains data for JavaScript to read after taking in a JSON object. This allows JavaScript to display different image files and play sounds for each ship type. Inheritance is also applied in the BattleShip model with the ship constructors and a new function that adds the ShotData to a hit list.
![Implemented Class Diagram](http://i.imgur.com/faHW3Xx.jpg)
