![DNS Pinger - L4 VPS Firewall & L7 Policy Sync](dns-pinger.jpeg)

# DNS Pinger Wiki

Welcome to the **DNS Pinger** documentation wiki!

**DNS Pinger** is a lightweight Python daemon and Docker container that continuously monitors dynamic DNS records (`A` and `AAAA`) and synchronizes your resolved IP addresses with:

1. **[Hostinger VPS Firewall](Hostinger-VPS-Firewall-Setup)** *(Layer 4 — Network / Cloud Hypervisor Firewall)*
2. **[Pangolin Shared Policies](Pangolin-Shared-Policy-Setup)** *(Layer 7 — Identity-Aware Reverse Proxy / Public Resource Policies)*

Both integrations can be used independently or run together in the same container.

---

## Why Use Both Layers Together?

When running [Pangolin](https://github.com/fosrl/pangolin) on a Hostinger VPS to tunnel web services from your home lab or private network:

* **Layer 4 (Hostinger VPS Firewall)**: Operates at the cloud hypervisor level before traffic ever reaches your VPS. Because Pangolin serves public web resources over HTTPS (`443`) and tunnels via WireGuard, ports `80`/`443` and your WireGuard port must remain open to `any` at Layer 4—while administrative ports like `SSH` (`22`) can be locked down strictly to your dynamic IP (`{{ dns_record }}`).
* **Layer 7 (Pangolin Shared Policy)**: Operates inside Pangolin when requests arrive on port `443`. By dynamically updating a **Shared Policy (Public Resource Policy)** with your resolved `{{ dns_record }}` IP addresses, Pangolin can automatically **Bypass Auth (`ACCEPT`)** or allow access from your trusted dynamic IPs while blocking (`DROP`) or requiring authentication (`PASS`) for everyone else on a per-service basis.

```
                      ┌──────────────────────────┐
                      │   Dynamic DNS Domains    │
                      │  (e.g. home.example.com) │
                      └────────────┬─────────────┘
                                   │ Resolves A / AAAA
                                   ▼
                      ┌──────────────────────────┐
                      │        DNS Pinger        │
                      └─────┬──────────────┬─────┘
                            │              │
       Hostinger VPS API    │              │  Pangolin Integration API
  (config/hostinger-config) │              │  (config/pangolin-config)
                            ▼              ▼
          ┌───────────────────┐          ┌───────────────────┐
          │   Hostinger VPS   │          │  Pangolin Shared  │
          │  Cloud Firewall   │          │  Resource Policy  │
          │     (Layer 4)     │          │     (Layer 7)     │
          └───────────────────┘          └───────────────────┘
```

---

## Key Features

* **Dual-Layer Synchronization**: Manage Hostinger VPS firewall rules, Pangolin Shared Policy rules, or both in a single loop cycle.
* **On-the-Fly Config Reloading**: Edit `config/hostinger-config.yaml` or `config/pangolin-config.yaml` on the host at any time; changes are detected and applied on the next cycle without restarting the container.
* **Drift & Change Detection**: Compares active rules returned by the APIs against your desired configuration using order-independent rule signatures, only making write API calls when an IP or rule actually changes.
* **DNS Outage Safeguard**: If DNS resolution fails or returns empty records, updates are skipped for that cycle so active firewall/policy rules are never wiped out.
* **Zero-Privilege Container**: Runs as non-root `65532:65532` (`nonroot`) with clean `SIGTERM`/`SIGINT` shutdown handling.

---

## Wiki Pages

* **[Configuration Reference](Configuration-Reference)** — Environment variables, Docker Compose setup, volume mounts, and template syntax.
* **[Hostinger VPS Firewall Setup](Hostinger-VPS-Firewall-Setup)** — Setting up Hostinger API keys, firewall groups, and `config/hostinger-config.yaml`.
* **[Pangolin Shared Policy Setup](Pangolin-Shared-Policy-Setup)** — Enabling the Pangolin Integration API, permissions, and `config/pangolin-config.yaml`.
* **[Troubleshooting and Operations](Troubleshooting-and-Operations)** — Debugging, log levels, common errors, and operational safeguards.

---

## External References & Documentation

* **Hostinger**:
  * [Hostinger Developers Portal](https://developers.hostinger.com)
  * [Hostinger VPS Firewall API Reference](https://docs.hostinger.com/api-reference/endpoints/vps/firewall)
  * [Hostinger Python SDK (`hostinger_api`)](https://github.com/hostinger/api-python-sdk)
* **Pangolin**:
  * [Pangolin GitHub Repository (`fosrl/pangolin`)](https://github.com/fosrl/pangolin)
  * [Pangolin Integration API Documentation](https://docs.pangolin.net/manage/integration-api)
  * [Pangolin Access Control Rules Documentation](https://docs.pangolin.net/manage/access-control/rules)
  * [Pangolin Resources & Policies Overview](https://docs.pangolin.net/manage/resources/understanding-resources)
* **DNS Resolution**:
  * [dnspython Documentation](https://dnspython.readthedocs.io/)
