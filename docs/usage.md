# Core Operations and User Instructions

This chapter provides step-by-step illustrated operational workflows for accessing FSLearn and using each of its three role-based portals: **Principal (System Administrator)**, **Assigned Teacher**, and **Learner (Elementary and High School)**.

## Accessing the System and Logging In

FSLearn opens on a welcoming public landing page at `http://localhost/fsl_learn/frontend/index.html` featuring platform highlights and animated FSL alphabet previews, with direct **START LEARNING** and **SIGN IN** buttons leading to the unified authentication portal (`frontend/login.html`). Users are automatically routed to their role-specific workspace upon authentication.

![FSLearn Landing Page](assets/images/fig02-landing-page.png)

*Figure 2: FSLearn Landing Page (index.html) displaying platform overview, navigation bar, and animated Alphabet GIF showcase.*

### Signing In to an Existing Account

1. Open a supported browser and click **SIGN IN** (or navigate directly to `http://localhost/fsl_learn/frontend/login.html`).
2. On the default **Sign In** tab, enter your assigned **USERNAME** (e.g., `principal`, `ana.cruz`, or `chloe.manalo`) and **PASSWORD**.
3. *Optional*: Click the eye icon inside the **PASSWORD** field to toggle password visibility while typing.
4. Click **Login** to authenticate. Principals and Teachers are directed to `teacher.html`; Learners are directed to `student.html`.

![FSLearn Login Portal Sign In Tab](assets/images/fig03-login-sign-in.png)

*Figure 3: FSLearn Login Portal (Sign In Tab) displaying role login guidance and live Alphabet GIF cards.*

### New Teacher Self-Registration (Teacher Join)

New teachers who received a single-use **8-character registration code** from the Principal register on the **Teacher Join** tab:

1. Click the **Teacher Join** tab at the top of the login card.
2. Enter your **FIRST NAME**, **LAST NAME**, desired **USERNAME**, **CREATE PASSWORD**, and **CONFIRM PASSWORD**.
3. Enter the **8-character alphanumeric TEACHER REGISTRATION CODE** issued by the Principal and click **Create Teacher Account**.

![Teacher Join Self-Registration Form](assets/images/fig04-teacher-join.png)

*Figure 4: Teacher Join self-registration form requiring the Principal-issued 8-character registration code.*

---

## Principal Portal Operations (System Administrator)

Signing in as the Principal (`username: principal`; display name: **FE MASAMAYON BUTAC**) opens the **School Administration** workspace, organized around two sidebar sections — **School Administration** and **Reports** — plus the bottom-left **Profile** button and **Logout** control.

### School Years and Academic Summary Overview

1. Logging in as Principal lands directly on **School Administration &rarr; SCHOOL YEARS**, showing the **ONGOING** school year card (e.g., `SY 2026–2027`, Jun 1, 2026 – Mar 31, 2027) and the **+ CREATE NEW SCHOOL YEAR** button.
2. Click the ongoing school year card (**SY 2026–2027**) to open the **Academic Summary** dashboard showing live KPIs (**Teachers: 29**, **Enrolled Learners: 29**, **Active Classrooms: 29**) and the two **Academic Tools** shortcuts: **Teacher & Class Management** and **Learner Management**.

![Principal School Years View](assets/images/fig05-principal-school-years.png)

*Figure 5: School Administration — SCHOOL YEARS view displaying ongoing SY 2026–2027 and + CREATE NEW SCHOOL YEAR button.*

![Principal SY 2026-2027 Academic Summary](assets/images/fig06-principal-academic-summary.png)

*Figure 6: Principal SY 2026–2027 Academic Summary showing live KPIs and shortcuts to Teacher & Class Management and Learner Management.*

### Generating and Printing Academic Reports

1. Click **Reports** in the left navigation sidebar to open **Reports & School Overview**, displaying live **SCHOOL SUMMARY** KPIs (**Total Learners**, **Average Lesson Progress**, **Average Assessment Score**) and the two **Available Reports** cards.

    ![Reports and School Overview](assets/images/fig07-reports-school-overview.png)

    *Figure 7: Reports & School Overview displaying live school summary KPIs and the two available report cards.*

2. Click **Student Assessment & Progress Report** to inspect **All Learner Performance**, **Lowest Learner Progress**, or **Individual Learner Performance** filtered by **School Year** and **Learner Classification** (`All` / `Elementary` / `JHS` / `Graduated`), complete with side-by-side progress and assessment bar charts.

    ![Student Assessment and Progress Report](assets/images/fig08-student-assessment-progress-report.png)

    *Figure 8: Student Assessment & Progress Report displaying interactive filters, summary cards, bar charts, and Generate Printable Report.*

