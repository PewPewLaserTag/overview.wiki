# Pew Pew Laser Tag
This project has a number of components. 

* Blaster - To play the game with
    * Design of the blaster - A 3d printable set of files that make up the physical blaster
    * Firmware - the code that runs the blaster
* Web Server - To keep stats and enhance the game play. 

A few things could come later

* Shot out towers -- colored towers that allow a variation of capture the flag where the team who keeps the tower longest wins. 
* A remote tag sensor -- Small sensor mounted to the clothing to allow person to be tagged from all angles

## Design Principles

1. A pair of blasters should be all that is needed to play the game. Additional hardware will only increase the capabilities.
1. The blasters should not need to be connected to an access point to work, but game play can be improved if they are. 
1. The blasters should queue information if it loses connectivity
1. Games become more fun through constraints or limitations, the hardware should be as non-constrained as possible and the constraints should be applied as software according to the rules of the game [see game theory](https://en.wikipedia.org/wiki/Game_theory)
1. Our budget for reacting to events in the game is about 200ms based on amount of time it takes the human brain to process information. Though 50 ms is better (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6069424/)
1. Make it work, make it fast, make it easy (each is a separate stage)

## Server vs Blaster
The blaster should be responsible for the following. 

* Recording a hits
* Keeping track of Ammo
* Keeping track of 'lives remaining'
* Connecting to on person 

The server will be responsible for the following

* Keeping track of game statistics (points, accuracy, shots)
* Issuing Powerups ?This might be split depending on the situation
* Sending rules to the blasters 




