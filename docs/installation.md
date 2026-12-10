# Installation and Configuration Guide

This guide provides step-by-step instructions for preparing, configuring, deploying, and verifying **FSLearn (Version 2.0.0)** on a local workstation or school server using Windows Laragon (or XAMPP on macOS).

## Pre-Installation Checklist

Before launching FSLearn on a local workstation or school server, verify that the following prerequisites are satisfied:

- **Laragon (Windows)** or **XAMPP (macOS)** is installed with **Apache** (`mod_rewrite` enabled), **PHP 8.3** (with **Zend OPcache** enabled in `php.ini` for optimal performance), and **MySQL 8.4** running on port `3306` (`127.0.0.1`).
- **Python 3.11+** is installed and accessible from the command line.
- **Port `80`** (HTTP Apache) and **Port `8000`** (FastAPI ML & Asset Service) are free and not blocked by another application.
- Valid **Hugging Face Read tokens** (`HF_TOKEN` for `model.pkl` and `HF_ASSET_TOKEN` for gesture GIFs/images) have been obtained from the project repository administrator.

!!! warning
    Keep `backend/.env` private and never commit Hugging Face tokens (`HF_TOKEN`, `HF_ASSET_TOKEN`) or database credentials to public repositories. Back up your `fsl_learn` database regularly before applying schema migrations or upgrading runtimes.

## Step-by-Step Deployment Instructions (Windows Laragon)

1. **Obtain the Project Files**: Clone or extract the `FINAL-FSL` project folder to your workspace (e.g., `C:\path\to\FINAL-FSL`):

    ```powershell
    git clone https://github.com/your-username/FINAL-FSL.git
    cd FINAL-FSL
    ```

2. **Configure Environment Secrets**: Copy `backend/.env.example` to `backend/.env` and populate `HF_TOKEN` and `HF_ASSET_TOKEN`. Never commit `backend/.env` to version control:

    ```ini
    HF_TOKEN=hf_your_model_read_token_here
    HF_ASSET_TOKEN=hf_your_asset_read_token_here
    HF_REPO_ID=anjofernandez/fslearn-gesture-assets
    HF_MODEL_FILENAME=models/model.pkl
    HF_ASSET_REPO_ID=anjofernandez/fslearn-gesture-assets
    HF_ASSET_REPO_TYPE=dataset
    HF_ASSET_REVISION=main
    ```

3. **Initialize the MySQL Database**: Start **Apache** and **MySQL** in Laragon, create the database `fsl_learn` (`utf8mb4_unicode_ci`), import `database/fslearn_database.sql` (12 tables + 289 lessons), and apply `database/migrations/20261209_add_principal_report_indexes.sql` (6 composite indexes):

    ```sql
    CREATE DATABASE IF NOT EXISTS `fsl_learn` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    USE `fsl_learn`;
    SOURCE C:/path/to/FINAL-FSL/database/fslearn_database.sql;
    SOURCE C:/path/to/FINAL-FSL/database/migrations/20261209_add_principal_report_indexes.sql;
    ```

4. **Sync Files and Launch Services**: Double-click or run `start.bat` from the project root:

    ```bat
    start.bat
    ```

    This script automatically copies `backend/php/*` to `C:\laragon\www\fsl_learn\` and `frontend/*` to `C:\laragon\www\fsl_learn\frontend\`, sets up the Python virtual environment in `backend/venv`, installs `requirements.txt`, and starts `uvicorn` on port `8000`.

!!! tip
    For optimal PHP API performance, verify that Zend OPcache is active in Laragon's `php.ini` with `opcache.enable=1` and `opcache.memory_consumption=128`.

## Post-Installation Verification

Perform these checks immediately after launching `start.bat` to verify that both backend services and the media proxy pipeline are healthy:

1. **Verify FastAPI ML & Asset Service Health**: Open `http://127.0.0.1:8000/api/health` in a browser (or query it via terminal):

    ```powershell
    curl -i http://127.0.0.1:8000/api/health
    ```

    Confirm that the JSON response reports:

    - `status: "ok"`
    - `model_loaded: true`
    - `classes_count: 26`
    - `asset_token_configured: true`

2. **Verify Frontend & Animated Media Pipeline**: Navigate to the Landing Page and Login Portal in Google Chrome or Microsoft Edge:

    ```text
    http://localhost/fsl_learn/frontend/index.html
    http://localhost/fsl_learn/frontend/login.html
    ```

    Confirm that the animated **A**, **B**, and **C** sign language GIF cards load cleanly (served via `Apache` &rarr; `assets.php` &rarr; FastAPI Hugging Face local disk cache).

Once verified, proceed to [User Operations](usage.md) for illustrated workflows across the Principal, Teacher, and Learner portals, or [Administration](administration.md) to configure School Years, Teachers, and Learners.