3. Click **Overall School Summary Report** to view school-wide indicators (**Total Learners**, **Average Lesson Progress**, **Average Assessment Performance**, **Learners With Assessment Records**) and **Visual Summary** distribution charts.
4. Click **Generate Printable Report** in either view to export a formatted PDF report via **jsPDF**.

    ![Overall School Summary Report](assets/images/fig09-overall-school-summary-report.png)

    *Figure 9: Overall School Summary Report displaying school indicators, progress distributions, and printable PDF export.*

### Managing Principal Profile and Password

1. Click your profile button at the bottom-left of the sidebar (**FE MASAMAYON BUTAC**) to open **Profile Settings**.
2. Update your profile photo or **First / Middle / Last Name** and click **SAVE PROFILE CHANGES** (**Username** is read-only), or click **Change Password** under **Security & Password**.

![Principal Profile Settings](assets/images/fig10-principal-profile-settings.png)

*Figure 10: Principal Profile Settings showing Account Information and Security & Password controls.*

---

## Teacher Portal Operations (Assigned Teacher)

When an **Assigned Teacher** (e.g., Ana Cruz, `username: ana.cruz`) signs in for the first time, FSLearn displays a **4-step Welcome Walkthrough** modal. After dismissing the walkthrough, the teacher uses three sidebar modules — **FSL Lessons**, **Classroom Students**, and **Sign and Spell** — plus **Profile** and **Logout**.

### Presenting FSL Curriculum Lessons (Slide View)

1. Click **FSL Lessons** in the left sidebar to open the **Filipino Sign Language Curriculum** displaying **Alphabet Level (26 Lessons)**, **Basic Level (153/160 Lessons)**, and **Intermediate Level (102 Lessons)**.
2. Click **View Lessons &rarr;** on any level card to open the **Slide View** with a scrollable thumbnail strip on the left, live sign language GIF demonstration, description, **Teaching Tip** callout, navigation chevrons, and the **Present** button for full-screen classroom projection.

![Teacher Filipino Sign Language Curriculum](assets/images/fig11-teacher-fsl-curriculum.png)

*Figure 11: Teacher Filipino Sign Language Curriculum showing Alphabet, Basic, and Intermediate level cards.*

![Alphabet Level Lessons Slide View](assets/images/fig12-alphabet-slide-view.png)

*Figure 12: Alphabet Level Lessons Slide View displaying thumbnail pane, animated Letter A GIF, Teaching Tip, and Present button.*

### Monitoring Assigned Learners and Student Progress Details

1. Click **Classroom Students** in the left sidebar to view the learners assigned to you for the active school year (e.g., Chloe Manalo under Ana Cruz) with live **Alphabet**, **Basic**, and **Intermediate** completion bars.
2. Click any learner row to open **Student Progress Detail** showing **OVERALL PROGRESS (%)**, **COMPLETED LESSONS**, **COMPLETED LEVELS**, and per-level **Learning Progress** rows with **View** buttons to inspect lesson details and assessment history.

![Teacher Classroom Students Roster](assets/images/fig13-teacher-classroom-students.png)

*Figure 13: Teacher Classroom Students roster listing assigned learners and live level completion bars (read-only account monitoring).*

![Student Progress Detail View](assets/images/fig14-student-progress-detail.png)

*Figure 14: Student Progress Detail view showing Chloe Manalo's overall progress (73%), completed lessons (211/288), and per-level drill-down.*

### Live Sign & Spell Practice Workspace

1. Click **Sign and Spell** in the left sidebar and grant browser webcam permission when prompted.
2. Type a target word or sentence (up to **60 characters**, e.g., `HELLO`) in the **WORD OR SENTENCE** box and click **Confirm**.
3. Perform each FSL alphabet sign in front of the camera; MediaPipe extracts **63 normalized hand-landmark coordinates** and the FastAPI Random Forest classifier recognizes each letter across the **SPELLING TARGET** tiles.

![Teacher Sign and Spell Workspace](assets/images/fig15-teacher-sign-and-spell.png)

*Figure 15: Teacher Sign and Spell workspace displaying target phrase input (Max 60 chars) and letter spelling tiles (H E L L O).*

### Updating Teacher Profile

1. Click your name button at the bottom-left of the sidebar (**Ana Cruz**) to open **Profile Settings**.
2. Click **Change Photo** to upload an avatar, update **First / Middle / Last Name** and click **Save Profile Changes**, or click **Change Password** under **Security & Password**.

![Teacher Profile Settings](assets/images/fig16-teacher-profile-settings.png)

*Figure 16: Teacher Profile Settings for updating profile photo, personal name, and password.*

---

## Learner Portal Operations (Elementary and High School)

Learners sign in using credentials created by the Principal and access two streamlined sidebar sections: **FSL Lessons** and **My Assessments**, plus **Profile Settings**. Regardless of Elementary or High School classification, all learners follow a common progressive learning sequence (**Alphabet &rarr; Basic &rarr; Intermediate**) and must achieve a **perfect 100% score** on each category assessment to unlock the next category or level.

