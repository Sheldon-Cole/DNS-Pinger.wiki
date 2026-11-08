# Configuration Reference

DNS Pinger is configured through environment variables (via `.env` or `docker-compose.yaml`) and YAML rule template files stored in the mounted `./config` directory.

---

## Environment Variables

You can copy `.env.example` from the repository root to `.env` as a starting point.

### 1. General & DNS Settings

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `DOMAINS` | **Yes** | — | Comma-separated list of domain names to resolve (e.g., `home.example.com,office.example.com`). |
| `RECORD_TYPES` | No | `A` | Comma-separated DNS record types to query (`A`, `AAAA`, or `A,AAAA`). |
| `INTERVAL` | No | `300` | Seconds to wait between check cycles. |
| `LOG_LEVEL` | No | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |
| `PRETTY_JSON` | No | `false` | When `true` and `LOG_LEVEL=DEBUG`, pretty-prints full JSON responses from Hostinger and Pangolin APIs. |

### 2. Hostinger VPS Firewall Settings

Hostinger synchronization is enabled automatically when `HOSTINGER_API_KEY` (or `APIKEY`) is set.

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `HOSTINGER_API_KEY` | **Yes** *(if using Hostinger)* | — | Hostinger API Bearer Token (`APIKEY` is also supported for backwards compatibility). |
| `FIREWALL_NAME` | No | *(first found)* | Exact name of the firewall group in your Hostinger VPS panel. If omitted, the first firewall returned by the API is used. |
| `HOSTINGER_CONFIG_PATH` | No | `./config/hostinger-config.yaml` | Path to the Hostinger YAML config file (`CONFIG_PATH` is also supported). Also checks `hostinger.yaml` and `firewall-config.yaml` as fallbacks. |

### 3. Pangolin Shared Policy Settings

Pangolin synchronization is enabled automatically when both `PANGOLIN_URL` and `PANGOLIN_API_KEY` are set.

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `PANGOLIN_URL` | **Yes** *(if using Pangolin)* | — | Base URL of your Pangolin Integration API (e.g., `https://api.example.com` or `https://api.example.com/v1`). |
| `PANGOLIN_API_KEY` | **Yes** *(if using Pangolin)* | — | Pangolin Integration API Bearer Token. |
| `PANGOLIN_POLICY_ID` | **Yes** *(or Org + Name)* | — | Numeric ID (`resourcePolicyId`) of the Shared Policy to manage. Recommended because it requires fewer API key permissions. |
| `PANGOLIN_ORG_ID` | No | — | Organization ID (`orgId`) used to look up a policy by name when `PANGOLIN_POLICY_ID` is not set. |
| `PANGOLIN_POLICY_NAME` | No | *(first found)* | Name or `niceId` of the Shared Policy when looking up via `PANGOLIN_ORG_ID`. |
| `PANGOLIN_CONFIG_PATH` | No | `./config/pangolin-config.yaml` | Path to the Pangolin YAML config file. Also checks `pangolin.yaml` as a fallback. |

---

## Docker Compose Configuration

Below is a complete `docker-compose.yaml` example running both integrations:

```yaml
---
services:
  dns-pinger:
    container_name: dns-pinger
    image: <registry>/<username>/dns-pinger:latest
    environment:
      - DOMAINS=home.example.com
      - RECORD_TYPES=A
      - INTERVAL=300
      - LOG_LEVEL=INFO
      - PRETTY_JSON=false
      # Hostinger VPS Firewall (optional)
      - HOSTINGER_API_KEY=${HOSTINGER_API_KEY}
      - FIREWALL_NAME=MyVPSFirewall
      # Pangolin Shared Policy (optional)
      - PANGOLIN_URL=https://api.example.com
      - PANGOLIN_API_KEY=${PANGOLIN_API_KEY}
      - PANGOLIN_POLICY_ID=1
    restart: unless-stopped
    volumes:
      - ./config:/app/config
```

### Important Note on Volume Mounting (`./config:/app/config`)

Always mount the **`./config` directory** (`./config:/app/config`) rather than mounting individual YAML files directly (`./config/hostinger-config.yaml:/app/config/hostinger-config.yaml`).

* **Why?** Most text editors (`vim`, `nano`, VS Code, etc.) save files atomically by writing to a temporary file and renaming it over the original file, which changes the file's Linux inode.
* Single-file Docker bind mounts lock onto the original inode and will **not** see updates after an atomic save until the container is recreated.
* Mounting the parent `./config` directory ensures that `dns-pinger` immediately sees edits to `hostinger-config.yaml` and `pangolin-config.yaml` on the very next check cycle.

---

## Dynamic IP Template Placeholder (`{{ dns_record }}`) & Environment Variable Interpolation (`${ENV_VAR}`)

### `{{ dns_record }}` & Rule-Specific Domain/CNAME Placeholders
In both `config/hostinger-config.yaml` and `config/pangolin-config.yaml`, you can dynamically insert resolved DNS/CNAME IP addresses either globally across all `DOMAINS` or for a specific domain/CNAME record on an individual rule:

* **All Monitored `DOMAINS` (`"{{ dns_record }}"`)**: When `dns-pinger` resolves your configured `DOMAINS`, any rule containing `"{{ dns_record }}"` is automatically expanded into **one rule per resolved IP address**.
* **Rule-Specific Domain or CNAME (`"{{ dns_record:sub.example.com }}"` or `cname:` / `domain:`)**: If a specific port (e.g., `10051` for Zabbix) should only be accessible by a single domain or CNAME record, use `"{{ dns_record:sub.example.com }}"` (or `"{{ cname:sub.example.com }}"`), or add `cname: "sub.example.com"` / `domain: "sub.example.com"` directly on the rule. `dns-pinger` automatically resolves that domain/CNAME (even if it is not listed in the global `DOMAINS` variable) and caches the result for the cycle.
* Static rules (rules that do not use `"{{ dns_record }}"` or `cname`/`domain`) are preserved as-is.
* In `config/hostinger-config.yaml`, use `"{{ dns_record }}"` or `"{{ dns_record:sub.example.com }}"` in the `source_detail` field (with `source: custom`).
* In `config/pangolin-config.yaml`, use `"{{ dns_record }}"` or `"{{ dns_record:sub.example.com }}"` in the `value` field (with `match: IP`).

### `${ENV_VAR}` Interpolation in YAML
Any string value in `config/pangolin-config.yaml` or `config/hostinger-config.yaml` can reference environment variables using `${VAR_NAME}` or `${VAR_NAME:-default_value}` syntax (for example, `value: "${PANGOLIN_POLICY_PASSWORD}"` inside the `auth.password` block).
