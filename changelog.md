## 0.12.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.11.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1. Upgraded gson 2.15.0.

## 0.10.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 0.9.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 0.8.1

Update some gradle dependencies, fix gh actions workflow

## 0.8.0

Update dependencies.

## 0.7.0

Upgrade to Micronaut 5.0.0, Java 25, Gradle wrapper latest, and updated dependencies (shadow 9.4.1, reactor-core 3.8.5, gson 2.14.0, appengine plugin 2.8.7).

## 0.6.0

Update dependencies.

## 0.5.0

Remove Thread.sleep(), it pauses event processing.

## 0.4.0

Fix test to work with security.

## 0.3.0

Close loop test. A cloud scheduler calls a heartbeat method which verifies a daily run of the event-tester.
The event tester verifies that the heartbeat was called and that Trevorism infrastructure is working as expected.

## 0.2.0

Add last controller to help introspect the system.

## 0.1.0

Initial implementation
