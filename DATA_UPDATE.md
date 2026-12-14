# Updating Website Data

Short guide for replacing the Seurat object or FOV images. Most data lives under `/mnt/mountpoint/` (mounted into Docker; **not** inside this git repo).

---

## 1. Seurat object (Gene Expression + FOV-with-genes + AI plots)

**Put the file here:**
```text
/mnt/mountpoint/T1D_Cosmx_new/rds/ECSL7731_annotated.rds
```

The R server loads that exact path (`Rserver/Functions_for_website.R`). Replace the file in place (same name), then **restart the R server**:

```bash
cd /home/ubuntu/webserver/Rserver
pkill -f "Functions_for_website.R" || true
nohup Rscript Functions_for_website.R > server.log 2>&1 &
```

Wait until `server.log` shows `R server started on http://localhost:5000`, then check:
```bash
curl -sS http://127.0.0.1:5000/genes | head
```

If you must use a **different filename or path**, edit the `readRDS(...)` line in `Rserver/Functions_for_website.R` (and `gene_exp_basic.R` if used) before restarting.

---

## 2. Precomputed FOV images (FOV Viewer, gene mode = None)

Two trees, same layout:

| Role | Path on disk |
|------|----------------|
| Left panel (all cells) | `/mnt/mountpoint/T1D_Cosmx_new/FOV_figs/` |
| Right panel (islets) | `/mnt/mountpoint/T1D_Cosmx_new/FOV_islet_figs/` |

**Folder layout:**
```text
FOV_figs/
  CTRL/<DONOR>/CTRL_<DONOR>_Slide_<N>_<FOV>.pdf
  T1D/<DONOR>/T1D_<DONOR>_Slide_<N>_<FOV>.pdf
```

Example:
```text
FOV_figs/CTRL/ICRH098/CTRL_ICRH098_Slide_1_12.pdf
```

- Conditions must be `CTRL` or `T1D`.
- Donor folders: `ICRH098` (underscore form `ICRH_098` is also accepted).
- Files are **PDFs**; the site converts them to PNG on request.
- These dirs are already mounted read-only in `docker-compose.prod.yml`. Replacing files on disk is enough — **no Docker rebuild** for images alone.

---

## 3. Update donor / FOV lists in code

After adding or removing donors/FOVs, sync these (then rebuild the website):

| What | File |
|------|------|
| FOV Viewer dropdowns | `frontend/src/data/fov_structure.json` |
| AI chat donor list | `backend/ai.py` → `DONORS_BY_CONDITION` |
| Copy / stats on Home, etc. | `frontend/src/Home.js` (and related pages as needed) |

`fov_structure.json` shape:
- `conditionOptions`: `["CTRL","T1D"]`
- `donorOptionsByCondition`: donors per condition
- `fovOptionsByDonor`: FOV numbers per donor

Rebuild frontend+backend after code changes:
```bash
cd /home/ubuntu/webserver
sudo ./scripts/rebuild-backend-prod.sh
```

---

## Quick checklist

1. Replace RDS → restart R (section 1).
2. Drop new FOV PDFs into `FOV_figs` / `FOV_islet_figs` with the naming above (section 2).
3. Update `fov_structure.json` + `ai.py` donors if the set changed (section 3).
4. Rebuild with `scripts/rebuild-backend-prod.sh` only if you changed frontend/backend code.

R server ≠ Docker. Image/RDS swaps do not require `rebuild-backend-prod.sh`; code changes do.
