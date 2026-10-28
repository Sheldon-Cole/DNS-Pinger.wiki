# Troubleshooting and Operations

This page covers how `dns-pinger` behaves during normal operation, how to enable debug logging, and how to resolve common issues.

---

## Operational Safeguards

### 1. DNS Outage Safeguard
If your DNS resolver is temporarily unreachable or all configured `DOMAINS` return zero records:
* `dns-pinger` logs a warning:
  `DNS resolution returned no records. Skipping update to avoid wiping rules...`
* Neither Hostinger nor Pangolin APIs are called during that cycle, ensuring your existing firewall and policy rules remain intact until DNS resolution recovers.

### 2. Independent Integration Syncing
When both Hostinger and Pangolin integrations are enabled:
* DNS records are resolved once per cycle and shared across both integrations.
* Each integration runs independently—if one API is temporarily unreachable or has a syntax error in its YAML config file, the other integration will still complete its check and update normally.

### 3. Order-Independent Drift Detection
Both Hostinger and Pangolin APIs may return rules in a different array order than they were submitted. `dns-pinger` normalizes each rule into a tuple signature and compares rule sets using Python's `collections.Counter`, ensuring API updates only occur when rules or resolved IPs actually change.

---

## Enabling Debug Logging

To inspect the exact JSON payloads returned by the Hostinger and Pangolin APIs, set the following environment variables in `.env` or `docker-compose.yaml`:

```yaml
environment:
  - LOG_LEVEL=DEBUG
  - PRETTY_JSON=true
```

Then tail the container logs:

```bash
docker compose logs -f
```

---

## Common Issues & Solutions

### Config file edits on the host aren't picked up until container recreation
* **Cause**: Single-file bind mounts in Docker (`- ./config/hostinger-config.yaml:/app/config/hostinger-config.yaml`) bind to a specific file inode. When you save the file in an editor, a new inode is created and the container continues reading the old file.
* **Fix**: Mount the `./config` directory instead:
  ```yaml
  volumes:
    - ./config:/app/config
  ```

### `NotADirectoryError` or `IsADirectoryError` on `/app/config`
* **Cause**: If Docker starts a container when the host path does not exist yet, Docker creates it as an empty directory, or if a single file was mounted directly to `/app/config`, `/app/config/hostinger-config.yaml` cannot be traversed as a directory.
* **Fix**: Ensure `./config` is a directory on the host containing `hostinger-config.yaml` and/or `pangolin-config.yaml`, and mount `- ./config:/app/config`.

### Pangolin API HTTP `401 Unauthorized` or `403 Forbidden`
* **Cause**:
  1. `PANGOLIN_API_KEY` is invalid or expired.
  2. The API key is missing required permissions in the Pangolin UI (`Get Resource Policy` and `Set Resource Policy Rules`, plus `List Resource Policies` if using `PANGOLIN_ORG_ID` instead of `PANGOLIN_POLICY_ID`).
  3. If using `PANGOLIN_ORG_ID` to list policies on Pangolin Community Edition without a license that supports the `/org/{orgId}/resource-policies` list endpoint, use `PANGOLIN_POLICY_ID` instead—the direct `/resource-policy/{id}` and `/resource-policy/{id}/rules` endpoints work without calling the list endpoint.

### Pangolin API HTTP `404 Not Found`
* **Cause**:
  1. The Integration API is not enabled in Pangolin (`flags.enable_integration_api: true` in Pangolin's `config/config.yml`).
  2. `PANGOLIN_URL` is pointing to the main Pangolin web UI domain instead of the Integration API URL/port (e.g., `https://api.example.com`).
  3. `PANGOLIN_POLICY_ID` does not match an existing Resource Policy ID.
