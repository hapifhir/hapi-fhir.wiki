There are two ways to perform Subscription Matching using the HAPI-FHIR JPA Server:

1. Within a FHIR Server Endpoint using the SubscriptionMatchingInterceptor:
```
// FHIR Server Config
myDaoConfig.addSupportedSubscriptionType(Subscription.SubscriptionChannelType.RESTHOOK);
myDaoConfig.setSubscriptionMatchingEnabled(true);
mySubscriptionInterceptorLoader.registerInterceptors();
```

2. Outside of the FHIR Server Endpoint using a StandaloneSubscriptionMessageHandler:
```
// FHIR Server Config
myDaoConfig.addSupportedSubscriptionType(Subscription.SubscriptionChannelType.RESTHOOK);
myDaoConfig.setSubscriptionMatchingEnabled(false);
mySubscriptionInterceptorLoader.registerInterceptors();
```

In this scenario, you will need to register your own FHIR Server interceptor that sends all Resources to a SubscribableChannel.  Then subscribe the StandaloneSubscriptionMessageHandler to that SubcribableChannel within your Message Consumer Server:
```
// Message Consumer Server Config:
mySubscribableChannel.subscribe(myStandaloneSubscriptionMessageHandler);
```