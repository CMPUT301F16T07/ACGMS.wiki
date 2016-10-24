<h3>Corresponding UserStory: As a rider, I want to make requests that will be sent once I get connectivity again.</h3>

**Actor**: Rider

**Basic Flow**:  

1. Input 2 address (Origin and Destination) -- Origin is by default the current location 
2. System regains connection!
       a. System verifies the address.
       b. If the address is valid, the system notifies the user that he/she is in the queue.

Repeats until the user quits.

**Extensions**:

1. Invalid Address - Give an error message and repeats the stages of Request ride.
2. Address out of bounds - Shows a closess valid address

**Preconditions**:

* Origin can’t be equal to the destination.
* Destination can’t be an empty.
