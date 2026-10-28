# Pangolin Shared Policy Setup

The Pangolin integration synchronizes your resolved dynamic DNS records with a **Pangolin Shared Policy (Public Resource Policy)** via the Pangolin Integration API at Layer 7.

This allows your Hostinger VPS firewall to keep port `443` open for incoming HTTPS traffic while Pangolin itself determines whether a client IP is allowed to access or bypass authentication on specific tunneled services.

---

## External API & Documentation References

* **[Pangolin GitHub Repository (`fosrl/pangolin`)](https://github.com/fosrl/pangolin)** — Source code and releases for Pangolin.
* **[Pangolin Integration API Documentation](https://docs.pangolin.net/manage/integration-api)** — Guide to enabling the Integration API, configuring Traefik routing, and creating API keys.
* **[Pangolin Access Control Rules](https://docs.pangolin.net/manage/access-control/rules)** — Documentation on rule evaluation order (`priority`), actions (`Bypass Auth`, `Pass to Auth`, `Block Access`), and match types.
* **[Pangolin Resources & Policies Overview](https://docs.pangolin.net/manage/resources/understanding-resources)** — How Public Resources and Shared Policies work in Pangolin.
* **Self-Hosted Interactive Swagger Docs**: Once enabled on your instance, Pangolin serves interactive OpenAPI documentation at `https://api.<your-domain>/v1/docs` (and raw spec at `/v1/openapi.json`).

---

## 1. Enable the Pangolin Integration API

In self-hosted Pangolin deployments, the Integration API is disabled by default.

1. Open your Pangolin server's `config/config.yml` and enable the `enable_integration_api` flag:
   ```yaml
   flags:
     enable_integration_api: true
   ```
2. Ensure the Integration API port (`3003` internally) is routed in your Traefik configuration (e.g., `https://api.example.com`) or reachable from the `dns-pinger` container. See the [Pangolin Integration API Guide](https://docs.pangolin.net/manage/integration-api) for full Traefik routing examples.
3. Restart Pangolin to apply the configuration change.

---

## 2. Create a Pangolin API Key & Permissions

1. In the Pangolin Admin UI, navigate to **Server Admin** → **API Keys** (or **Organization** → **API Keys**).
2. Create a new API Key scoped to your organization.
3. Under **Resource Policy** permissions, grant the following actions:
   * **`Get Resource Policy`** (`getResourcePolicy`) — *Required* to read the current rules and check for drift.
   * **`Set Resource Policy Rules`** (`setResourcePolicyRules`) — *Required* to update the policy rules when your DNS records or config change.
   * **`List Resource Policies`** (`listResourcePolicies`) — *Optional*, only needed if you want `dns-pinger` to look up the policy by `PANGOLIN_ORG_ID` and `PANGOLIN_POLICY_NAME` instead of specifying `PANGOLIN_POLICY_ID` directly. *(Note: Pangolin `v1.21.1+` is required for `List Resource Policies` to appear in the API Key permissions UI; see [fosrl/pangolin#3542](https://github.com/fosrl/pangolin/issues/3542)).*
4. Copy the generated token into your `.env` or `docker-compose.yaml` as `PANGOLIN_API_KEY`.

---

## 3. Identify Your Shared Policy ID

1. In the Pangolin UI, create or open the **Shared Policy (Resource Policy)** you want `dns-pinger` to manage, and attach it to the Public Resources you want protected.
2. You can target the policy in either of two ways:
   * **Option A — By Numeric Policy ID (Recommended)**:
     Set `PANGOLIN_POLICY_ID` (e.g., `PANGOLIN_POLICY_ID=1`, visible in the browser URL or API when viewing the policy). This directly calls `GET /v1/resource-policy/{id}` and `POST /v1/resource-policy/{id}/rules`.
   * **Option B — By Organization ID and Policy Name / `niceId`**:
     Set `PANGOLIN_ORG_ID=your-org-id` and `PANGOLIN_POLICY_NAME=My Shared Policy`.

---

## 4. Configure `config/pangolin-config.yaml`

Copy the example configuration file in the repository:

```bash
cp config/pangolin-config.yaml.example config/pangolin-config.yaml
```

### Policy & Rule Schema

`config/pangolin-config.yaml` maps directly to Pangolin's `/v1/resource-policy/{resourcePolicyId}/rules` payload:

#### Top-Level Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `name` | No | — | Optional policy name or `niceId` (used if `PANGOLIN_POLICY_ID` and `PANGOLIN_POLICY_NAME` are not set in env). |
| `policy_id` | No | — | Optional numeric policy ID override if not set via `PANGOLIN_POLICY_ID`. |
| `org_id` | No | — | Optional organization ID override if not set via `PANGOLIN_ORG_ID`. |
| `apply_rules` | No | `true` | Enables the rules engine on the Shared Policy (`applyRules: true`). |
| `rules` | **Yes** | `[]` | List of access rules to apply to the policy. |

#### Rule Fields (`rules:`)

| Field | Required | Allowed Values | Description |
| :--- | :---: | :--- | :--- |
| `action` | **Yes** | `ACCEPT`, `PASS`, `DROP` |<ul><li>`ACCEPT` (**Bypass Auth**): Completely bypasses Pangolin authentication for matching requests.</li><li>`PASS` (**Pass to Auth**): Allows the request to proceed to standard Pangolin authentication (SSO/PIN/Password).</li><li>`DROP` (**Block Access**): Immediately rejects matching requests (`403 Forbidden`).</li></ul> |
| `match` | **Yes** | `IP`, `CIDR`, `PATH`, `COUNTRY`, `COUNTRY_IS_NOT`, `ASN`, `REGION`, `METHOD` | Criterion to match against incoming requests. `IP` supports both IPv4 and IPv6 addresses. |
| `value` | **Yes** | `"{{ dns_record }}"` or match string | Value to match. Use `"{{ dns_record }}"` with `match: IP` to expand all resolved IPs from `DOMAINS`. |
| `priority` | No | `(index + 1) * 10` | Integer evaluation order. **Lower numbers are evaluated first** (e.g., `100` runs before `200`). |
| `enabled` | No | `true` | Boolean flag (`true` or `false`) to enable or disable the rule. |

---

### Example Configurations

#### Example A: Strict IP Allowlist (Allow Dynamic IP Without Auth, Block Everything Else)
Only requests coming from your resolved `{{ dns_record }}` IP addresses can access resources using this policy; all other IPv4/IPv6 traffic is dropped:

```yaml
---
name: Trusted Dynamic IPs Only
apply_rules: true
rules:
  - action: ACCEPT
    match: IP
    value: "{{ dns_record }}"
    priority: 100
    enabled: true
  - action: DROP
    match: CIDR
    value: "0.0.0.0/0"
    priority: 200
    enabled: true
  - action: DROP
    match: CIDR
    value: "::/0"
    priority: 210
    enabled: true
```

#### Example B: Bypass Auth on Trusted Dynamic IP, Require SSO Auth Elsewhere
Requests from your resolved `{{ dns_record }}` IP addresses bypass Pangolin login completely (`ACCEPT`), while requests from other locations are passed to Pangolin's SSO/login page (`PASS`):

```yaml
---
name: Bypass Auth from Home
apply_rules: true
rules:
  - action: ACCEPT
    match: IP
    value: "{{ dns_record }}"
    priority: 100
    enabled: true
  - action: PASS
    match: CIDR
    value: "0.0.0.0/0"
    priority: 200
    enabled: true
```
