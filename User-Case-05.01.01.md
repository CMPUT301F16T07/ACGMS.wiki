<h3>Corresponding UserStory: As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.</h3>


**Actor**: Driver

**Basic Flow**:

1. Driver clicks on a request in the available request list.
2. Driver sees calculated payment and is provided with the options "Decline" and "Accept", driver chooses "Accept".
3. System notifies rider of accepted request. System sends the driver to driving mode.

**Extensions**:

1. If driver chooses "Decline" of a request, move request to bottom of request list.

**Precondition**:

1. Request should be valid
2. There should be a calculated payment.