# Microsoft Entra ID - Hybrid Identity & Access Lab

![Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?logo=microsoftazure&logoColor=white)
![Entra Connect](https://img.shields.io/badge/Entra_Connect-Hybrid_Sync-0078D4?logo=microsoft&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0_%2F_OIDC-EB5424?logo=auth0&logoColor=white)
![Conditional Access](https://img.shields.io/badge/Conditional_Access-MFA-success)

Extends the on-premises [Active Directory lab](https://github.com/ofektko/ad-hyperv-enterprise-lab) into the cloud:
on-prem identities are synchronized to a Microsoft Entra ID tenant with **Entra Connect**, access to a registered
API is protected by a **Conditional Access** policy that enforces **MFA**, and administration is delegated through
**least-privilege directory roles**.

> Tenant, application and security identifiers are covered or cropped out. The users shown are fictional test accounts.

---

## Architecture

```mermaid
flowchart LR
    subgraph OnPrem["On-premises (Hyper-V lab) - lab.local"]
        AD[(Active Directory<br/>DC01)]
        EC[Entra Connect Sync<br/>Password Hash Sync]
        AD --> EC
    end

    subgraph Cloud["Microsoft Entra ID tenant"]
        U[Synced users<br/>+ cloud-only test users]
        CA{{Conditional Access<br/>Require MFA}}
        APP[App registration<br/>protected API]
        R[Directory roles<br/>Helpdesk Administrator]
        LOG[Sign-in & audit logs]
    end

    EC -->|users, attributes,<br/>password hashes| U
    U -->|sign-in| CA --> APP
    R -.delegated admin.-> U
    U --> LOG
```

---

## 1. Hybrid identity with Entra Connect Sync

| Setting | Value |
|---|---|
| Sync engine | Microsoft Entra Connect Sync (installed in the lab) |
| Source directory | `lab.local` (DC01) |
| Authentication | **Password Hash Synchronization** - users sign in to the cloud with their AD password |
| Federation / PTA / Seamless SSO | Not used |

![Entra Connect status](docs/screenshots/entra-connect-sync.jpg)

Users created by the [onboarding script](https://github.com/ofektko/ad-hyperv-enterprise-lab/blob/main/scripts/Invoke-UserOnboarding.ps1)
in AD appear in Entra ID with their on-premises anchor attributes - SAM account name, on-prem UPN, distinguished
name, SID and immutable ID. This test user had already been offboarded, so its distinguished name shows `OU=Disabled-Users`:

![Synced user](docs/screenshots/hybrid-synced-user.jpg)

### Observations
- **Lifecycle flows from AD.** An account disabled and moved to `OU=Disabled-Users` on-prem shows up in Entra ID
  as *Account enabled: No* after the next sync cycle - the cloud never has to be touched during offboarding.
- **Non-routable UPN suffix.** On-prem UPNs end in `@lab.local`, which cannot be verified in Entra ID, so synced
  users received `@<tenant>.onmicrosoft.com` cloud UPNs. In production the fix is to add a routable UPN suffix
  in AD (matching a verified domain) *before* the first sync.
- **Authoritative source.** Synced attributes are read-only in the portal; changes must be made in AD.

---

## 2. Conditional Access - MFA in front of an API

| | |
|---|---|
| **What it does** | Requires MFA before a user can reach the custom API |
| **Users** | Specific test user |
| **Target resource** | The custom API app registration |
| **Grant** | Require multifactor authentication |
| **State** | On |
| **Name in the lab** | `Block-External-API-Access` |

> **Lesson learned: name a policy after what it does.** The lab name says "block", but the policy grants access after
> MFA. Someone reading a list of policies during an incident would be misled. Today I would call it
> `Require-MFA-Custom-API`. The screenshots show the original name, because the policy became read-only when the
> Premium trial ended.

![Conditional Access policy](docs/screenshots/conditional-access-policy.jpg)
![Grant - require MFA](docs/screenshots/conditional-access-grant-mfa.jpg)

When the targeted user signed in to the API's client app, Entra ID interrupted the sign-in and required
registration of Microsoft Authenticator before issuing a token - the policy, not a tenant-wide default, was the
trigger.

> Conditional Access requires Entra ID P1/P2. The policy was built during a Premium trial; the tenant has since
> reverted to the Free tier, so the portal now marks the policy as unmanageable until a licence is applied.

---

## 3. App registration & the OAuth 2.0 / OIDC sign-in flow

A client app and an API were registered to observe the flow behind *"Sign in with Microsoft"*.

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant E as Entra ID
    participant C as Client app (redirect URI)
    U->>E: /oauth2/v2.0/authorize (client_id, scope, redirect_uri)
    E->>U: Password prompt
    U->>E: Credentials
    E->>E: Check app assignment and Conditional Access -> MFA required
    U->>E: MFA (Microsoft Authenticator)
    E->>C: Redirect to registered URI with tokens / code
```

| Test | Result |
|---|---|
| User **not assigned** to the app (*Assignment required = Yes*) | Sign-in blocked by Entra ID |
| Assigned user | Login -> MFA challenge -> redirect with tokens |
| Redirect to an unreachable host | Token was issued and visible in the URL fragment; the failure was the browser reaching the redirect target, not authentication |
| Second sign-in in the same browser session | No password prompt - existing session cookie (SSO) reused |

### Takeaways
- **ID token vs. access token** - the ID token tells the *client* who signed in; the access token is what the client presents to the *API*. Both are signed JWTs whose claims (UPN, tenant, audience, scopes, expiry) can be decoded.
- **Redirect URIs are an allow-list** for where Entra ID will deliver tokens.
- Returning tokens directly in the URL (implicit flow) was useful for testing, but production apps should use the **authorization code flow with PKCE** via a library such as MSAL, and implicit grant should be disabled.

---

## 4. Least-privilege administration

Day-to-day administration is delegated with built-in roles instead of Global Administrator:

| Role | Assigned to | Can | Cannot |
|---|---|---|---|
| Helpdesk Administrator | Test helpdesk account | Reset passwords of non-admin users and other Helpdesk Administrators | Create/delete users, change roles, reset passwords of higher-privileged admins |

![Role assignment](docs/screenshots/role-assignment-helpdesk.jpg)

---

## 5. Monitoring - sign-in logs

Interactive sign-ins were reviewed to trace each authentication: application, resource, status and whether
Conditional Access applied. An *Interrupted* entry followed by *Success* is a sign-in that paused for
an additional step (such as an MFA or "stay signed in" prompt) and then completed. The entries below are Azure portal
sign-ins, which the policy does not target, so Conditional Access shows *Not applied*.

![Sign-in logs](docs/screenshots/sign-in-logs.jpg)

---

## Not covered (licensing)
Dynamic membership groups and self-service password reset for users require Entra ID P1/P2 and are not part of
this lab in its current Free-tier state.

---

**Author:** [Ofek Cohen](https://github.com/Ofektko) - IT Team Lead | Windows infrastructure, identity and endpoint management
