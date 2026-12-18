# Project Estimation (IFPUG-FPA)

TITLE: Development of an Android-based Community-Powered Passenger Visibility Platform using Kotlin and Supabase for Public Transport Commuters and Drivers
TEAM: Neuriss

## Estimate

```
# Project Estimation (Target)
Axon

## Data List
Data Group,Function Code,DET,RET
Accounts,ILF,6,1
Routes,ILF,3,1
Driver Route Assignments,ILF,3,1
Waiting Requests,ILF,12,2
Misuse Reports,ILF,8,1
Moderation Actions,ILF,5,1
Google Authentication Identities,EIF,1,1

## Process List
Process,Function Code,DET,FTR
Authenticate users,EI,8,2
Authenticate users: Register or sign in with Google,EI,7,2
Authenticate users: Sign out,EI,2,0
Manage accounts and verify drivers,EI,5,1
Manage accounts and verify drivers: Change account and role access,EI,4,1
Manage accounts and verify drivers: Verify or revoke drivers,EI,3,1
Choose routes,EI,12,4
Choose routes: Save a primary route,EI,3,3
Choose routes: Switch the active route,EI,4,3
Choose routes: Keep the existing waiting request,EQ,7,2
Share a waiting pin,EI,9,3
Share a waiting pin: Capture and publish a pin,EI,7,3
Share a waiting pin: Retry a waiting request,EI,7,3
Share a waiting pin: Cancel or expire a waiting request,EI,6,2
View route demand,EO,9,4
View route demand: Check route access,EQ,2,3
View route demand: Refresh or clear pins,EO,8,4
Confirm a pickup,EI,15,4
Confirm a pickup: Check stopped status and proximity,EO,6,4
Confirm a pickup: Retry a proximity check,EO,6,4
Confirm a pickup: Resolve a pickup prompt,EI,8,4
Confirm a pickup: Reject invalid pickup actions,EO,5,4
Maintain routes and assignments,EI,5,4
Maintain routes and assignments: Enable or disable routes,EI,3,3
Maintain routes and assignments: Change driver assignments,EI,4,4
Report and moderate misuse,EI,11,6
Report and moderate misuse: Submit a misuse report,EI,4,5
Report and moderate misuse: Review reports and set restrictions,EI,11,4
Manage security and retention,EI,8,2
Manage security and retention: Manage privileges and recovery,EI,4,1
Manage security and retention: Purge precise coordinates,EI,1,1
Manage security and retention: Review aggregate pilot counts,EO,3,2
Enable operator route access,EI,4,2
Enable operator route access: Confirm an operator subscription,EQ,3,2
Enable operator route access: Grant or revoke operator access,EI,4,2
```