!!! note
    Every level and category enforces **100% assessment mastery progression** so learners build solid retention before advancing.

### FSL Learning Levels and Progressive Category Unlocking

1. After signing in (e.g., `chloe.manalo` or `christian.velasco`), **FSL Learning Levels** displays **Alphabet Level (26 Lessons)**, **Basic Level (160 Lessons)**, and **Intermediate Level (102 Lessons)**. Levels remain locked until the prior level and its assessment are passed with **100%**.

    ![Learner FSL Learning Levels Locked](assets/images/fig17-learner-levels-locked.png)

    *Figure 17: Learner FSL Learning Levels (Chloe Manalo) showing Alphabet completed (100%) while Basic & Intermediate remain locked pending 100% Alphabet Assessment.*

    ![Learner FSL Learning Levels Basic Unlocked](assets/images/fig18-learner-levels-basic-unlocked.png)

    *Figure 18: Learner FSL Learning Levels (Christian Velasco) showing Basic Level unlocked after passing the Alphabet Assessment with 100%.*

2. Click **Alphabet Level** and select **Letter A** to study the live sign GIF on the left and practice live hand signing on the right **Sign & Practice** webcam panel.

    ![Alphabet Level Lesson 1 Letter A](assets/images/fig19-learner-alphabet-lesson-a.png)

    *Figure 19: Alphabet Level Lesson 1 (Letter A) displaying live sign animation on the left and webcam Sign & Practice recognition panel on the right.*

3. Once **Basic Level** is unlocked, click **Basic Level** to browse its **15 categories** (Numbers through H Questions). Use the **Focus Mode** toggle for distraction-free carousel navigation; cards display **Passed (100%)**, **Challenge Ready!**, or **Locked** states.

    ![Basic Level Categories Grid](assets/images/fig20-learner-basic-categories.png)

    *Figure 20: Basic Level Categories grid displaying Focus Mode toggle alongside Passed (Numbers), Challenge Ready (Colors), and Locked category states.*

### 4-Step Interactive Lesson Flow (Word &rarr; Image &rarr; Sign Language &rarr; Activity)

1. Open an unlocked category (e.g., **Numbers**) and select **Lesson 1 (One / Isa)**.
2. **Step 1 — WORD**: Review the vocabulary term in English (**ONE**) and Filipino (**ISA**), then click **Next**.

    ![Basic Level Lesson Step 1 WORD](assets/images/fig21-learner-basic-step1-word.png)

    *Figure 21: Basic Level Lesson Step 1 (WORD) presenting English (ONE) and Filipino (ISA) bilingual vocabulary cards.*

3. **Step 2 — IMAGE & Step 3 — SIGN LANGUAGE**: Observe the visual concept illustration, then watch the live FSL demonstration GIF (**Now, Sign It!**) alongside the bilingual word summary, and click **Start Activity**.

    ![Basic Level Lesson Step 3 SIGN LANGUAGE](assets/images/fig22-learner-basic-step3-sign.png)

    *Figure 22: Basic Level Lesson Step 3 (SIGN LANGUAGE) displaying the 4-step stepper, English/Filipino word card, animated sign GIF, and Start Activity button.*

4. **Step 4 — ACTIVITY**: Complete the interactive exercise to mark the lesson **Mastered** and unlock the next lesson or category assessment.

### My Assessments, Attempt History, and Learner Profile

1. Click **My Assessments** in the left sidebar to view **Alphabet Assessment**, **Basic Category Assessments**, and **Intermediate Category Assessments** with passed and recorded counts.
2. Click any assessment card (e.g., **Numbers**) to open its **Assessment History** modal showing **LATEST SCORE**, **BEST SCORE**, **TOTAL ATTEMPTS**, **Passing Requirement (100%)**, and individual recorded attempts.
3. Click your profile button at the bottom-left (e.g., **Chloe Manalo**) to open **Profile Settings**, update your profile photo via **Change photo**, or review your read-only **Full Name** and **Username**.

![Learner My Assessments Dashboard](assets/images/fig23-learner-my-assessments.png)

*Figure 23: Learner My Assessments dashboard grouping Alphabet, Basic Category, and Intermediate Category assessment progress.*

![Numbers Assessment History Modal](assets/images/fig24-learner-assessment-history.png)

*Figure 24: Numbers Assessment History modal displaying Latest Score (10/10 — 100%), Best Score, Total Attempts, and Passed status.*

![Learner Profile Settings](assets/images/fig25-learner-profile-settings.png)

*Figure 25: Learner Profile Settings displaying Change photo button, read-only Full Name/Username, and encrypted password notice.*

For Principal administration workflows including School Years, Teacher Registration Codes, and Learner CRUD, continue to [Administration](administration.md).
