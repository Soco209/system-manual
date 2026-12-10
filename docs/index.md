# FSLearn — Filipino Sign Language Vocabulary & Assessment Platform

Welcome to the **Official System User Manual** for **FSLearn** — a Web-Based Filipino Sign Language Instructional Tool Platform built specifically for elementary and high school Deaf and Hard-of-Hearing (DHH) learners, SPED teachers, and school administrators at **Tomas Sagun Integrated School**.

!!! note
    System Version: **Version 2.0.0 (PHP 8.x + FastAPI ML & Hugging Face Asset Service)**  
    Manual Release Date: **December 2026**  
    Partner Agency: **Tomas Sagun Integrated School — SPED Inclusive Learning (DepEd)**  
    Developed By: **Marian G. Marchan, Raymart T. Upao, Anjo A. Fernandez** (J.H. Cerilles State College — School of Computing Studies)

## Document Control

| Field | Details |
| :--- | :--- |
| **Document Title** | FSLearn Comprehensive System User Manual |
| **System Version** | Version 2.0.0 (PHP 8.x + FastAPI ML & Hugging Face Asset Service) |
| **Partner Agency** | Tomas Sagun Integrated School — SPED Inclusive Learning (DepEd) |
| **Academic Institution** | J.H. Cerilles State College, Pagadian City, Zamboanga del Sur — School of Computing Studies |
| **Developed By** | Marian G. Marchan, Raymart T. Upao, Anjo A. Fernandez |
| **Release Date** | December 2026 |

Submitted in partial fulfillment of the requirements for the Degree of **Bachelor of Science in Information Technology — Capstone Project 1 & 2**.

## Preface

This User Manual serves as the authoritative operational reference for **FSLearn — Web-Based Filipino Sign Language Instructional Tool Platform (Version 2.0.0)**. FSLearn is an inclusive web-based learning and academic management system built specifically to support Filipino Sign Language (FSL) instruction for Elementary and High School Deaf and Hard-of-Hearing (DHH) learners at Tomas Sagun Integrated School.

The manual is structured into six chapters following institutional documentation standards:

- **[Home & Overview](index.md)** — Institutional alignment, operational policies, multi-tier architecture, system workflow flowchart, prerequisites, and role access matrix.
- **[Installation & Setup](installation.md)** — Pre-installation checklist, step-by-step local deployment on Windows Laragon, environment secrets, database initialization, and verification.
- **[User Operations](usage.md)** — Step-by-step illustrated workflows for Sign In / Teacher Join, Principal Portal, Teacher Portal, and Learner Portal.
- **[Administration](administration.md)** — Centralized School Year management, Teacher Registration Codes, Teacher-Learner assignments, Learner account CRUD, transitions, and routine maintenance.
- **[Troubleshooting](troubleshooting.md)** — Common error codes, symptoms, resolutions, diagnostic endpoints, and log file locations.
- **[Support & Reference](reference.md)** — System performance benchmarks, contact information, references, Appendix A (Database Tables & 289-Lesson Curriculum), and Glossary.

**Intended Audience**: School Principals (System Administrators), SPED and FSL Teachers, Elementary and High School Learners, and IT support personnel responsible for deploying or maintaining the platform.

## Vision, Mission, Goals, and Objectives (VMGO)

### Department of Education (DepEd) & Partner School Alignment

- **DepEd Vision**: We dream of Filipinos who passionately love their country and whose values and competencies enable them to realize their full potential and contribute meaningfully to building the nation. As a learner-centered public institution, the Department of Education continuously improves itself to better serve its stakeholders.
- **DepEd Mission**: To protect and promote the right of every Filipino to quality, equitable, culture-based, and complete basic education where students learn in a child-friendly, gender-sensitive, safe, and motivating environment; teachers facilitate learning and constantly nurture every learner; and administrators and staff ensure an enabling and supportive environment for effective learning to happen.

### J.H. Cerilles State College — School of Computing Studies Goals

- Produce technically proficient and ethically grounded computing professionals capable of designing impactful, community-centered software systems.
- Advance inclusive educational technology initiatives that directly empower partner schools and special education programs in the region.

### FSLearn Platform Objectives

- Deliver a structured, **289-lesson** Filipino Sign Language curriculum spanning **Alphabet (26)**, **Basic (161)**, and **Intermediate (102)** levels.
- Provide real-time webcam Alphabet hand-landmark recognition via **MediaPipe Hands** and a SHA-256 verified **scikit-learn Random Forest** classifier.
- Enforce clear academic governance through school-year management, designated teacher registration codes, centralized learner management, **100% assessment mastery progression**, and printable PDF assessment reporting.

## Policies and Guidelines

All users of the FSLearn platform must adhere to the following operational, security, and ethical policies:

