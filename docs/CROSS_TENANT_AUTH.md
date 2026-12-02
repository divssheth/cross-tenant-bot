# Cross-Tenant Authentication Guide

## The 1-Sentence Mental Model

> **Azure Bot Service** bridges the tenants for *chat* (so your single-tenant **UAMI** works cross-tenant), while a separate **multi-tenant App Registration + RSC** bridges the tenants for *Microsoft Graph* (because a UAMI can't acquire tokens from another tenant).

There is **no user sign-in (OAuth)** anywhere in this architecture.

---

## Architecture Overview

![Cross-Tenant Authentication Architecture](./cross-tenant-auth-overview.png)

---

## Step-by-Step Token Sequence

![Cross-Tenant Token Sequence](./cross-tenant-auth-sequence.png)

---

## The 4 Auth Flows in Code

### 1. Inbound Chat (Teams in Tenant B → Bot in Tenant A)
* Teams never calls your bot directly; it goes through **Azure Bot Service**, which sends a Bot Framework JWT with `aud = AZURE_CLIENT_ID` (your UAMI).
* [`conditional_jwt_middleware`](../src/app/start_server.py) validates the token via `JwtTokenValidator(auth_config)`, where `auth_config` in [`__main__.py`](../src/app/__main__.py) uses `AuthTypes.user_managed_identity` with `client_id = AZURE_CLIENT_ID`.
* [`UserContext._extract_tenant_id`](../src/app/__main__.py) reads `activity.channel_data["tenant"]["id"]` to identify the customer's tenant.

### 2. Outbound Chat (Bot in Tenant A → Teams in Tenant B)
* [`MsalConnectionManager`](../src/app/__main__.py) is configured with `AuthTypes.user_managed_identity` and passed to `CloudAdapter`.
* Your bot gets a token using its UAMI (no secrets) and sends the reply to Azure Bot Service, which routes it back to Tenant B.

### 3. Bot → Your Own Azure Resources (Inside Tenant A)
* **Azure AI Foundry:** [`FoundryAgentClient._get_credential`](../src/app/agents/foundry_agent_client.py) and [`_create_async_credential`](../src/app/agents/license_agent.py) use `ManagedIdentityCredential(client_id=AZURE_CLIENT_ID)`.
* **Azure Key Vault:** [`get_client_secret_from_keyvault`](../src/app/graph_rsc_client.py) uses `ManagedIdentityCredential` to fetch the Graph app secret and caches it in memory.

### 4. Bot → Customer's Graph API (Tenant A → Tenant B, Optional)
* **Why a second identity is required:** A UAMI is strictly **single-tenant** (Tenant A) and cannot request tokens from Tenant B's Entra ID.
* [`get_app_token`](../src/app/graph_rsc_client.py) fetches the secret for `GRAPH_APP_ID` from Key Vault (via UAMI) and runs an OAuth2 `client_credentials` POST directly against `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token`, using the `tenant_id` from the incoming Teams activity.
* **Why no tenant admin consent or user login is needed:** Installing the Teams app into a Team grants **Resource-Specific Consent (RSC)** (`ChannelMessage.Read.Group`, etc.) scoped *only* to that Team. The resulting JWT intentionally has `roles: []` (verified by [`log_token_claims`](../src/app/graph_rsc_client.py)).

---

## How the Teams Manifest Glues Both Identities Together

In [`packages/teams/manifest.json`](../packages/teams/manifest.json):

| Manifest field | Identity | Purpose |
|---|---|---|
| `bots[0].botId` | `AZURE_CLIENT_ID` (UAMI) | Chat messaging via Azure Bot Service |
| `webApplicationInfo.id` | `GRAPH_APP_ID` (Multi-tenant App) | Microsoft Graph API + RSC permissions (`authorization.permissions.resourceSpecific`) |

---

## Do You Need Multi-Tenant App Reg + RSC If You Only Want Chat (No Graph)?

**No.** If you do **not** need Microsoft Graph API access in the customer's tenant, **UAMI alone is completely sufficient**—100% secretless.

| Capability | UAMI Only (No Graph) | UAMI + Multi-Tenant App + RSC |
|---|---|---|
| Cross-tenant 1:1 chats, group chats, and `@mention`s in channels | Yes | Yes |
| Multi-turn conversation memory (tracked in `conversation_state.py`) | Yes | Yes |
| Calling Azure AI Foundry / Azure resources in Tenant A | Yes | Yes |
| Zero client secrets / no Key Vault needed | Yes | No (needs secret in Key Vault) |
| Reading prior Teams channel history (`get_channel_messages_rsc`) | No | Yes |
| Looking up customer users via Graph (`/whois`) | No | Yes |

### What to omit if going UAMI-only
* Skip creating the multi-tenant App Registration (`GRAPH_APP_ID`) and Key Vault secret (`KEY_VAULT_NAME`, `GRAPH_CLIENT_SECRET_NAME`).
* Keep `ENABLE_RSC=false`.
* In [`packages/teams/manifest.json`](../packages/teams/manifest.json), remove `authorization.permissions.resourceSpecific` and `webApplicationInfo` (keep only `bots[0].botId = <UAMI Client ID>`).

---

## Will This Work If the Tenants Have Different Entra IDs?

**Yes — that is the exact scenario this architecture is built for.** Every Microsoft 365 / Azure tenant is its own separate Microsoft Entra ID directory (`AZURE_TENANT_ID` in Tenant A vs. `channel_data.tenant.id` in Tenant B).

| Scenario | Works? | Notes |
|---|---|---|
| Two completely separate **Commercial** Entra ID tenants (e.g., Company A ↔ Company B) | **Yes** | Chat works via global Azure Bot Service + UAMI. Optional Graph works via Multi-Tenant App Reg + RSC. |
| Tenant B has strict **B2B Cross-Tenant Access** settings | **Yes** | No user OAuth / B2B guest login happens; only Teams Admin Center app installation policy matters. |
| **Different sovereign clouds** (e.g., Commercial ↔ Azure Gov / GCC High / China) | **No** | Bot Service and Entra ID endpoints (`login.microsoftonline.com` vs `.us`) do not bridge across sovereign clouds. |

**Prerequisite in Tenant B:** Tenant B's Teams Admin Center must allow installing the Teams app package (custom/sideloaded or store app), and allow RSC if you use the optional Graph path.

---

## Local Development Mode (`LOCAL_DEBUG=true`)

When `LOCAL_DEBUG=true`:
* [`__main__.py`](../src/app/__main__.py) passes `server_auth_config = None` and creates `CloudAdapter()` with no `MsalConnectionManager` so local emulators / Agents Playground can connect without Bot Framework JWTs.
* AI Foundry clients switch from `ManagedIdentityCredential` to `AzureCliCredential` (`az login`).
* [`graph_rsc_client.py`](../src/app/graph_rsc_client.py) falls back to `GRAPH_CLIENT_SECRET` from `.env` if `KEY_VAULT_NAME` is unset.

---

## 30-Second Explanation

> "There's no user sign-in anywhere. We use a **single-tenant UAMI** for everything in our own Azure tenant (AI Foundry, Key Vault) and for talking to **Azure Bot Service**, which acts as the cross-tenant bridge for Teams chat. If we don't need Microsoft Graph, we stop there—100% secretless. Only because we want to read Teams channel history in a customer's tenant via Graph (which a single-tenant UAMI can't do), we pair it with a **multi-tenant App Registration** whose secret lives in Key Vault, and **RSC** granted on Teams app install authorizes reading that Team's messages."
