# Administration and Account Management

In the FSLearn Version 2.0.0 architecture, all **School Year**, **Teacher Registration Code**, **Teacher-Learner Assignment**, and **Learner Account** lifecycle operations (**Create**, **Edit**, **Reset Password**, **Transition / Graduate**, and **Remove**) are centralized under the **Principal (System Administrator)** portal to safeguard academic records.

## Creating and Managing School Years (Principal Only)

1. From **School Administration &rarr; SCHOOL YEARS**, click the **+ CREATE NEW SCHOOL YEAR** button.
2. Select the target academic year from the **School Year** dropdown (e.g., `SY 2027-2028`) and click **Create School Year**.
3. Only one school year can be **Ongoing (active)** at a time; completed school years are archived read-only while preserving all existing accounts, lesson progress, and assessment histories.

![Create New School Year Modal](assets/images/fig26-create-school-year-modal.png)

*Figure 26: Create New School Year modal for establishing consecutive academic years.*

## Registering Teachers and Assigning Learners (Principal)

### Generating Teacher Registration Codes and Viewing Code History

Teachers do not register freely. The Principal generates a single-use **8-character alphanumeric registration code** valid for **5 minutes**:

1. From **SY 2026–2027 Academic Summary**, click **Teacher & Class Management**.
2. Click the **+** (**Register Teacher**) icon button in the left **Teachers** panel header to open the **Register Teacher** modal.
3. Click **Generate Code** to generate a unique 8-character code valid for 5 minutes and share it privately with the teacher so they can sign up on the Login page's **Teacher Join** tab.
4. Click **Code History** in the modal header to inspect previously generated codes and their **Used / Expired** statuses.

![Teacher and Class Management](assets/images/fig27-teacher-class-management.png)

*Figure 27: Teacher & Class Management showing the 29 Teachers list on the left and Available / Assigned Learners for Ana Cruz on the right.*

![Register Teacher Modal](assets/images/fig28-register-teacher-modal.png)

*Figure 28: Register Teacher modal for generating a one-time 8-character registration code (5-minute validity).*

![Registration Code History Modal](assets/images/fig29-registration-code-history.png)

*Figure 29: Registration Code History modal listing previously generated codes and their usage statuses.*

### Assigning and Removing Learners Under a Teacher

1. Inside **Teacher & Class Management**, select a teacher from the left **Teachers** list (e.g., Ana Cruz).
2. To assign learners: Check one or more learners under **Available Enrolled Learners** and click **Assign Selected**.
3. To unassign a learner: Click **Remove Assignment** beside an assigned learner under **Learners Under &lt;Teacher&gt;** to return them to the available pool for reassignment.

## Creating, Updating, Resetting Password, Transitioning, and Deleting Learners (Principal Only)

!!! warning "Centralized Learner Management Policy"
    Creating, editing, resetting passwords for, transitioning, and removing learner accounts are exclusively authorized for the **Principal** under **Learner Management**. Teacher endpoints block learner mutations (`HTTP 403`) so teachers focus on instruction and progress monitoring.

### Creating and Enrolling a New Learner Account

1. From **SY 2026–2027 Academic Summary**, click **Learner Management** to view all enrolled learners grouped into **Elementary Learners**, **High School Learners**, and **Graduated Learners** (with global search by name or username).
2. Click the **Add Learner** button at the top right to open the **Add Learner** modal.
3. Enter **First Name**, **Middle Name (Optional)**, **Last Name**, choose **Learner Classification** (`Elementary` or `Transition to High School`), optionally upload a **Profile Picture**, and click **Create & Enroll**.
4. The system automatically generates a unique **Username** and initial **Password** and enrolls the learner in the active school year. Share the generated credentials with the learner/teacher and assign the learner to a teacher in **Teacher & Class Management**.

![Principal Learner Management Directory](assets/images/fig30-principal-learner-management.png)

*Figure 30: Principal Learner Management directory displaying Elementary, High School, and Graduated counts, search bar, Transition buttons, and Action icons.*

![Add Learner Modal](assets/images/fig31-add-learner-modal.png)

*Figure 31: Add Learner modal for creating a learner account and enrolling them in SY 2026–2027.*

### Editing a Learner's Name and Resetting Password