1. **Account Protection & Access Control**: The Principal account (`username: principal`) is a protected system account and cannot be deleted or modified via standard user management endpoints. Passwords must never be shared publicly.
2. **Designated Teacher Registration**: Teachers can only self-register using a single-use **8-character registration code** generated by the Principal under **Teacher & Class Management**. Each code expires automatically after **5 minutes** and is tracked in **Code History**.
3. **Centralized Learner Enrollment Integrity**: Learner accounts cannot be self-registered and cannot be created or modified by teachers (`HTTP 403`). Only the Principal creates, enrolls, updates, transitions (`Elementary` → `High School` → `Graduated`), and assigns learners to teachers.
4. **Non-Destructive Academic Audit Policy**: To protect academic history, learner accounts that already have recorded learning progress cannot be permanently deleted (the **Remove student** action is automatically disabled), and transitions between Elementary, High School, and Graduated preserve all prior lesson progress and assessment attempts.
5. **Camera & Learner Privacy**: Camera frames captured during **Sign & Spell** or **Alphabet** recognition are processed locally in the browser via MediaPipe Hands; only **63 numeric hand-landmark coordinates** are transmitted to the ML backend for classification — no raw webcam video is stored on the server.
6. **Credential & Token Confidentiality**: Environment secrets (`HF_TOKEN`, `HF_ASSET_TOKEN` in `backend/.env`) and generated user credential sheets must be kept confidential and never committed to public repositories.

## System Architecture and Overview

### High-Level Architecture

FSLearn operates on a decoupled three-tier web architecture designed for responsive classroom delivery on local networks (Laragon/XAMPP) as well as cloud deployment (Docker + Render). The core layers include:

- **Presentation Layer (`frontend/`)**: Static HTML5, TailwindCSS with scoped role stylesheets (`style.css`, `elementary-scoped.css`, `teacher.css`, `student.css`), and Vanilla JavaScript served via Apache. Uses **MediaPipe Hands** in the browser for real-time 21-point hand-landmark extraction and **jsPDF + autoTable** for client-side PDF report generation.
- **Application Layer (`backend/php/` & `backend/app/`)**: A dual-service backend consisting of:
    - The **PHP 8.3 REST API** (`backend/php/index.php`) accelerated with **Zend OPcache (128 MB)** and 30-second watermark-validated report caching, handling authentication, school years, teacher-learner assignments, progressive 100%-pass curriculum gating, assessments, and reports.
    - The **Python 3.11+ FastAPI ML & Asset Service** (`backend/app/main.py`, v2.0.0) serving `POST /api/recognize` (scikit-learn Random Forest across A–Z) and authenticated on-demand media streaming (`/api/assets/{path}`).
- **Data Persistence & Asset Layer (`database/` & Hugging Face)**: **MySQL 8.4** relational database (`fsl_learn`, **12 streamlined tables** + **6 composite report indexes**) storing users, school years, teacher/learner assignments, lesson progress, and assessment results (with JSON answers), paired with the private Hugging Face dataset repository (`anjofernandez/fslearn-gesture-assets`) storing the SHA-256 verified `model.pkl` and **1,456 curriculum media assets** with warm local disk caching (`backend/.cache/hf_assets/`).

The end-to-end operational workflow across authentication, role-based routing, and the three FSLearn portals is illustrated below.

![FSLearn Overall System Workflow Flowchart](assets/images/fig01-system-workflow-flowchart.png)

*Figure 1: FSLearn Overall System Workflow Flowchart illustrating user authentication, role-based routing, and core operational flows across Principal, Teacher, and Learner portals.*

### System Prerequisites

*Table 1: Hardware and Software System Prerequisites*

| Requirement Category | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) / macOS 12 / Ubuntu 22.04 | Windows 11 (64-bit) with Laragon or Docker Linux host |
| **CPU Resources** | Dual-core 2.0 GHz processor | Quad-core 2.4 GHz+ processor (for smooth MediaPipe camera tracking) |
| **Memory (RAM)** | 4 GB RAM | 8 GB RAM or higher |
| **Storage Space** | 2 GB free disk space (for venv, DB, and cached GIFs) | 5 GB free SSD space |
| **Web Server & Runtime** | Apache 2.4, PHP 8.1+, MySQL 8.0, Python 3.11 | Laragon Full (Apache 2.4.66 + PHP 8.3.30 with Zend OPcache + MySQL 8.4.3) + Python 3.11.9 venv |
| **Client Browser & Hardware** | Chrome / Edge / Brave (HTML5 + WebRTC webcam for Alphabet & Sign & Spell) | Latest Google Chrome + 720p webcam in well-lit classroom |

### User Roles and Account Management Permissions

FSLearn enforces strict role-based separation across three primary user roles — **Principal (System Administrator)**, **Assigned Teacher**, and **Learner** (classified as Elementary, High School, or Graduated). Table 2 summarizes exact create, read, update, and delete permissions enforced by the backend API.

*Table 2: Role-Based Permissions and Account Management Matrix*

