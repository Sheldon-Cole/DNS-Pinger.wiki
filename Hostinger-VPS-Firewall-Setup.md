# Hostinger VPS Firewall Setup

The Hostinger integration synchronizes your resolved dynamic DNS records with a **Hostinger Cloud VPS Firewall** group at Layer 4.

---

## External API References

* **[Hostinger Developers Portal](https://developers.hostinger.com)** — Overview of the Hostinger Public API and authentication.
* **[Hostinger VPS Firewall API Endpoints](https://docs.hostinger.com/api-reference/endpoints/vps/firewall)** — Official REST endpoint documentation (`GET /api/vps/v1/firewall` and `PUT /api/vps/v1/firewall/{firewallId}/rules`).
* **[Hostinger Python SDK (`hostinger/api-python-sdk`)](https://github.com/hostinger/api-python-sdk)** — Official Python client library (`VPSFirewallApi`) used by `dns-pinger`.

---

## 1. Generate a Hostinger API Token

1. Log in to [Hostinger hPanel](https://hpanel.hostinger.com/).
2. Navigate to your profile menu (top right) → **Account Information** → **API** (or visit `https://hpanel.hostinger.com/profile/api`).
3. Generate a new API token and copy it into your `.env` or `docker-compose.yaml` as `HOSTINGER_API_KEY`.

---

## 2. Create or Identify Your Firewall Group

1. In hPanel, go to **VPS** → select your VPS instance → **Security** → **Firewall**.
2. Create a firewall group (or note the name of your existing active firewall group).
3. Set `FIREWALL_NAME` in your environment variables to match the exact name of that firewall group.
   * *Note: If `FIREWALL_NAME` is omitted, `dns-pinger` will default to the first firewall returned by your Hostinger account.*

---

## 3. Configure `config/hostinger-config.yaml`

Copy the example configuration file in the repository:

```bash
cp config/hostinger-config.yaml.example config/hostinger-config.yaml
```

### Rule Schema

Each item under `rules:` corresponds to a `VPSV1FirewallRulesStoreRequest` object in the [Hostinger VPS Firewall API](https://docs.hostinger.com/api-reference/endpoints/vps/firewall):

| Field | Required | Allowed Values | Description |
| :--- | :---: | :--- | :--- |
| `action` | **Yes** | `accept`, `drop` | Whether to allow or block matching traffic. *(Note: Hostinger firewalls drop unmatched traffic by default).* |
| `protocol` | **Yes** | `SSH`, `HTTP`, `HTTPS`, `TCP`, `UDP`, `ICMP`, `ICMPv6`, `MySQL`, `PostgreSQL`, `GRE`, `ESP`, `AH`, `any` | Network protocol for the rule. |
| `port` | **Yes** | Port number (`"22"`, `"443"`), port range (`"1000:2000"`), or `"any"` | Destination port or range on the VPS. |
| `source` | **Yes** | `any`, `custom` | Set to `any` for public ports, or `custom` when specifying an IP, CIDR, or `"{{ dns_record }}"`. |
| `source_detail` | **Yes** | `"any"`, IP/CIDR (e.g., `"203.0.113.5/32"`), or `"{{ dns_record }}"` | Source IP address. Use `"{{ dns_record }}"` to dynamically expand resolved IPs from `DOMAINS`. |

### Example: VPS Running Pangolin

When your Hostinger VPS runs Pangolin, you typically want HTTP/HTTPS (`80`/`443`) and your WireGuard tunnel ports open to `any`, while locking down SSH (`22`) to your dynamic IP (`{{ dns_record }}`):

```yaml
---
name: Example
rules:
  # Restrict SSH access to your dynamic DNS IP(s)
  - action: accept
    protocol: SSH
    port: "22"
    source: custom
    source_detail: "{{ dns_record }}"

  # Allow public HTTP/HTTPS traffic to reach Pangolin / Traefik
  - action: accept
    protocol: HTTP
    port: "80"
    source: any
    source_detail: any
  - action: accept
    protocol: HTTPS
    port: "443"
    source: any
    source_detail: any
  - action: accept
    protocol: UDP
    port: "443"
    source: any
    source_detail: any

  # Allow Pangolin / Gerbil WireGuard UDP ports (adjust to match your setup)
  - action: accept
    protocol: UDP
    port: "51820"
    source: any
    source_detail: any
```

---

## How Synchronization Works

On each cycle:
1. `dns-pinger` reloads `config/hostinger-config.yaml` and expands any rule with `source_detail: "{{ dns_record }}"` across all resolved IPs.
2. It fetches the current firewall list via `VPSFirewallApi.get_firewall_list_v1()`.
3. It compares the active rules in Hostinger against the desired rules using an order-independent signature (`action`, `protocol`, `port`, `source`, `source_detail`).
4. Only if a difference is detected does it call `VPSFirewallApi.replace_all_firewall_rules_in_group_v1()`.