1. Locate the learner in **Learner Management** and click the pencil (**Edit student**) icon under **ACTIONS**.
2. Update **First Name**, **Middle Name (Optional)**, or **Last Name** (**Username** is read-only to preserve login integrity) and click **Save Changes**.
3. To reset a learner's password: Click the key (**Reset password**) icon under **ACTIONS**, enter and confirm the new password, and save.

![Edit Student Modal](assets/images/fig32-edit-student-modal.png)

*Figure 32: Edit Student modal showing editable First, Middle, and Last Name fields with read-only username.*

### Transitioning to High School, Marking as Graduated, and Deleting a Learner

1. To advance a learner's classification: Click **Transition to High School** (for Elementary learners) or **Mark as Graduated** (for High School learners) under the **TRANSITION** column. Review the **Move Learner** confirmation modal — which preserves the learner's existing account and full learning progress — and click **Confirm**.

    ![Move Learner to High School Confirmation Modal](assets/images/fig33-move-learner-hs-modal.png)

    *Figure 33: Move Learner to High School confirmation modal preserving existing learner account and learning progress.*

2. To delete a learner account: Click the red person-remove (**Remove student**) icon under **ACTIONS** and confirm. Deletion is automatically blocked whenever the learner already has recorded learning progress to protect school assessment records.

## Summary of Account CRUD Operations by Role

*Table 3: Account Creation, Update, Transition, and Deletion Workflows Summary*

| Target Account | Performed By | Action | Navigation Path & Key Rules |
| :--- | :--- | :--- | :--- |
| **School Year** | Principal | Create / Manage | School Administration &rarr; SCHOOL YEARS &rarr; + CREATE NEW SCHOOL YEAR (1 ongoing SY at a time) |
| **Teacher** | Principal | Issue Registration Code | SY Overview &rarr; Teacher & Class Management &rarr; + Register Teacher &rarr; Generate Code (8-char, 5-min TTL) / Code History |
| **Teacher** | Teacher (Self) | Create Account | Login Page &rarr; Teacher Join tab &rarr; Enter name, username, password, and valid 8-char registration code |
| **Teacher** | Teacher (Self) | Update Name / Photo / Password | Sidebar &rarr; Profile Settings &rarr; Edit Name/Photo or Change Password |
| **Learner** | Principal | Create & Enroll | SY Overview &rarr; Learner Management &rarr; Add Learner &rarr; Enter name & classification (Elementary / High School) &rarr; Create & Enroll |
| **Learner** | Principal | Assign / Remove Teacher | Teacher & Class Management &rarr; Select Teacher &rarr; Assign Selected / Remove Assignment |
| **Learner** | Principal | Edit Name / Reset Password | Learner Management &rarr; ACTIONS &rarr; Edit student (pencil icon) or Reset password (key icon) |
| **Learner** | Principal | Transition / Graduate | Learner Management &rarr; TRANSITION &rarr; Transition to High School or Mark as Graduated (preserves all progress) |
| **Learner** | Principal | Delete / Remove | Learner Management &rarr; ACTIONS &rarr; Remove student icon (blocked if learner already has recorded progress) |
| **Learner** | Learner (Self) | Update Photo | Sidebar &rarr; Profile Settings &rarr; Change photo (Full Name & Username are read-only) |

## Routine Maintenance Tasks

*Table 4: Recommended Routine System Maintenance Schedule*

| Task Description | Frequency | Execution Command / Method |
| :--- | :--- | :--- |
| **MySQL Database Backup** | Weekly / Before Year-End Transitions | `mysqldump -h 127.0.0.1 -u root --single-transaction fsl_learn > backup.sql` |
| **Composite Index Verification** | After Fresh DB Imports | Apply `database/migrations/20261209_add_principal_report_indexes.sql` (6 covering/composite indexes) |
| **PHP Zend OPcache Check** | After PHP Upgrades | Verify `opcache.enable=1` and `opcache.memory_consumption=128` in Laragon `php.ini` |
| **Hugging Face Asset Cache Warmup** | After New Deployments | `cd backend && python -m scripts.warm_intermediate_cache` |
| **System Service Verification** | Daily (Start of Classes) | Run `start.bat` (Laragon) and verify Apache (`:80`), MySQL (`:3306`), and FastAPI (`:8000`) |
