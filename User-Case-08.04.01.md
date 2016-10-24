<h3>Corresponding UserStory: As a driver, I want to accept requests that will be sent once I get connectivity again.</h3>

**Actor**: Driver

*Basic Flow**:

1. Driver clicks on a request in the available request list.
2. Driver is provided with the options “Decline” and “Accept”, driver chooses “Accept”. Notified that he will be re-prompted to confirm when he regains connection and can see the calculated price.
3. System regains connection

        a. System calculates payment and notifies driver. Driver confirms.
        b. System notifies rider of accepted request. System sends the driver to driving mode.

**Extensions**:

1. If driver chooses “Decline” of a request, move request to bottom of request list.
2. If request is taken by others while driver is offline, remove request from list.

**Preconditions**:

1. Request should be valid