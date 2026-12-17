# Business Requirements

TITLE: Development of an Android-based Community-Powered Passenger Visibility Platform using Kotlin and Supabase for Public Transport Commuters and Drivers
TEAM: Neuriss

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google.
2. Administrators can manage accounts and roles and verify eligible drivers through the web panel.
3. Passengers and drivers can set a saved primary route and switch their active route within their eligible routes.
4. Passengers can share and cancel one temporary waiting pin for their selected route.
5. Verified drivers can see current passenger demand on the map for their selected authorized route.
6. Verified drivers can request confirmation of a nearby pickup while safely stopped and passengers can confirm or decline it.
7. Administrators can maintain the pilot routes and manage driver assignments through the web panel.
8. Passengers and drivers can report misuse and moderators can review reports and manage account restrictions.
9. System administrators can manage privileged access and retention controls and review non-location pilot counts.
10. Administrators can enable route administration for a participating operator after off-platform subscription confirmation if the paid scenario is approved.
---
-1. The app will refine visual consistency, accessibility beyond the core workflow, language options, and in-app help after the pilot.
-2. The app will tune map refresh performance and validate the waiting window, pickup prompt duration, and GPS tolerance with pilot evidence.
-3. The team will assess privacy impacts and agree on location and backup retention and minimum aggregate group size with the pilot operator before launch.
-4. The team will select the first locally recognized route or service area and agree on driver eligibility evidence before starting the pilot.
-5. The users will be able to make reservations, negotiate fares, or pay for trips only if those features are approved in a later release.
-6. The users will be able to use live driver tracking, arrival estimates, push notifications, and waiting renewal only if those features are approved in a later release.
-7. The users will be able to access ratings, rewards, or analytics dashboards only if those features are approved in a later release.
-8. The team will consider automated operator billing, payment integration, and data resale only as separately approved future features.

## Functional Requirements
1. Google Registration and Sign-in: The system shall allow the users to register or sign in with Google on their assigned Android or web surface and access functions according to their current account status and role.
1. Sign-out: The system shall allow the users to end their session and clear protected route and waiting data from the signed-out view.
2. Account and Role Management: The system shall allow the users to manage account access and assign or revoke authorized roles through the administrative workflow according to their own permissions.
2. Driver Verification: The system shall allow the users to record driver verification against the pilot eligibility evidence and revoke it through the web panel.
3. Primary Route Preference: The system shall allow the users to save or update a primary route from enabled routes available to their role and use it at sign-in when it remains eligible.
3. Active Route Selection: The system shall allow the users to switch routes for the current session without changing the saved preference or moving or closing an open waiting request, and see a pending or unavailable state when no route is eligible.
3. Existing Request Across Route Changes: The system shall allow the users to continue to view and act on an open waiting request on its original route and cancel it before posting a pin to a different route.
4. Start Waiting: The system shall allow the users to read a first-use notice explaining pin visibility, removal and cancellation, grant foreground location permission, and post one current location for the selected enabled route.
4. Server Acceptance and Retry: The system shall allow the users to see success only after the server accepts the pin, retry when the location or connection is unavailable, and avoid duplicate open requests across repeated taps or retries.
4. Cancel and Expire Waiting: The system shall allow the users to cancel their own open pin or have it expire after the initial 15-minute server-timed window, with closed pins removed immediately from server results and expired pins cleared locally at the known deadline.
5. Route Demand Map: The system shall allow the users to view pin location and waiting status only as a verified driver on the selected authorized route, with access rechecked on each read and passenger identity, contacts, and location history withheld.
5. Refresh and Clear Map Pins: The system shall allow the users to refresh demand on return to the app and while the map is open, clear pins when switching routes or losing access or freshness, and clear expired pins at their known deadlines.
6. Request Pickup Confirmation: The system shall allow the users to request one pending in-app pickup prompt as a verified driver on the authorized route after acknowledging a safe stop and passing a proximity check using current foreground location.
6. Handle Uncertain Proximity: The system shall allow the users to retry a failed proximity check when a current fix is available and continue to use normal boarding outside the app.
6. Respond to Pickup Prompt: The system shall allow the users to confirm or decline their own active prompt from the waiting screen when its full server-timed response window fits strictly before the original waiting deadline.
6. Resolve Pickup Outcome: The system shall allow the users to complete pickup and clear the pin on timely passenger confirmation or return an otherwise active request to Waiting on decline, prompt timeout, or driver access revocation, with the original deadline unchanged.
6. Reject Invalid Pickup Actions: The system shall allow the users to submit pickup actions subject to server checks for current authorization, request ownership where applicable, and both deadlines so that late or conflicting actions cannot create multiple outcomes.
7. Maintain Pilot Routes: The system shall allow the users to enable or disable locally recognized pilot routes as an authorized administrator and close open waiting requests, stop new requests, and hide pins when their route is disabled.
7. Manage Driver Route Assignments: The system shall allow the users to grant or revoke eligible drivers' route assignments as an authorized administrator and have revocations take effect on the next server check.
8. Report Misuse: The system shall allow the users to submit a reason from the waiting or pickup flow as a passenger or driver, using a request reference without precise location in the report.
8. Review and Restrict Accounts: The system shall allow the users to review reports and apply or lift restrictions as an authorized moderator, keep a restricted record of moderation actions, and end open passenger requests on suspension with access updated at the next server check.
9. Manage Privileged Access and Backups: The system shall allow the users to manage privileged access, security settings, backups, and recovery through existing service tools as a system administrator.
9. Limit and Purge Location Data: The system shall allow the users to apply the documented purge schedule to precise coordinates for closed requests, keeping precise coordinates out of logs and crash reports and retaining neither passenger location trails nor driver fix histories.
9. Review Pilot Counts: The system shall allow the users to review non-location counts for the pilot and share only aggregates that meet the approved minimum group size.
10. Verify Operator Access: The system shall allow the users to confirm a participating operator's off-platform subscription with an authorized administrator and use the existing web route-administration features for that operator's authorized routes if the paid scenario is approved.
10. Manage Operator Access: The system shall allow the users to grant or revoke route-administration access through existing account and route controls after pilot validation, keeping the passenger and driver features free in the modeled scenario.
```
