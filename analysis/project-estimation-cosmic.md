# Project Estimation (COSMIC)

TITLE: Development of an Android-based Community-Powered Passenger Visibility Platform using Kotlin and Supabase for Public Transport Commuters and Drivers
TEAM: Neuriss

## Estimate

```
# Project Estimation (Target)
Axon

## Data List
Data Group
Accounts
Routes
Driver Route Assignments
Waiting Requests
Misuse Reports
Moderation Actions
Google Authentication Identities

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate users,Authenticate a Google identity,Back-end,A Google-authenticated identity is submitted for registration or sign-in,Android app or internal web panel
Authenticate users,End the Android session,Front-end (Android),The signed-in user selects sign-out,Passenger or Driver
Authenticate users,End the web session,Front-end (Web),The signed-in user selects sign-out,"Administrator, Moderator, System Administrator, or Operator Route Administrator"
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Back-end,A Google-authenticated identity is submitted for registration or sign-in,Android app or internal web panel
Authenticate users: Sign out,End the Android session,Front-end (Android),The signed-in user selects sign-out,Passenger or Driver
Authenticate users: Sign out,End the web session,Front-end (Web),The signed-in user selects sign-out,"Administrator, Moderator, System Administrator, or Operator Route Administrator"
Manage accounts and verify drivers,Change account and role access,Back-end,An authorized account or role change is submitted,Internal web panel
Manage accounts and verify drivers,Change driver verification,Back-end,A driver verification or revocation decision is submitted,Internal web panel
Manage accounts and verify drivers: Change account and role access,Change account and role access,Back-end,An authorized account or role change is submitted,Internal web panel
Manage accounts and verify drivers: Verify or revoke drivers,Change driver verification,Back-end,A driver verification or revocation decision is submitted,Internal web panel
Choose routes,Retrieve eligible routes,Back-end,Eligible routes are requested for sign-in or route selection,Android app
Choose routes,Save an eligible primary route,Back-end,A primary route selection is submitted,Android app
Choose routes,Select the route for the current session,Front-end (Android),The user selects a different eligible route,Passenger or Driver
Choose routes,Retrieve the passenger's original waiting request,Back-end,The waiting screen requests the passenger's current request after a route change,Android app
Choose routes: Save a primary route,Save an eligible primary route,Back-end,A primary route selection is submitted,Android app
Choose routes: Switch the active route,Select the route for the current session,Front-end (Android),The user selects a different eligible route,Passenger or Driver
Choose routes: Keep the existing waiting request,Retrieve the passenger's original waiting request,Back-end,The waiting screen requests the passenger's current request after a route change,Android app
Share a waiting pin,Accept the waiting pin,Back-end,A captured waiting pin is submitted,Android app
Share a waiting pin,Cancel the waiting request,Back-end,The passenger's cancellation is submitted,Android app
Share a waiting pin,Expire waiting windows and clear precise coordinates,Back-end,The configured waiting-expiry schedule is invoked,Server scheduler
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Back-end,A captured waiting pin is submitted,Android app
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Back-end,The pending waiting pin is retransmitted after a failed submission,Android app
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Back-end,The passenger's cancellation is submitted,Android app
Share a waiting pin: Cancel or expire a waiting request,Expire waiting windows and clear precise coordinates,Back-end,The configured waiting-expiry schedule is invoked,Server scheduler
View route demand,Retrieve current demand for the selected route,Back-end,The driver map requests current pins at opening or refresh,Android app
View route demand: Check route access,Return the selected route access outcome,Back-end,The driver map requests demand for the selected route and receives its access outcome,Android app
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Back-end,The driver map requests current pins at opening or refresh,Android app
Confirm a pickup,Request a pickup confirmation,Back-end,The stopped driver's pickup request and current fix are submitted,Android app
Confirm a pickup,Apply the passenger's pickup response,Back-end,The passenger's confirmation or decline is submitted,Android app
Confirm a pickup,Clear a timed-out pickup prompt,Back-end,The configured expiry schedule reaches an unanswered prompt,Server scheduler
Confirm a pickup,Clear a prompt after driver access ends,Back-end,The current waiting state is requested after the initiating driver loses access,Android app
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Back-end,The stopped driver's pickup request and current fix are submitted,Android app
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Back-end,The driver resubmits the pickup request with a current fix,Android app
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Back-end,The passenger's confirmation or decline is submitted,Android app
Confirm a pickup: Resolve a pickup prompt,Clear a timed-out pickup prompt,Back-end,The configured expiry schedule reaches an unanswered prompt,Server scheduler
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Back-end,The current waiting state is requested after the initiating driver loses access,Android app
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Back-end,A late or conflicting pickup response is submitted,Android app
Maintain routes and assignments,Change pilot route availability,Back-end,An enable or disable request for a pilot route is submitted,Internal web panel
Maintain routes and assignments,Change a driver route assignment,Back-end,An eligible driver's route grant or revocation is submitted,Internal web panel
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Back-end,An enable or disable request for a pilot route is submitted,Internal web panel
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Back-end,An eligible driver's route grant or revocation is submitted,Internal web panel
Report and moderate misuse,Record a misuse report,Back-end,A misuse reason and waiting request reference are submitted,Android app
Report and moderate misuse,Review the report,Back-end,The moderator requests to review a report,Internal web panel
Report and moderate misuse,Apply or lift an account restriction,Back-end,A suspension or restoration decision is submitted,Internal web panel
Report and moderate misuse: Submit a misuse report,Record a misuse report,Back-end,A misuse reason and waiting request reference are submitted,Android app
Report and moderate misuse: Review reports and set restrictions,Review the report,Back-end,The moderator requests to review a report,Internal web panel
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Back-end,A suspension or restoration decision is submitted,Internal web panel
Manage security and retention,Change privileged account access,,The system administrator requests a privilege change through existing service tools,System Administrator
Manage security and retention,Expire waiting windows and clear precise coordinates,Back-end,The configured waiting-expiry schedule is invoked,Server scheduler
Manage security and retention,Return eligible non-location pilot counts,Back-end,The system administrator requests pilot counts through authorized service access,System Administrator
Manage security and retention: Manage privileges and recovery,Change privileged account access,,The system administrator requests a privilege change through existing service tools,System Administrator
Manage security and retention: Purge precise coordinates,Expire waiting windows and clear precise coordinates,Back-end,The configured waiting-expiry schedule is invoked,Server scheduler
Manage security and retention: Review aggregate pilot counts,Return eligible non-location pilot counts,Back-end,The system administrator requests pilot counts through authorized service access,System Administrator
Enable operator route access,Retrieve conditional operator route access,Back-end,Existing route administration is requested after off-platform confirmation,Internal web panel
Enable operator route access,Change authorized operator route access,Back-end,An authorized operator access grant or revocation is submitted,Internal web panel
Enable operator route access: Confirm an operator subscription,Retrieve conditional operator route access,Back-end,Existing route administration is requested after off-platform confirmation,Internal web panel
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Back-end,An authorized operator access grant or revocation is submitted,Internal web panel

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate users,Authenticate a Google identity,Entry,Google Authentication Identities
Authenticate users,Authenticate a Google identity,Read,Google Authentication Identities
Authenticate users,Authenticate a Google identity,Read,Accounts
Authenticate users,Authenticate a Google identity,Write,Accounts
Authenticate users,Authenticate a Google identity,Exit,Accounts
Authenticate users,End the Android session,Entry,Accounts
Authenticate users,End the Android session,Exit,Accounts
Authenticate users,End the web session,Entry,Accounts
Authenticate users,End the web session,Exit,Accounts
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Entry,Google Authentication Identities
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Read,Google Authentication Identities
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Read,Accounts
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Write,Accounts
Authenticate users: Register or sign in with Google,Authenticate a Google identity,Exit,Accounts
Authenticate users: Sign out,End the Android session,Entry,Accounts
Authenticate users: Sign out,End the Android session,Exit,Accounts
Authenticate users: Sign out,End the web session,Entry,Accounts
Authenticate users: Sign out,End the web session,Exit,Accounts
Manage accounts and verify drivers,Change account and role access,Entry,Accounts
Manage accounts and verify drivers,Change account and role access,Read,Accounts
Manage accounts and verify drivers,Change account and role access,Write,Accounts
Manage accounts and verify drivers,Change account and role access,Exit,Accounts
Manage accounts and verify drivers,Change driver verification,Entry,Accounts
Manage accounts and verify drivers,Change driver verification,Read,Accounts
Manage accounts and verify drivers,Change driver verification,Write,Accounts
Manage accounts and verify drivers,Change driver verification,Exit,Accounts
Manage accounts and verify drivers: Change account and role access,Change account and role access,Entry,Accounts
Manage accounts and verify drivers: Change account and role access,Change account and role access,Read,Accounts
Manage accounts and verify drivers: Change account and role access,Change account and role access,Write,Accounts
Manage accounts and verify drivers: Change account and role access,Change account and role access,Exit,Accounts
Manage accounts and verify drivers: Verify or revoke drivers,Change driver verification,Entry,Accounts
Manage accounts and verify drivers: Verify or revoke drivers,Change driver verification,Read,Accounts
Manage accounts and verify drivers: Verify or revoke drivers,Change driver verification,Write,Accounts
Manage accounts and verify drivers: Verify or revoke drivers,Change driver verification,Exit,Accounts
Choose routes,Retrieve eligible routes,Entry,Accounts
Choose routes,Retrieve eligible routes,Read,Accounts
Choose routes,Retrieve eligible routes,Read,Routes
Choose routes,Retrieve eligible routes,Read,Driver Route Assignments
Choose routes,Retrieve eligible routes,Exit,Routes
Choose routes,Save an eligible primary route,Entry,Routes
Choose routes,Save an eligible primary route,Read,Accounts
Choose routes,Save an eligible primary route,Read,Routes
Choose routes,Save an eligible primary route,Read,Driver Route Assignments
Choose routes,Save an eligible primary route,Write,Accounts
Choose routes,Save an eligible primary route,Exit,Routes
Choose routes,Select the route for the current session,Entry,Routes
Choose routes,Select the route for the current session,Exit,Routes
Choose routes,Retrieve the passenger's original waiting request,Entry,Accounts
Choose routes,Retrieve the passenger's original waiting request,Read,Accounts
Choose routes,Retrieve the passenger's original waiting request,Read,Waiting Requests
Choose routes,Retrieve the passenger's original waiting request,Exit,Waiting Requests
Choose routes: Save a primary route,Save an eligible primary route,Entry,Routes
Choose routes: Save a primary route,Save an eligible primary route,Read,Accounts
Choose routes: Save a primary route,Save an eligible primary route,Read,Routes
Choose routes: Save a primary route,Save an eligible primary route,Read,Driver Route Assignments
Choose routes: Save a primary route,Save an eligible primary route,Write,Accounts
Choose routes: Save a primary route,Save an eligible primary route,Exit,Routes
Choose routes: Switch the active route,Select the route for the current session,Entry,Routes
Choose routes: Switch the active route,Select the route for the current session,Exit,Routes
Choose routes: Keep the existing waiting request,Retrieve the passenger's original waiting request,Entry,Accounts
Choose routes: Keep the existing waiting request,Retrieve the passenger's original waiting request,Read,Accounts
Choose routes: Keep the existing waiting request,Retrieve the passenger's original waiting request,Read,Waiting Requests
Choose routes: Keep the existing waiting request,Retrieve the passenger's original waiting request,Exit,Waiting Requests
Share a waiting pin,Accept the waiting pin,Entry,Waiting Requests
Share a waiting pin,Accept the waiting pin,Read,Accounts
Share a waiting pin,Accept the waiting pin,Read,Routes
Share a waiting pin,Accept the waiting pin,Read,Waiting Requests
Share a waiting pin,Accept the waiting pin,Write,Waiting Requests
Share a waiting pin,Accept the waiting pin,Exit,Waiting Requests
Share a waiting pin,Cancel the waiting request,Entry,Waiting Requests
Share a waiting pin,Cancel the waiting request,Read,Accounts
Share a waiting pin,Cancel the waiting request,Read,Waiting Requests
Share a waiting pin,Cancel the waiting request,Write,Waiting Requests
Share a waiting pin,Cancel the waiting request,Exit,Waiting Requests
Share a waiting pin,Expire waiting windows and clear precise coordinates,Entry,Waiting Requests
Share a waiting pin,Expire waiting windows and clear precise coordinates,Read,Waiting Requests
Share a waiting pin,Expire waiting windows and clear precise coordinates,Write,Waiting Requests
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Entry,Waiting Requests
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Read,Accounts
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Read,Routes
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Read,Waiting Requests
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Write,Waiting Requests
Share a waiting pin: Capture and publish a pin,Accept the waiting pin,Exit,Waiting Requests
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Entry,Waiting Requests
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Read,Accounts
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Read,Routes
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Read,Waiting Requests
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Write,Waiting Requests
Share a waiting pin: Retry a waiting request,Retry the waiting pin submission,Exit,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Entry,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Read,Accounts
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Read,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Write,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Cancel the waiting request,Exit,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Expire waiting windows and clear precise coordinates,Entry,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Expire waiting windows and clear precise coordinates,Read,Waiting Requests
Share a waiting pin: Cancel or expire a waiting request,Expire waiting windows and clear precise coordinates,Write,Waiting Requests
View route demand,Retrieve current demand for the selected route,Entry,Routes
View route demand,Retrieve current demand for the selected route,Read,Accounts
View route demand,Retrieve current demand for the selected route,Read,Routes
View route demand,Retrieve current demand for the selected route,Read,Driver Route Assignments
View route demand,Retrieve current demand for the selected route,Read,Waiting Requests
View route demand,Retrieve current demand for the selected route,Exit,Waiting Requests
View route demand: Check route access,Return the selected route access outcome,Entry,Routes
View route demand: Check route access,Return the selected route access outcome,Read,Accounts
View route demand: Check route access,Return the selected route access outcome,Read,Routes
View route demand: Check route access,Return the selected route access outcome,Read,Driver Route Assignments
View route demand: Check route access,Return the selected route access outcome,Exit,Routes
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Entry,Routes
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Read,Accounts
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Read,Routes
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Read,Driver Route Assignments
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Read,Waiting Requests
View route demand: Refresh or clear pins,Retrieve current demand for the selected route,Exit,Waiting Requests
Confirm a pickup,Request a pickup confirmation,Entry,Waiting Requests
Confirm a pickup,Request a pickup confirmation,Read,Accounts
Confirm a pickup,Request a pickup confirmation,Read,Routes
Confirm a pickup,Request a pickup confirmation,Read,Driver Route Assignments
Confirm a pickup,Request a pickup confirmation,Read,Waiting Requests
Confirm a pickup,Request a pickup confirmation,Write,Waiting Requests
Confirm a pickup,Request a pickup confirmation,Exit,Waiting Requests
Confirm a pickup,Apply the passenger's pickup response,Entry,Waiting Requests
Confirm a pickup,Apply the passenger's pickup response,Read,Accounts
Confirm a pickup,Apply the passenger's pickup response,Read,Routes
Confirm a pickup,Apply the passenger's pickup response,Read,Driver Route Assignments
Confirm a pickup,Apply the passenger's pickup response,Read,Waiting Requests
Confirm a pickup,Apply the passenger's pickup response,Write,Waiting Requests
Confirm a pickup,Apply the passenger's pickup response,Exit,Waiting Requests
Confirm a pickup,Clear a timed-out pickup prompt,Entry,Waiting Requests
Confirm a pickup,Clear a timed-out pickup prompt,Read,Waiting Requests
Confirm a pickup,Clear a timed-out pickup prompt,Write,Waiting Requests
Confirm a pickup,Clear a prompt after driver access ends,Entry,Waiting Requests
Confirm a pickup,Clear a prompt after driver access ends,Read,Accounts
Confirm a pickup,Clear a prompt after driver access ends,Read,Routes
Confirm a pickup,Clear a prompt after driver access ends,Read,Driver Route Assignments
Confirm a pickup,Clear a prompt after driver access ends,Read,Waiting Requests
Confirm a pickup,Clear a prompt after driver access ends,Write,Waiting Requests
Confirm a pickup,Clear a prompt after driver access ends,Exit,Waiting Requests
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Entry,Waiting Requests
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Read,Accounts
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Read,Routes
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Read,Driver Route Assignments
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Read,Waiting Requests
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Write,Waiting Requests
Confirm a pickup: Check stopped status and proximity,Request a pickup confirmation,Exit,Waiting Requests
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Entry,Waiting Requests
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Read,Accounts
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Read,Routes
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Read,Driver Route Assignments
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Read,Waiting Requests
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Write,Waiting Requests
Confirm a pickup: Retry a proximity check,Retry the pickup confirmation request,Exit,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Entry,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Read,Accounts
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Read,Routes
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Read,Driver Route Assignments
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Read,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Write,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Apply the passenger's pickup response,Exit,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a timed-out pickup prompt,Entry,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a timed-out pickup prompt,Read,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a timed-out pickup prompt,Write,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Entry,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Read,Accounts
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Read,Routes
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Read,Driver Route Assignments
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Read,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Write,Waiting Requests
Confirm a pickup: Resolve a pickup prompt,Clear a prompt after driver access ends,Exit,Waiting Requests
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Entry,Waiting Requests
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Read,Accounts
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Read,Routes
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Read,Driver Route Assignments
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Read,Waiting Requests
Confirm a pickup: Reject invalid pickup actions,Return the rejected pickup outcome,Exit,Waiting Requests
Maintain routes and assignments,Change pilot route availability,Entry,Routes
Maintain routes and assignments,Change pilot route availability,Read,Accounts
Maintain routes and assignments,Change pilot route availability,Read,Routes
Maintain routes and assignments,Change pilot route availability,Write,Routes
Maintain routes and assignments,Change pilot route availability,Read,Waiting Requests
Maintain routes and assignments,Change pilot route availability,Write,Waiting Requests
Maintain routes and assignments,Change pilot route availability,Exit,Routes
Maintain routes and assignments,Change a driver route assignment,Entry,Driver Route Assignments
Maintain routes and assignments,Change a driver route assignment,Read,Accounts
Maintain routes and assignments,Change a driver route assignment,Read,Routes
Maintain routes and assignments,Change a driver route assignment,Read,Driver Route Assignments
Maintain routes and assignments,Change a driver route assignment,Write,Driver Route Assignments
Maintain routes and assignments,Change a driver route assignment,Exit,Driver Route Assignments
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Entry,Routes
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Read,Accounts
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Read,Routes
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Write,Routes
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Read,Waiting Requests
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Write,Waiting Requests
Maintain routes and assignments: Enable or disable routes,Change pilot route availability,Exit,Routes
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Entry,Driver Route Assignments
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Read,Accounts
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Read,Routes
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Read,Driver Route Assignments
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Write,Driver Route Assignments
Maintain routes and assignments: Change driver assignments,Change a driver route assignment,Exit,Driver Route Assignments
Report and moderate misuse,Record a misuse report,Entry,Misuse Reports
Report and moderate misuse,Record a misuse report,Read,Accounts
Report and moderate misuse,Record a misuse report,Read,Routes
Report and moderate misuse,Record a misuse report,Read,Driver Route Assignments
Report and moderate misuse,Record a misuse report,Read,Waiting Requests
Report and moderate misuse,Record a misuse report,Write,Misuse Reports
Report and moderate misuse,Record a misuse report,Exit,Misuse Reports
Report and moderate misuse,Review the report,Entry,Misuse Reports
Report and moderate misuse,Review the report,Read,Accounts
Report and moderate misuse,Review the report,Read,Misuse Reports
Report and moderate misuse,Review the report,Write,Misuse Reports
Report and moderate misuse,Review the report,Exit,Misuse Reports
Report and moderate misuse,Apply or lift an account restriction,Entry,Moderation Actions
Report and moderate misuse,Apply or lift an account restriction,Read,Accounts
Report and moderate misuse,Apply or lift an account restriction,Read,Misuse Reports
Report and moderate misuse,Apply or lift an account restriction,Write,Accounts
Report and moderate misuse,Apply or lift an account restriction,Write,Moderation Actions
Report and moderate misuse,Apply or lift an account restriction,Read,Waiting Requests
Report and moderate misuse,Apply or lift an account restriction,Write,Waiting Requests
Report and moderate misuse,Apply or lift an account restriction,Exit,Moderation Actions
Report and moderate misuse: Submit a misuse report,Record a misuse report,Entry,Misuse Reports
Report and moderate misuse: Submit a misuse report,Record a misuse report,Read,Accounts
Report and moderate misuse: Submit a misuse report,Record a misuse report,Read,Routes
Report and moderate misuse: Submit a misuse report,Record a misuse report,Read,Driver Route Assignments
Report and moderate misuse: Submit a misuse report,Record a misuse report,Read,Waiting Requests
Report and moderate misuse: Submit a misuse report,Record a misuse report,Write,Misuse Reports
Report and moderate misuse: Submit a misuse report,Record a misuse report,Exit,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Review the report,Entry,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Review the report,Read,Accounts
Report and moderate misuse: Review reports and set restrictions,Review the report,Read,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Review the report,Write,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Review the report,Exit,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Entry,Moderation Actions
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Read,Accounts
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Read,Misuse Reports
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Write,Accounts
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Write,Moderation Actions
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Read,Waiting Requests
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Write,Waiting Requests
Report and moderate misuse: Review reports and set restrictions,Apply or lift an account restriction,Exit,Moderation Actions
Manage security and retention,Change privileged account access,Entry,Accounts
Manage security and retention,Change privileged account access,Read,Accounts
Manage security and retention,Change privileged account access,Write,Accounts
Manage security and retention,Change privileged account access,Exit,Accounts
Manage security and retention,Expire waiting windows and clear precise coordinates,Entry,Waiting Requests
Manage security and retention,Expire waiting windows and clear precise coordinates,Read,Waiting Requests
Manage security and retention,Expire waiting windows and clear precise coordinates,Write,Waiting Requests
Manage security and retention,Return eligible non-location pilot counts,Entry,Waiting Requests
Manage security and retention,Return eligible non-location pilot counts,Read,Accounts
Manage security and retention,Return eligible non-location pilot counts,Read,Waiting Requests
Manage security and retention,Return eligible non-location pilot counts,Exit,Waiting Requests
Manage security and retention: Manage privileges and recovery,Change privileged account access,Entry,Accounts
Manage security and retention: Manage privileges and recovery,Change privileged account access,Read,Accounts
Manage security and retention: Manage privileges and recovery,Change privileged account access,Write,Accounts
Manage security and retention: Manage privileges and recovery,Change privileged account access,Exit,Accounts
Manage security and retention: Purge precise coordinates,Expire waiting windows and clear precise coordinates,Entry,Waiting Requests
Manage security and retention: Purge precise coordinates,Expire waiting windows and clear precise coordinates,Read,Waiting Requests
Manage security and retention: Purge precise coordinates,Expire waiting windows and clear precise coordinates,Write,Waiting Requests
Manage security and retention: Review aggregate pilot counts,Return eligible non-location pilot counts,Entry,Waiting Requests
Manage security and retention: Review aggregate pilot counts,Return eligible non-location pilot counts,Read,Accounts
Manage security and retention: Review aggregate pilot counts,Return eligible non-location pilot counts,Read,Waiting Requests
Manage security and retention: Review aggregate pilot counts,Return eligible non-location pilot counts,Exit,Waiting Requests
Enable operator route access,Retrieve conditional operator route access,Entry,Accounts
Enable operator route access,Retrieve conditional operator route access,Read,Accounts
Enable operator route access,Retrieve conditional operator route access,Read,Routes
Enable operator route access,Retrieve conditional operator route access,Exit,Routes
Enable operator route access,Change authorized operator route access,Entry,Accounts
Enable operator route access,Change authorized operator route access,Read,Accounts
Enable operator route access,Change authorized operator route access,Read,Routes
Enable operator route access,Change authorized operator route access,Write,Accounts
Enable operator route access,Change authorized operator route access,Exit,Routes
Enable operator route access: Confirm an operator subscription,Retrieve conditional operator route access,Entry,Accounts
Enable operator route access: Confirm an operator subscription,Retrieve conditional operator route access,Read,Accounts
Enable operator route access: Confirm an operator subscription,Retrieve conditional operator route access,Read,Routes
Enable operator route access: Confirm an operator subscription,Retrieve conditional operator route access,Exit,Routes
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Entry,Accounts
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Read,Accounts
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Read,Routes
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Write,Accounts
Enable operator route access: Grant or revoke operator access,Change authorized operator route access,Exit,Routes
```
