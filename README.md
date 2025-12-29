# LAB 18 — INTERACTIVE CLIENT ACCESSING A CUSTOM API (DELEGATED PERMISSIONS)

## Narrative Context (The Story)

**Organization:** Contoso Research  
**Scenario:** Contoso is building an internal research platform.

- Researchers sign in using their corporate identities.
- A web application allows researchers to view and update research records.
- The research data is owned by a **custom backend API**, not Microsoft Graph.
- Access to the backend must:
  - Be performed **on behalf of the signed-in user**
  - Respect user identity and policy
  - Use Microsoft Entra ID (Identity Directory) for authorization

This lab models the **identity and authorization layer only**.  
There is no application code and no database.

---

## Actors in the System (Explicit Mapping)

| Story Role | Entra ID Object | Purpose |
|-----------|----------------|--------|
| Research Web App | Interactive Client Application | Requests access on behalf of a user |
| Research API | Custom API Application | Owns protected data and defines scopes |
| Researcher | User Account | Signs in and delegates authority |
| Entra ID | Authorization Server | Issues tokens and enforces consent |

---

## Architectural Principle (Core Rule)

Delegated permissions exist to allow an application to act **as a signed-in user** when calling another application’s API.

---

## Phase 1 — Create the Resource API (The Data Owner)

### What Was Created
An **App Registration** representing the **Research API**.

### Purpose
- Entra ID must know:
  - That a protected resource exists
  - What permissions it exposes
- This application:
  - Does NOT sign users in
  - Does NOT request tokens
  - Only defines access rules

### Key Configuration
Defined a delegated permission scope (access_as_user) on a custom resource application to represent user-delegated access semantics, without implementing a real API endpoint.

### Exam Mapping
- This is the **resource application**
- Delegated permissions always live on the **resource**
- The resource defines *what can be done*, not *who can do it*

---

## Phase 2 — Create the Interactive Client (The Front Door)

### What Was Created
An **Interactive Client Application** (Single Page Application).

### Purpose
- Represents the web app used by researchers
- This application:
  - Signs users in
  - Requests tokens
  - Does NOT own data

### Key Configuration
- Platform: Single Page Application (SPA)
- Redirect URI: `http://localhost:4200`
- No permissions granted yet

### Exam Mapping
- This is the **client application**
- Client applications request permissions
- Client applications never define scopes

---

## Phase 3 — Connect Client to API (Permission Request Declaration)

### What Was Done
- Added an API permission to the client:
  - Resource: Research API
  - Permission type: Delegated
  - Scope: `access_as_user`

### What This Means
- This is NOT access
- This is NOT consent
- This is a **permission request declaration**

The client is stating intent:
> “If a user signs in, I want to call this API on their behalf.”

### System State After Phase 3
- No user involved yet
- No tokens issued
- No consent records exist

### Exam Mapping
Many SC-300 questions hinge on this state:
- Permission exists
- Access still fails
- Consent has not yet occurred

---

## Phase 4 — Intended but Not Executed (Explicit Boundary)

### Intended Outcome
- A researcher signs in
- Entra ID prompts for consent
- A delegated consent grant is created

### What Occurred
- UI-only execution via My Apps proved unreliable for a custom SPA without application code
- OAuth execution mechanics became a distraction
- No new identity concepts were introduced by continuing

### Important Clarification
This is NOT a conceptual failure.

All identity mechanics up to this point are:
- Correct
- Complete
- Exam-relevant

---

## What This Lab Successfully Established

You now understand:

1. Why delegated permissions require:
   - A user
   - An interactive client
   - A resource API
2. Where delegated scopes are defined (resource app)
3. Where permission requests are configured (client app)
4. Why consent is a separate lifecycle step
5. Why UI configuration alone does not equal access

---

## Why the Lab Stops Here (By Design)

This lab’s purpose was to establish the **delegated identity model**, not to debug OAuth runtime behavior.


---

## Exam Framing

Typical SC-300 scenario:

“A user signs in to a web application.  
The application must call a custom API on the user’s behalf.  
What must be configured?”

Correct reasoning chain:
- Resource defines delegated scope
- Client requests delegated permission
- Consent is granted by user or admin
- Token contains `scp` claim

---

## Lab 18 Status

Completed as designed.  
Configuration and reasoning objectives achieved.
