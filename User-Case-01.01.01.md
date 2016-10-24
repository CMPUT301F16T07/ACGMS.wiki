<h3>Respective UserStory: US 01.01.01
As a rider, I want to request rides between two locations.</h3>

**Actor**: Rider  

**Basic Flow** :  

1. Input 2 address (Origin and Destination) -- Origin is by default the current location  

2. System verifies the address.
3. If the address is valid, the system notifies the user that he/she is in the queue.
4. Repeats until the user quits.  

**Extensions**:   

* Invalid Address - Give an error message and repeats the stages of Request ride.  

* Address out of bounds - Shows a closess valid address  

**Preconditions** :  

* Origin can’t be equal to the destination.  

* Destination can’t be an empty.

