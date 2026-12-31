# Code Execution Through Model Files in ZepIris

## Summary

ZepIris is a face authentication service. Its inference service can download model files from the Hugging Face Hub. It opens them with `torch.load(..., weights_only=False)`, which runs Python pickle code from the file. Whoever controls the model file can run commands in the inference container when the model is loaded.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Zepto Labs |
| Product            | ZepIris ([zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)) |
| Vulnerability Type | CWE-502: Deserialization of Untrusted Data |
| Affected Component | `load_model()` in `nsfw_detection.py`, `blur_detection.py` and `spoof_detection.py` in `zepiris/ml_inference/` |
| Affected Versions  | `release-v1.0.0` and `main` up to commit `0169ab6` (29 May 2026), the newest version on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

A PyTorch model file is a pickle. Unpickling can call any Python function that the file names. For this reason, PyTorch 2.6 made `weights_only=True` the default, which allows only tensors and simple types. ZepIris sets the old behavior again in all three places.

`load_model_weights_bytes()` gets the file from a local path or from a Hugging Face repository. It does not compare a hash and does not pin a revision, so a changed file in the repository is used at the next download.

### Affected Component

- `zepiris/ml_inference/nsfw_detection.py`, line 80
- `zepiris/ml_inference/blur_detection.py`, line 71
- `zepiris/ml_inference/spoof_detection.py`, line 73
- `zepiris/ml_inference/model_loading.py`, line 84 (download), commit `0169ab6`

### Vulnerable Code

```python
# model_loading.py
model_path = hf_hub_download(repo_id=repo_id, filename=filename)

# nsfw_detection.py
model_bytes = self._download_model()
buffer = io.BytesIO(model_bytes)
...
torch.load(buffer, map_location=self.config.device, weights_only=False)
```

---

## Proof of Concept

I used the inference image that the `docker-compose.yml` of commit `0169ab6` builds, with PyTorch 2.10.0. A small local web server took the place of the Hugging Face Hub (`HF_ENDPOINT`), so that I did not have to upload a harmful model. The settings are those of an operator who selects a model from the Hub:

```
ML_SERVICE_NSFW_MODEL_SOURCE=huggingface
ML_SERVICE_NSFW_HF_REPO_ID=attacker/nsfw-model
```

The file `nsfw_model.pth` in this repository is a pickle that writes a marker file. I called `load_model()` of the NSFW detector directly in the image. The service calls the same method when it starts.

![Figure 1: The code from the model file runs as appuser during load_model(). With weights_only=True, PyTorch refuses the file](./assets/torch-load.png)

ZepIris reports an error because the file is not a real model, but the code has already run at that point.

---

## Impact

The code runs with the rights of the inference service. In the project's image this is the user `appuser`, not root. This service receives every face photo, and its answer decides if a photo passes the checks, so an attacker there can copy photos and approve fake ones.

The attack is not possible with the default settings alone. `docker-compose.yml` uses the three model files from the ZepIris repository. The operator must set `ML_SERVICE_*_HF_REPO_ID` and the source `huggingface`, or `auto` without a local file. The attacker must control that repository, for example through a stolen account, or be the author of a model that the operator chose.

---

## Fix

There is no fixed version as of 31 December 2026. `weights_only=True` in the three calls stops the attack. In my test, the supplied NSFW and blur models still load with this setting. The supplied spoof model does not, because it is a full training checkpoint. It must first be saved again with only its weights.

Until then, use only the local model files (`ML_SERVICE_*_MODEL_SOURCE=local`), and get them from a source that you trust.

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

- [nsfw_detection.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/ml_inference/nsfw_detection.py#L66-L86)
- [blur_detection.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/ml_inference/blur_detection.py#L67-L72)
- [spoof_detection.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/ml_inference/spoof_detection.py#L69-L76)
- [model_loading.py in commit 0169ab6](https://github.com/zepto-labs/zepiris/blob/0169ab611252f82712671a58c95d234b3761187f/zepiris/ml_inference/model_loading.py#L74-L86)
- [PyTorch documentation of torch.load](https://docs.pytorch.org/docs/stable/generated/torch.load.html)
- [zepto-labs/zepiris](https://github.com/zepto-labs/zepiris)
