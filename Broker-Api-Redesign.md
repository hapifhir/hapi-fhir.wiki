HAPI-FHIR requires a message broker to provide asynchronous messaging services for
- subscription processing
- mdm processing
- batch processing

Prior to HAPI version 8.2.0, HAPI-FHIR's broker api was built on top of [Spring Messaging](https://mvnrepository.com/artifact/org.springframework/spring-messaging), a Spring API for [JMS](https://en.wikipedia.org/wiki/Jakarta_Messaging), a 1990s Java API for asynchronous message processing. HAPI ships with the simple Spring in-memory implementation of this API.

Since that time, a number of new message broker paradigms have emerged that have moved the industry away from JMS.

In release 8.2.0, HAPI-FHIR decouples the message broker services from Spring Messaging. SpringMessaging adapters are provided for backwards compatibility.

The new API largely mirrors with Spring Messaging API, with a few important differences.  Here is a mapping from the old API to the new API.

