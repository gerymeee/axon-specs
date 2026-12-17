# Use Case Model

TITLE: Development of an Android-based Community-Powered Passenger Visibility Platform using Kotlin and Supabase for Public Transport Commuters and Drivers
TEAM: Neuriss

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Register or sign in with Google
    b. Sign out
B. Manage accounts and verify drivers
    c. Change account and role access
    d. Verify or revoke drivers
C. Choose routes
    e. Save a primary route
    f. Switch the active route
    g. Keep the existing waiting request
D. Share a waiting pin
    h. Capture and publish a pin
    i. Retry a waiting request
    j. Cancel or expire a waiting request
E. View route demand
    k. Check route access
    l. Refresh or clear pins
F. Confirm a pickup
    m. Check stopped status and proximity
    n. Retry a proximity check
    o. Resolve a pickup prompt
    p. Reject invalid pickup actions
G. Maintain routes and assignments
    q. Enable or disable routes
    r. Change driver assignments
H. Report and moderate misuse
    s. Submit a misuse report
    t. Review reports and set restrictions
I. Manage security and retention
    u. Manage privileges and recovery
    v. Purge precise coordinates
    w. Review aggregate pilot counts
J. Enable operator route access
    x. Confirm an operator subscription
    y. Grant or revoke operator access

## Actors
1. Passenger
2. Driver
3. Administrator
4. Moderator
5. System Administrator
6. Google Authentication Service
7. Operator Route Administrator

## Generalizations

## Communications
1 -> {A, C, D, H}
2 -> {A, C, E, F, H}
A <- {3, 4, 5, 6, 7}
B <- {3, 5}
F <- 1
G <- 3
H <- 4
I <- 5
J <- {3, 7}

## Relationships
a <- A
b <- A
c <- B
d <- B
e <- C
f <- C
g <- C
h <- D
i <- D
j <- D
E -> k
l <- E
F -> m
n <- F
o <- F
p <- F
q <- G
r <- G
H -> s
t <- H
u <- I
v <- I
w <- I
x <- J
y <- J

## Specifications
A:
- pre-condition: The user can open the Android app or the web panel.
- post-condition: The session and protected view reflect the user's account status and role.
- exception: If Google authentication fails or the account lacks access, then show the sign-in or access error on the current surface.
B:
- pre-condition: The administrator is signed in and has the required account permissions.
- post-condition: Axon applies the authorized role or driver verification change.
- exception: If the actor lacks permission or the eligibility evidence is insufficient, then show the reason on the account management screen.
C:
- pre-condition: The passenger or driver is signed in.
- post-condition: Axon applies the eligible route choice and keeps any open request on its original route.
- exception: If no route is eligible, then show the pending or unavailable state on the route screen.
D:
- pre-condition: The passenger is signed in and has selected an enabled route.
- post-condition: Axon tracks at most one open request for the passenger and removes the pin when that request ends.
- exception: If location or connectivity is unavailable, then explain the failure and offer a retry on the waiting screen.
E:
- pre-condition: The driver is signed in, verified, and assigned to the selected route.
- post-condition: The map shows only current pin locations and statuses from the selected authorized route.
- exception: If route access is lost or pin data is stale, then clear the affected pins and show the unavailable state on the driver map.
F:
- pre-condition: The verified driver is viewing an open request on their selected authorized route.
- post-condition: Axon records one pickup outcome and preserves the original deadline for any request that returns to Waiting.
- exception: If proximity or the response window cannot be verified or a pickup action is late or unauthorized, then show why it was rejected on the driver's map or passenger's waiting screen as appropriate.
G:
- pre-condition: The administrator is signed in and has pilot route management permission.
- post-condition: Axon applies the changed route availability and assignments.
- exception: If the administrator lacks permission or the driver is ineligible, then show the rejection in the web route panel.
H:
- pre-condition: The reporter is a signed-in passenger or driver and can access the waiting or pickup flow.
- post-condition: Axon stores the report and restricts access to the moderation record.
- exception: If the report lacks a usable request reference or review access is denied, then show the error on the report form or moderation panel as appropriate.
I:
- pre-condition: The system administrator has the required service permissions and the pilot has approved its retention and aggregation rules.
- post-condition: Axon applies the retention controls and limits aggregate sharing to eligible groups.
- exception: If an action lacks authorization or a count fails the group-size threshold, then show that access or sharing is unavailable on the corresponding administrative surface.
J:
- pre-condition: The pilot has been validated and the conditional paid scenario has been approved.
- post-condition: The participating operator's access is limited to existing web administration features for its authorized routes while passenger and driver access remains free.
- exception: If the paid scenario lacks approval or the off-platform subscription is unconfirmed, then show that operator access is unavailable in the web panel.

