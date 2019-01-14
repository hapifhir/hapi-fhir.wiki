HAPI FHIR JPA Server 3.7 currently provides a mechanism for [registering interceptors](http://hapifhir.io/doc_rest_server_interceptor.html) with the FHIR Server endpoint.

Informed by unit test needs and end-user needs, this document proposes a similar interceptor mechanism for subscriptions.

Here are the proposed interception points:

### SubscriptionMatchingSubscriber.matchActiveSubscriptionsAndDeliver(ResourceModifiedMessage theMsg)
1. boolean incomingResourcePreProcessed(ResourceModifiedMessage theMsg)
1. boolean subscriptionMatchBeforeDelivery(ResourceModifiedMessage theMsg, CanonicalSubscription theSubscription)
1. void incomingResourcePostProcessed(ResourceModifiedMessage theMsg)

### S