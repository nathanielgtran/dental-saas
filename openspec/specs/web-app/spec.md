# web-app Specification

## Purpose
The React web app: session handling, routing, permission-gated navigation, organisation and location switching, and the account screens.

## Requirements
### Requirement: Signed-in screens need a session
The web app SHALL load the current session before rendering any signed-in screen. When the API answers 401, the app SHALL redirect to the sign-in screen and remember the original location so the user returns there after signing in. A 401 on a public screen (sign-in, forgot password, reset password, invitation) SHALL NOT trigger the redirect.

#### Scenario: Expired session
- **WHEN** a signed-in user's session expires and any request returns 401
- **THEN** the app navigates to the sign-in screen with the current location as the redirect target

#### Scenario: Wrong password
- **WHEN** the sign-in request returns 401 on the sign-in screen
- **THEN** the app stays on the sign-in screen, clears the password field and shows the error

#### Scenario: Safe redirect after sign-in
- **WHEN** the redirect target is not a same-app path (for example `//example.com`)
- **THEN** the app navigates to the home screen instead

### Requirement: Same-origin API access
In development the app SHALL reach the API only through the dev server's `/api` proxy, so the session cookie is same-origin and no cross-origin requests are made.

#### Scenario: API call from the browser
- **WHEN** the app calls an API endpoint
- **THEN** the request goes to the web app's own origin under `/api`

### Requirement: Permission-gated navigation
The settings navigation SHALL show Locations, Users and Audit log only to members holding `locations:manage`, `members:manage` and `audit:read` respectively. A screen opened by URL without its permission SHALL show a "Not available" message instead of its content. The API remains the authority; the web app only avoids showing a broken page.

#### Scenario: Front desk user
- **WHEN** a member without settings permissions is signed in
- **THEN** the navigation shows only Home and no Settings section

#### Scenario: Direct URL without permission
- **WHEN** a member without `audit:read` opens the audit log URL
- **THEN** the screen shows "Not available"

### Requirement: Organisation and location switching
The app SHALL show organisation and location switchers when the session has an active organisation, and an organisation picker when it has none. Switching organisation SHALL discard cached data belonging to the previous organisation and return to the home screen. Switching location SHALL refetch location-scoped data. Signing out SHALL clear all cached data even if the sign-out request fails.

#### Scenario: Switch organisation
- **WHEN** a user belonging to two organisations switches the active organisation
- **THEN** the session is updated, the app returns to the home screen and cached queries other than the session are reset

#### Scenario: No active organisation
- **WHEN** the session has no active organisation
- **THEN** the app shows the organisation picker instead of the navigation and content

#### Scenario: Sign out with a dead session
- **WHEN** the user signs out and the request fails
- **THEN** the app still navigates to sign in and clears its cache

### Requirement: Account screens
The app SHALL provide public screens for sign-in, requesting a password reset, completing a reset from an emailed token, and accepting an invitation from an emailed token. Signed-in screens SHALL be: home, locations, users and audit log.

#### Scenario: Password reset request
- **WHEN** a visitor submits the forgot-password form
- **THEN** the app submits the email to the API and shows a confirmation without revealing whether the address has an account

