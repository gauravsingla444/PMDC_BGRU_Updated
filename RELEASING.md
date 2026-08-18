# Cutting release v2.0.0 (second-round revision)

The manuscript cites release v2.0.0 as the immutable state of this repository.

```bash
# from the repository root, after committing the v2 content
git add -A
git commit -m "Second-round revision: full-MDID regeneration, primary leakage-controlled protocol, optimizer + factorial ablations, split indices, manifests"
git tag -a v2.0.0 -m "State of the repository cited by the revised manuscript"
git push origin main --tags
# then create a GitHub release from the tag and attach:
#   - gradcam_masks.zip   (rasterised lesion masks, annotations/gradcam/)
#   - data/manifests/mdid_manifest.csv  (regenerated against your dataset copy)
```

Before tagging, regenerate the machine-local artifacts against your data:
`scripts/01_dedup_audit.py` (cluster file), `scripts/16_mdid_manifest.py`
(manifest), and re-run `pytest -q` (all tests must pass).
Optionally archive the tag on Zenodo for a DOI.
