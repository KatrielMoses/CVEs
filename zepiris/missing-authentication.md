# Missing Authentication on the Face API of ZepIris

## Summary

ZepIris is a face authentication service. None of its API routes asks for a login, a token or a key. Anyone who can reach port 8000 can read face records, delete them, or replace the face of a registered person with their own. After that, ZepIris recognizes the attacker as this person.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Zepto Labs |
| Product            | ZepIris ([zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)) |
| Vulnerability Type | CWE-306: Missing Authentication for Critical Function |
| Affected Component | All routes in `zepiris/api/routes/face.py`, and the inference API in `zepiris/ml_inference/routes.py` |
| Affected Versions  | `release-v1.0.0` and `main` up to commit `0169ab6` (29 May 2026), the newest version on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

The FastAPI application is created without any authentication: no middleware, no security scheme and no dependency that checks the caller. The routes take only the settings and the storage services as dependencies. The server listens on `0.0.0.0` by default, and `docker-compose.yml` publishes port 8000 on all interfaces.

The project knows about the gap. `docs/API_REFERENCE.md` says "Currently no authentication", and `CONTRIBUTING.md` lists authentication as planned work.

### Affected Component

`zepiris/api/routes/face.py`, lines 117 to 278 (commit `0169ab6`):

| Route | Effect without a login |
|---|---|
| `POST /v1/faces/search` | Compare a photo with the registered faces |
| `POST /v1/faces/insert` | Register a new face |
| `POST /v1/faces/upsert` | Replace the face of an existing ID |
| `DELETE /v1/faces/delete` | Delete a face record |
| `GET /v1/faces/get/{face_id}` | Read the tenant and the photo key of an ID |

The inference service on port 8001 has no login either.

### Vulnerable Code

```python
# zepiris/main.py
app = FastAPI(title=settings.api_title, version=settings.api_version, lifespan=lifespan)
register_exception_handlers(app)
app.include_router(build_api_router())

# zepiris/api/routes/face.py
@router.post("/upsert", response_model=UpsertResponse)
async def upsert_face(
    settings: SettingsDep, minio: MinioDep, iqa_svc: IQADep,
    embedding_svc: EmbeddingDep, milvus: MilvusDep,
    id: str = Form(...), tenant: str = Form(...), file: UploadFile = File(...),
) -> UpsertResponse:
```

---

## Proof of Concept

I started commit `0169ab6` with the `docker-compose.yml` of the project, without changes, on one Linux machine. The attacks came from a second machine in the same network (both are containers in my test setup). The image `minio/minio:latest` in that file is no longer public, so I built MinIO from its own source code under the same name. The four registered people are public domain portraits of astronauts from NASA.

The attacker has no account and only the ID "alice". The attacker's photo passes the quality check of ZepIris.

![Figure 1: The attacker reads the record of alice, replaces the face, and is then recognized as alice with a score of 1.0. The attacker also deletes bob](./assets/no-authentication.png)

---

## Impact

The worst case is the replaced face. A system that trusts the answer of ZepIris for a login or an attendance check lets the attacker in as the other person, and the real person is no longer recognized. The attacker must know or guess the ID of the person. Deleting records blocks people from signing in.

The attacker needs network access to port 8000. If only a trusted backend can reach the port, the attacker needs a position in that network first.

---

## Fix

There is no fixed version as of 31 December 2026. The API needs authentication on every route except the health check, for example an API key per tenant, and the tenant should come from the key and not from a form field.

Until then, publish the port only on the local interface (`127.0.0.1:8000:8000`), do the same for port 8001, and put a service with a login in front of it.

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

- [face.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/api/routes/face.py#L117-L278)
- [main.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/main.py)
- [Authentication section of the API reference](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/docs/API_REFERENCE.md#authentication)
- [zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)