## Basic flow
A:
1. The user chooses Google sign-in on the appropriate surface. -> Axon uses Google authentication to register or sign in the user and grants access according to the account status and role.
2. The signed-in user chooses to sign out. -> Axon ends the session and clears protected route and waiting data from view.
B:
1. The administrator opens an account in the web panel and changes access or roles. -> Axon checks the administrator's permissions and applies the authorized change.
2. The administrator checks the agreed driver eligibility evidence and records or revokes verification. -> Axon saves the driver's verification status.
C:
1. The passenger or driver signs in. -> Axon uses the saved primary route if eligible or prompts the user to choose an eligible route.
2. The passenger or driver saves an eligible primary route or switches the active route. -> Axon saves the preference or applies the switch for this session, respectively.
3. The passenger opens the waiting screen after switching routes. -> Axon shows the active request on its original route and allows the passenger to act on it.
4. The passenger wants to post on a different route while a request is open. -> Axon requires the passenger to cancel the original request before posting another pin.
D:
1. The passenger selects Start waiting and grants foreground location permission. -> Axon explains pin visibility, removal and cancellation on first use and captures one current location.
2. The passenger submits or retries the request. -> Axon shows success only after server acceptance and keeps a single open request across repeated taps or retries.
3. The passenger cancels their own request or leaves it open until its 15-minute server deadline. -> Axon closes the request, removes the pin from server results, and clears expired pins locally at the known deadline.
E:
1. The driver opens the map or returns to the app. -> Axon checks access and shows current waiting locations and statuses on the selected route while withholding passenger identity, contact information, and history.
2. The driver keeps the map open or switches routes. -> Axon refreshes and rechecks access on every read, clears the previous route pins on a switch, and removes expired pins at their known deadlines.
F:
1. The driver selects a pin and acknowledges being safely stopped. -> Axon checks proximity using a current foreground location and offers a retry if it cannot verify proximity. Normal boarding remains available outside Axon.
2. The driver submits a confirmation request. -> Axon creates at most one pending prompt and only opens it if the full server-timed window ends before the original waiting deadline.
3. The passenger confirms or declines from their waiting screen. -> Axon checks authorization, ownership, and both deadlines, then clears the pin for a timely confirmation or returns a still-active request to Waiting on decline.
4. The passenger lets the prompt expire or the driver loses access before completion. -> Axon clears the prompt and returns an otherwise active request to Waiting with its original deadline.
5. The driver or passenger submits a late or competing action. -> Axon rejects invalid actions and keeps a single outcome.
G:
1. The administrator enables or disables a locally recognized route in the web panel. -> Axon updates the route and closes open requests, blocks new pins, and hides existing pins on a disabled route.
2. The administrator grants or revokes an eligible driver's route assignment. -> Axon updates the assignment and enforces any revocation at the next server check.
H:
1. The passenger or driver submits a reason from the waiting or pickup flow. -> Axon records the reason and request reference without precise location.
2. The moderator opens the report and applies or lifts a restriction when warranted. -> Axon restricts access to the action record, applies changes on the next server check, and ends an open passenger request on suspension.
I:
1. The system administrator uses the existing service tools to manage privileged access, security, backups, or recovery. -> The tools apply the authorized operation.
2. The system administrator applies the documented purge schedule. -> Axon purges closed-request coordinates, keeps precise coordinates out of logs and crash reports, and keeps no passenger trails or driver fix histories.
3. The system administrator reviews or shares non-location pilot counts. -> Axon permits aggregate sharing only when the approved minimum group size is met.
J:
1. The authorized administrator verifies the participating operator's subscription off-platform and opens the web panel. -> Axon shows the existing account and route controls.
2. The authorized administrator grants or revokes access using existing account and route controls. -> Axon updates the operator's access to its authorized routes.
3. The operator route administrator opens the web panel. -> Axon checks access and shows the existing administration features for the operator's authorized routes.
```
