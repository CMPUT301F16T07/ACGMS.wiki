<h3>Corresponding UserStory: As a rider, I want to cancel requests.</h3>  

**Title** : Cancel Request X  

**Actor** : Rider  

**Basic Flow** :  

1. Rider select an open request.  

1. Clicks a button to cancel it.  

1. The system deletes the requests.  

1. The request disappear from the rider list.  

1. Notify rider of the cancellation  

**Extensions** :  

* If the request is confirmed by a driver - the driver is notified by the cancellation  

* If the request is waiting to be confirmed - nothing happens  

* If driver’s reach the origin, the request is closed… and unable to be deleted.  

**Precondition**:  

* Rider must have a current request.  

* Rider shouldn’t be inside the driver’s car.  



