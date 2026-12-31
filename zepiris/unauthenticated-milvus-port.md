# Milvus Database of ZepIris Open to the Network Without a Login

## Summary

ZepIris is a face authentication service. Its deployment file publishes the port of the Milvus database on all network interfaces, and Milvus runs without a login. Anyone who can reach the server can read the face vectors of all registered people and change them.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Zepto Labs |
| Product            | ZepIris ([zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)) |
| Vulnerability Type | CWE-306: Missing Authentication for Critical Function |
| Affected Component | The `milvus` service in `docker-compose.yml`, gRPC port 19530 |
| Affected Versions  | `release-v1.0.0` and `main` up to commit `0169ab6` (29 May 2026), the newest version on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

Milvus has user accounts, but they are off by default (`common.security.authorizationEnabled`). `docker-compose.yml` does not switch them on, and `MilvusFaceStore.connect()` sends no user and no password. The file also contains the port entry `"19530:19530"`. Without an address, Docker binds it to `0.0.0.0`.

Only the API container needs this port, and it uses the internal Docker network. `docs/CONFIGURATION.md` recommends that only the API servers can reach Milvus, but the deployment file does the opposite.

### Affected Component

- `docker-compose.yml`, lines 42 to 59, port entry in line 57 (commit `0169ab6`)
- `zepiris/services/milvus_store.py`, `connect()`

### Vulnerable Code

```yaml
milvus:
  image: milvusdb/milvus:v2.6.12
  ports:
    - "19530:19530"   # gRPC API
    - "9091:9091"     # Metrics
  command: milvus run standalone
```

```python
def connect(self) -> None:
    connections.connect(alias=self._alias, host=self._host, port=str(self._port))
```

---

## Proof of Concept

I started commit `0169ab6` with the `docker-compose.yml` of the project, without changes, on one Linux machine. The attacks came from a second machine in the same network (both are containers in my test setup). The image `minio/minio:latest` in that file is no longer public, so I built MinIO from its own source code under the same name. The four registered people are public domain portraits of astronauts from NASA.

The attacker connects with the normal Milvus client and gives no user and no password:

```python
c = MilvusClient(uri='http://zepiris.corp.example:19530')
```

![Figure 1: The attacker reads the ID, the tenant and the face vector of all four people and writes a new record](./assets/milvus.png)

---

## Impact

The attacker reads the ID, the tenant and the face vector of every person. With write access, the attacker can store their own face vector under the ID of another person, and ZepIris then recognizes them as that person. Dropping the collection removes all registrations.

This works even if somebody puts a login in front of the ZepIris API, because the database port is a second way in. The attacker needs network access to port 19530.

---

## Fix

There is no fixed version as of 31 December 2026. The port entries for Milvus should be removed. If the port is necessary for development, bind it to the local interface (`127.0.0.1:19530:19530`). Milvus should also run with `authorizationEnabled: true` and an own password, and ZepIris needs settings for the user and the password.

Docker adds its own firewall rules for published ports, so a host firewall such as `ufw` often does not block them. Remove the port entry instead.

---

## Timeline

| Date | Event |
|------|-------|
| 28 May 2026 | VulnCheck reported the finding to Zepto Labs, with a disclosure deadline of 120 days |
| 11 June, 26 June, 25 July, 9 September 2026 | VulnCheck asked again, no reply |
| 24 September 2026 | Disclosure deadline passed without a fix |
| 6 November 2026 | The reserved IDs for the five ZepIris findings (CVE-2026-49122 to CVE-2026-49126) were rejected because no public reference existed |
| 31 December 2026 | Tested again: the problem is still in the newest version. Published here |

---

## References

- [docker-compose.yml in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/docker-compose.yml#L41-L70)
- [milvus_store.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/services/milvus_store.py#L43-L45)
- [Milvus documentation: Authenticate User Access](https://milvus.io/docs/authenticate.md)
- [zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)
