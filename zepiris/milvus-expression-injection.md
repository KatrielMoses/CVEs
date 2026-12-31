# Milvus Filter Expression Injection in ZepIris

## Summary

ZepIris is a face authentication service. It stores face vectors in a Milvus database and separates customers by a `tenant` value. The API puts `tenant` and the face ID into a Milvus filter expression without escaping. A caller can close the quoted string and add an own condition, which searches the faces of all tenants or deletes every face record with one request.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Zepto Labs |
| Product            | ZepIris ([zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)) |
| Vulnerability Type | CWE-943: Improper Neutralization of Special Elements in Data Query Logic |
| Affected Component | `MilvusFaceStore.search()`, `get_by_id()` and `delete()` in `zepiris/services/milvus_store.py` |
| Affected Versions  | `release-v1.0.0` and `main` up to commit `0169ab6` (29 May 2026), the newest version on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder). hanzala-workspot described the same problem in a public issue on 27 May 2026 |

---

## Vulnerability Details

### Root Cause

Three methods build the filter with a Python f-string. A double quote in the value ends the string literal, and the rest is read as part of the expression. The API routes pass the values on as they arrive: `tenant` is a form field and the face ID is a path or query parameter. There is no check of the characters or the length.

### Affected Component

`zepiris/services/milvus_store.py`, lines 117, 145 and 158 (commit `0169ab6`). The values come from these routes in `zepiris/api/routes/face.py`:

- `POST /v1/faces/search`, field `tenant`
- `GET /v1/faces/get/{face_id}`
- `DELETE /v1/faces/delete`, parameter `id`

### Vulnerable Code

```python
# search()
expr = f'tenant == "{tenant}"'

# delete()
expr = f'face_id == "{face_id}"'
col.delete(expr)

# get_by_id()
expr = f'face_id == "{face_id}"'
results = col.query(expr=expr, output_fields=["face_id", "tenant", "object_key"])
```

---

## Proof of Concept

I started commit `0169ab6` with the `docker-compose.yml` of the project, without changes, on one Linux machine. The attacks came from a second machine in the same network (both are containers in my test setup). The image `minio/minio:latest` in that file is no longer public, so I built MinIO from its own source code under the same name. The four registered people are public domain portraits of astronauts from NASA.

The people alice and bob belong to the tenant `acme`, carol and dave to `globex`. The attacker sends these values:

```
POST   /v1/faces/search      tenant = x" or tenant != "
GET    /v1/faces/get/{id}        id = x" or face_id != "
DELETE /v1/faces/delete          id = x" or face_id != "
```

The first value makes the expression `tenant == "x" or tenant != ""`, which is true for every record.

![Figure 1: The search with the injected tenant finds people of both tenants, and one delete request removes all four records](./assets/injection.png)

---

## Impact

- **Search:** the tenant filter no longer applies, so a photo is compared with the faces of all tenants. The answer contains the IDs and scores of the matches.
- **Get:** the caller reads a record without knowing its ID.
- **Delete:** one request removes the face records of all tenants. Those people can no longer sign in with their face until they register again.

ZepIris has no login of its own, so each caller who reaches the API can do this. The bug matters most where another service checks the user and then passes the tenant or the ID on, because that service expects the tenant filter to work.

---

## Fix

There is no fixed version as of 31 December 2026. The values should not be part of the expression text. Milvus supports filter templates, and in my test the injected values found nothing with them:

```python
col.query(expr="face_id == {fid}", expr_params={"fid": face_id}, output_fields=[...])
```

A check at the API border helps too, for example letters, digits, `.`, `_` and `-` only, with the maximum lengths of the database fields (128 and 256). Until then, do this check in the service in front of ZepIris.

---

## Timeline

| Date | Event |
|------|-------|
| 27 May 2026 | hanzala-workspot described the same problem in public issue #4 of the project |
| 28 May 2026 | VulnCheck reported the finding to Zepto Labs, with a disclosure deadline of 120 days |
| 11 June, 26 June, 25 July, 9 September 2026 | VulnCheck asked again, no reply |
| 24 September 2026 | Disclosure deadline passed without a fix |
| 6 November 2026 | The reserved IDs for the five ZepIris findings (CVE-2026-49122 to CVE-2026-49126) were rejected because no public reference existed |
| 31 December 2026 | Tested again: the problem is still in the newest version. Published here |

---

## References

- [milvus_store.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/services/milvus_store.py#L104-L170)
- [face.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/api/routes/face.py#L117-L278)
- [Public issue #4](https://github.com/zepto-labs/zepiris/issues/4)
- [zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)
