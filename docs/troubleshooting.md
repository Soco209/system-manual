# Troubleshooting, Diagnostics, and Error Codes

This chapter documents common HTTP error codes, operational symptoms, root causes, step-by-step resolutions, and diagnostic endpoints for **FSLearn (Version 2.0.0)**.

!!! note
    If you encounter an unexpected error or an issue not covered in this guide, record your User Role and Username (never your plaintext password), the exact URL/screen, a screenshot of the error banner or browser console (**F12 > Console**), and the JSON output of `http://127.0.0.1:8000/api/health`, then contact Technical Support.

## Common Error Codes and Resolutions

*Table 5: Common System Error Codes, Symptoms, and Troubleshooting Steps*

| Error / Symptom | HTTP Code | Root Cause | Resolution Steps |
| :--- | :--- | :--- | :--- |
| **Invalid username or password** | `401` | Incorrect credentials or wrong account role/password. | Verify username and password; Principal resets learner password via **Learner Management &rarr; Key icon**. |
| **Teachers not authorized to manage learners** | `403` | Attempted learner create/edit/delete from a Teacher account. | Log in as **Principal** and manage learners under **School Administration &rarr; Learner Management**. |
| **Lesson or Assessment Locked** | `403` | Learner skipped a preceding lesson or scored below 100% on the prior category assessment. | Complete all preceding lessons in order and achieve a **100% score** on the previous category assessment. |
| **Registration Code Invalid / Expired** | `400` | Code mistyped, already used, or older than 5 minutes. | Principal opens **Teacher & Class Management &rarr; Register Teacher &rarr; Generate Code** for a fresh 8-char code. |
| **Cannot Delete Learner** | `409` | Learner already has recorded lesson progress or assessment history. | Preserve audit history; use **Transition to High School**, **Mark as Graduated**, or **Remove Assignment** instead. |
| **Sign GIFs Not Loading** | `404 / 503` | FastAPI service (`:8000`) stopped or missing `backend/.env` Hugging Face tokens. | Ensure `backend/.env` has `HF_TOKEN` & `HF_ASSET_TOKEN`, run `start.bat`, and check `http://127.0.0.1:8000/api/health`. |
| **Camera Inactive in Alphabet / Sign & Spell** | `N/A (UI)` | Browser webcam permission denied or camera used by another app. | Allow camera access in browser site settings, close Zoom/OBS/other camera apps, and reload the page. |

## Diagnostic Endpoints and Log File Locations

When diagnosing issues, inspect the following health checks and log outputs:

- **FastAPI ML & Asset Health Check**: Check `http://127.0.0.1:8000/api/health` for model loading, SHA-256 verification status, Hugging Face token configuration, and cached asset counts.
- **PHP API Health Check**: Check `http://localhost/fsl_learn/api/health` to confirm PHP API routing and Apache `mod_rewrite`.
- **Apache & PHP Error Logs**: Located in `C:\laragon\tmp\` or your configured `php_error.log` for PDO/MySQL exceptions.
- **FastAPI / Uvicorn Console Logs**: Displayed directly in the terminal window launched by `start.bat` (`python run.py`).
- **Local Hugging Face Asset Cache**: Cached media assets and `repo_index.json` are stored under `backend/.cache/hf_assets/`.

### Quick Diagnostic Commands

Use these diagnostic commands in PowerShell or Command Prompt to inspect your runtime environment:

```powershell
# 1. Test MySQL connectivity and verify database tables
mysql -u root -p -e "USE fsl_learn; SHOW TABLES;"

# 2. Check if Apache (port 80), MySQL (port 3306), and FastAPI ML (port 8000) are actively listening
Get-NetTCPConnection -LocalPort 80, 8000, 3306 -ErrorAction SilentlyContinue | Select-Object LocalAddress, LocalPort, State, OwningProcess

# 3. Test the Python FastAPI Health Endpoint directly
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/health" -Method Get

# 4. Warm up the Hugging Face Intermediate asset cache
cd C:\path\to\FINAL-FSL\backend
python -m scripts.warm_intermediate_cache
```

For support contacts, curriculum tables, and system benchmarks, proceed to [Support & Reference](reference.md).
