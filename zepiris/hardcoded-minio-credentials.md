# Hardcoded MinIO Credentials in the ZepIris Deployment

## Summary

ZepIris is a face authentication service. It stores the uploaded face photos in MinIO. The deployment file of the project sets the MinIO user and password to `minioadmin` and publishes the MinIO ports on all network interfaces. Anyone who can reach the server can sign in and download, change or delete the photos.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Zepto Labs |
| Product            | ZepIris ([zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)) |
| Vulnerability Type | CWE-798: Use of Hard-coded Credentials |
| Affected Component | The `minio`, `milvus` and `api` services in `docker-compose.yml`, and the defaults in `zepiris/config.py` |
| Affected Versions  | `release-v1.0.0` and `main` up to commit `0169ab6` (29 May 2026), the newest version on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

`docker-compose.yml` contains the credentials as fixed values. They are not read from the environment or from `.env`, so a changed `.env` file has no effect on this deployment. `minioadmin` is also the public default of MinIO, so there is nothing to guess.

The same file publishes the MinIO API on port 9002 and the web console on port 9001. An entry such as `"9002:9000"` without an address binds to `0.0.0.0`. Only the other containers need MinIO, and they reach it over the internal Docker network.

`docs/CONFIGURATION.md` tells users to choose strong passwords in production, but the start instructions use this file as it is.

### Affected Component

- `docker-compose.yml`, lines 10, 11, 13 and 14 (MinIO), 50 and 51 (Milvus), 106 and 107 (API), commit `0169ab6`
- `zepiris/config.py`, lines 24 and 25

### Vulnerable Code

```yaml
minio:
  image: minio/minio:latest
  environment:
    MINIO_ROOT_USER: minioadmin
    MINIO_ROOT_PASSWORD: minioadmin
  ports:
    - "9002:9000"      # MinIO API
    - "9001:9001"      # MinIO Console
```

```python
# zepiris/config.py
minio_access_key: str = "minioadmin"
minio_secret_key: str = "minioadmin"
```

---

## Proof of Concept

I started commit `0169ab6` with the `docker-compose.yml` of the project, without changes, on one Linux machine. The attacks came from a second machine in the same network (both are containers in my test setup). The image `minio/minio:latest` in that file is no longer public, so I built MinIO from its own source code under the same name. The four registered people are public domain portraits of astronauts from NASA.

The attacker uses the normal MinIO client library with the values from the public repository:

```python
c = Minio('zepiris.corp.example:9002', 'minioadmin', 'minioadmin', secure=False)
```

![Figure 1: The attacker lists and downloads the stored face photos, and creates an object. The photo of bob is still there after his record is deleted](./assets/minio.png)

The number of photos is higher than four because I registered the test people several times.

---

## Impact

The attacker gets the face photo of every upload. ZepIris also stores the photos of searches and of uploads that fail the quality check, and it keeps a photo after the record of the person is deleted. `minioadmin` is the root account of MinIO, and Milvus keeps its data in the same bucket, so the attacker can also damage or delete the face database.

A person can change a password, but not their face. The attacker needs network access to port 9002 or 9001.

---

## Fix

There is no fixed version as of 31 December 2026. The deployment file should read the credentials from the environment and refuse to start without them, and it should not publish the MinIO ports:

```yaml
environment:
  MINIO_ROOT_USER: ${MINIO_ROOT_USER:?set a user}
  MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD:?set a password}
# no "ports" section
```

If you run ZepIris with this file, change the password in all three services, remove both port entries, and check the MinIO data for unknown changes.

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

- [docker-compose.yml in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/docker-compose.yml#L5-L25)
- [config.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/config.py#L23-L27)
- [zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)