| Capability / Operation | Principal (System Admin) | Assigned Teacher | Learner (Elem / High School) |
| :--- | :--- | :--- | :--- |
| **School Years** | Create, Edit, Activate, Archive, and manage ongoing SY (1 active SY at a time) | Read-only (views active SY & assigned roster) | Read-only (enrolled in active SY) |
| **Teacher Registration & Codes** | Generate one-time 8-char registration codes (5-min validity) and view Code History | Self-register on **Teacher Join** tab using a valid 8-char code | Not permitted |
| **Teacher-Learner Assignments** | Assign enrolled learners to teachers and **Remove Assignment** under **Teacher & Class Management** | Read-only (views assigned learners in **Classroom Students**) | Not permitted |
| **Create / Enroll Learners** | Create & Enroll learner accounts in **Learner Management** (auto-generates username & password; sets Elementary / High School) | Not permitted (`HTTP 403` — Principal only) | Not permitted |
| **Edit / Password / Transition / Delete Learners** | Edit learner name; Reset password; Transition to High School or Mark as Graduated; Remove learner (blocked if progress exists) | Read-only (inspects **Student Progress Detail** & assessment history) | Update Profile photo only (read-only Full Name & Username) |
| **FSL Lessons, Sign & Spell, Assessments & Reports** | View **Reports & School Overview** (Student Assessment & Progress Report + Overall School Summary Report + PDF export) | Present 289 FSL curriculum lessons in Slide View; use live Sign & Spell; monitor learner progress | Study 289 lessons sequentially (Alphabet → Basic → Intermediate); take assessments (**100%** score required to unlock next category/level) |

## Institutional Endorsement & Acknowledgment

??? info "Approval Sheet"
    This system user manual titled **"DEVELOPMENT OF A WEB-BASED FILIPINO SIGN LANGUAGE INSTRUCTIONAL TOOL PLATFORM FOR SPED TEACHERS TEACHING DEAF AND HARD-OF-HEARING LEARNERS,"** prepared and submitted by **MARIAN G. MARCHAN**, **RAYMART T. UPAO**, and **ANJO A. FERNANDEZ**, in partial fulfillment of the requirements for the Bachelor of Science in Information Technology Capstone Project, is hereby approved and endorsed for operational deployment, institutional archiving, and end-user adoption.

    | Role | Signatory |
    | :--- | :--- |
    | **Capstone Project Adviser** | Jaafar J. Omar, MSCS |
    | **End-User Representative 1 (Client)** | Emma E. Andales |
    | **End-User Representative 2 (Client)** | Fe Masamayor Butac |
    | **SAM Subject Instructor** | Efraim A. Barcela, MLIS |
    | **Capstone Project Coordinator** | Mark Lester P. Catungal |
    | **Dean, School of Computing Studies** | Elsie S. Ybanez, MSIT |

??? note "Acknowledgment"
    First and foremost, the researchers thank Almighty God for His guidance, wisdom, and blessings throughout the completion of this study.

    The researchers extend their heartfelt appreciation and sincere gratitude to:

    - **Mr. Jaafar J. Omar** (Capstone Adviser) for his invaluable guidance, patience, encouragement, and expert recommendations throughout the development of the study.
    - **Mr. Mark Lester P. Catunggal** (Capstone Coordinator) for his support, guidance, and assistance throughout the capstone undertaking.
    - **The Members of the Panel** for their thoughtful evaluations, constructive criticisms, and valuable recommendations.
    - **Ms. Emma E. Andales** and the **Teachers of Tomas Sagun Integrated School** for their cooperation, time, and insights aligning the system with the learning needs of Deaf and Hard-of-Hearing (DHH) learners.
    - **The Deaf and Hard of Hearing (DHH) Learners**, who inspired the creation of FSLearn and remain at the heart and purpose of this project.
    - **The Developers' Families and Parents** for their unconditional love, prayers, sacrifices, and unwavering support.
    - **The Quantum Thrones** (Marian G. Marchan, Raymart T. Upao, Anjo A. Fernandez) for their dedication, perseverance, teamwork, and commitment.

    > *"A mind needs books like a sword needs a whetstone."*
    > — Tyrion Lannister, Game of Thrones

## Documentation Navigation

| Manual Section | Target Audience | Primary Topics Covered |
| :--- | :--- | :--- |
| [Installation & Setup](installation.md) | Technical Administrators, IT Staff, Developers | Pre-installation checklist, Windows Laragon deployment, Hugging Face `.env` secrets, MySQL 8.4 schema & indexes, `start.bat`, and verification. |
| [User Operations](usage.md) | Principals, Teachers, Learners | Illustrated workflows for Sign In / Teacher Join, Principal Portal, Teacher Portal, and Learner Portal (289 lessons & 100% mastery assessments). |
| [Administration](administration.md) | School Principal (System Administrator) | School Years, 8-char Teacher Registration Codes, Teacher-Learner assignments, centralized Learner CRUD & transitions, and maintenance schedule. |
| [Troubleshooting](troubleshooting.md) | All Users, IT Support, Teachers | Common HTTP error codes (`401`, `403`, `400`, `409`, `404/503`), diagnostic endpoints, log locations, and PowerShell commands. |
| [Support & Reference](reference.md) | All Users, Evaluators, IT Staff | Performance & ML accuracy benchmarks, technical support contacts, 289-lesson curriculum table, database overview, glossary, and references. |

[Download the PDF manual](assets/fsl-learn-manual.pdf)
