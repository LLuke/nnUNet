# biomni-nnunet

nnU-Net v1 vendored and re-pinned for the uv-managed Biomni environment.

| | |
|---|---|
| **Upstream project** | nnU-Net — https://github.com/MIC-DKFZ/nnUNet |
| **Upstream distribution** | `nnunet` 1.7.1 on PyPI |
| **Provides module** | `nnunet` (including `nnunet.inference.predict.predict_from_folder`) |
| **Upstream license** | Apache-2.0 (see `LICENSE`) |
| **Vendored source** | `src/nnunet/`, upstream 1.7.1 unmodified |

## Which upstream version Biomni needs

`biomni/tool/bioimaging.py` calls

```python
from nnunet.inference.predict import predict_from_folder
predict_from_folder(model=..., input_folder=..., output_folder=..., folds=...,
                    save_npz=False, num_threads_preprocessing=...,
                    num_threads_nifti_save=..., mixed_precision=...,
                    lowres_segmentations=None, part_id=0, num_parts=1, tta=...)
```

That module path and that keyword signature exist in **nnU-Net v1.7.1**
(`nnunet/inference/predict.py`). nnU-Net v2 (the `nnunetv2` distribution) moved
the code to `nnunetv2.inference.predict_simple` and renamed the entry point to
`predict_from_files`, so v2 would *not* satisfy the Biomni call site. This port
therefore pins v1.7.1 deliberately.

## What the port changes

Only dependency metadata — the code is upstream 1.7.1 unmodified.

| upstream pin | problem | port decision |
|---|---|---|
| `medpy` (hard requirement) | unmaintained; the 0.4.0 release predates NumPy 2 | kept, but the floor raised to `medpy>=0.5.0` — 0.5.2 publishes wheels that import cleanly on NumPy 2.1. It is *not* optional: `nnunet.inference.predict` → `nnunet.postprocessing.connected_components` → `nnunet.evaluation.evaluator` → `nnunet.evaluation.metrics` imports `medpy` at module level |
| `batchgenerators>=0.23` | 0.23 predates NumPy 2 support | relaxed to `>=0.25` (the NumPy 2 compatible line) |
| `numpy` (unpinned) | upstream predates NumPy 2 | relaxed to `>=1.24` |
| `torch>1.10.0` | fine | kept |
| `scikit-image>=0.14`, `scipy`, `scikit-learn`, `SimpleITK`, `pandas`, `requests`, `nibabel`, `tifffile`, `matplotlib`, `dicom2nifti`, `tqdm` | fine | kept |

Verified against the vendored tree: no use of the NumPy 1.x aliases removed in
NumPy 2 (`np.float`, `np.bool`, `np.int`, `np.object`) and no dependency on
`dynamic-network-architectures` (that is a v2 requirement).

**No code changes** — the vendored tree is upstream 1.7.1 unmodified, and
`from nnunet.inference.predict import predict_from_folder` was verified to
import and to have the keyword signature Biomni calls.

Concretely, the vendored tree contains **no `pkg_resources` usage** (verified by
grep over `src/nnunet/`), which is why it needed no setuptools-81 compatibility
patch — unlike the PyTDC and DeepPurpose subprojects, which did. No
`descriptastorus` import exists either. The only differences from upstream are
in `pyproject.toml` (dependency metadata).

## Install

This subproject is an independent uv project: it has its own `pyproject.toml`,
its own `uv.lock` (checked in alongside the source) and its own `.venv`.

Standalone:

```bash
cd subprojects/nnunet
uv sync --frozen      # reproduce the checked-in uv.lock exactly
uv run python -c "from nnunet.inference.predict import predict_from_folder; print(predict_from_folder)"
```

Into the Biomni environment — the root project declares this subproject as an
editable path source in its `full` extra:

```bash
uv sync --extra full
```

## Verify

```bash
uv run python -c "
from nnunet.inference.predict import predict_from_folder
import inspect; print(inspect.signature(predict_from_folder))
"
```

## Note on model weights

`predict_from_folder` needs a trained nnU-Net model directory and the
`nnUNet_results` / `nnUNet_raw` / `nnUNet_preprocessed` environment variables;
the port does not change that behaviour.
