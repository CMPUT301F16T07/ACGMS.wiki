<h3>Corresponding UserStory: As a rider, I want to specify a start and end geo locations on a map for a request.</h3>

**Actor**: Rider

**Basic Flow**:

1. When requesting a ride a user is asked to enter the Origin and Destination
2. The system gives an option to the rider to view locations as GCS locations (Latitude and longitude).
3. Rider can Input GCS location (Latitude and longitude)
4. System will verifies if it’s within range.
5. See “Request rides between 2 locations” for continuation.

**Extensions**:

1. If location is invalid, system notifies rider of the error and prompts them to re-enter
