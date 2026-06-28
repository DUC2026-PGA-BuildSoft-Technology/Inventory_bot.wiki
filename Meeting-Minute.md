# Meeting Minutes Log

# Meeting Minutes Log
## Week 11: [27/06/2026] - Testing, Staging Deployment & Staging Audit Preparation

### 👥 Attending
* **LORN David** (Project Manager & Scrum Master)
* **Udom Vathana** (Lead Bot Developer)
* **Lao Panha** (Database & Transaction Safety Developer)
* **Meuon Chettra** (API Integration Specialist)
* **Yeuon Sochiet** (UI Designer & Project Board Coordinator)

### 📊 Status
* **Sprint 5 Completion / Sprint 6 Initialization** (Final Staging & Auditing Phase)

---

### 💬 Discussion
* **Week 11 Milestone Deliverables**: Reviewed the requirements to pass the final preparation audit: compiling a 15+ test case verification matrix, ensuring zero-crash behavior under interaction attacks, listing the active staging bot handle in the README, and merging all branches into `main`.
* **Verification Test Matrix**: Discussed structuring a test matrix page in the Wiki. The team aligned on documenting **36 distinct test cases** covering happy paths (start menu, catalog, sales list, checkout, View Reports, user promotion, stock clear, user deletion, status toggling, product creation, updates), boundaries (inventory limits), negative cases (API offline), and execution attacks (malformed parameters, random strings, role verification, user bans, banned requests block, duplicate barcodes).
* **Zero-Argument Adjustments, Customizations & Reports**:
  * Verified that the **Stock Manager** (stock-manager role) can perform Stock In/Out directly via `[ ➕ Add 1/5/10 ]`, `[ ➖ Sub 1/5/10 ]`, `[ 🧹 Clear Stock ]` buttons, type custom values, or add new products to the catalog using the conversational wizard.
  * Verified that the **Owner & Manager** (owner and manager roles) can securely edit product specifications, delete items permanently, retrieve rolling daily, weekly, or monthly sales and stock movement logs summaries via the new **`📊 View Reports`**, and manage, promote, ban, or delete user accounts using the **`👤 Manage Users`** panel.
  * Checked visual image rendering on product details pages using Unsplash photos.
* **Zero-Crash Staging Assessment**: Checked `bot.catch(...)` and fallback routing. Inspected command parameters validation and error catch blocks. **Udom Vathana** and **Meuon Chettra** verified that the bot handles unhandled inputs (e.g. empty arguments in `/sell` or `/check_stock`, or unhandled media files/stickers) gracefully by responding with correct instructions instead of throwing exceptions.
* **Production Deployment to Render**: Checked the backend server startup configurations on Render. Confirmed the Express server and PostgreSQL Neon DB integrations operate stably under long polling.
* **Agile Board Clean-Up**: Verified that all task cards are mapped to developers and moved to the **Done** column on the Project Board.

---

### ⚙️ Decisions Made
* **Publish the Test Matrix Page** to the GitHub Wiki immediately.
* **Add Staging Link to README**: Place the active Telegram bot handle (e.g., `@SmartStockInventoryBot`) in the project's root `README.md` file.
* **Merge All Active Pull Requests**: Finalize branch merges into the `main` branch to ensure the working directory is clean before the instructor demonstration.

---

### 📋 Task Assignment

| Member | Task | Deliverable Alignment |
| :--- | :--- | :--- |
| **LORN David** | Test Matrix Wiki Page Compilation & Final README Review | 1. Test Matrix Page & 3. Production Staging Link |
| **Udom Vathana** | Telegram Button Navigation, Sales List Service & Callback Logic | 2. Elimination of Typed Arguments & 3. Graceful Spinner Resolution |
| **Lao Panha** | Transaction Safety Testing, Database Validation & Sales logging | 2. Elimination of Typed Arguments (DB Layer) |
| **Meuon Chettra** | Inline Keyboard Integration, Exchange API Testing & Catalog Flow | 2. Elimination of Typed Arguments (UI Layer) |
| **Yeuon Sochiet** | UI Screenshots, Button Map Layouts & Project Board Sync | 4. Agile Progress Verification |

---

### 📈 Progress
* [x] **Wiki Test Matrix Page**: Compiled with 36 comprehensive verification cases (happy paths, boundaries, and attacks).
* [x] **Zero-Crash Checks**: All bot command parameters validated, exception blocks checked, and fallback media handler added.
* [x] **Staging Link Integration**: Staging Telegram bot handle added to `README.md`.
* [x] **Pull Request Merges**: All active developer branches merged into the main production branch.
* [x] **Project Board Update**: Tasks moved to the Done column.

---

### 🗓️ Next Week
* Present the live project demo to the course instructors during the final evaluation.
* Deliver the final presentation deck.
* Hand over final project files and database seed credentials.

---

### 🔔 Meeting Outcome
The team successfully completed all Week 11 milestone deliverables. The Test Matrix Wiki page has been published, all branches have been merged, and the staging bot is deployed and verified as zero-crash compliant. The project is fully ready for the final audit and live demonstration.

---

### 📝 Final Sign-Off & Verification Record
By signing below, the development team confirms that the staging version is verified, clean of active development pull requests, and ready for deployment:

*   **LORN David** (Project Manager): *Approved & Signed* ✍️
*   **Udom Vathana** (Lead Bot Developer): *Approved & Signed* ✍️
*   **Lao Panha** (Database Developer): *Approved & Signed* ✍️
*   **Meuon Chettra** (API Developer): *Approved & Signed* ✍️
*   **Yeuon Sochiet** (UI/QA Coordinator): *Approved & Signed* ✍️


## Week 10: [20/06/2026] - User Experience Enhancement & Sprint 5 Completion

### 👥 Attending
* **LORN David** (Project Manager & Scrum Master)
* **Udom Vathana** (Lead Bot Developer)
* **Lao Panha** (Database & Transaction Safety Developer)
* **Meuon Chettra** (API Integration Specialist)
* **Yeuon Sochiet** (UI Designer & Project Board Coordinator)

### 📊 Status
* **Phase 3 Development** (Sprint 5)

---

### 💬 Discussion
* **Week 10 Milestone Alignment**: Reviewed the four instructor deliverables required for the technical audit: User Guide Wiki, Elimination of Typed Arguments, Graceful Spinner Resolution, and Agile Progress Verification.
* **System Architecture Integration**: Verified that button clicks trigger in-memory lists within the Node.js backend to prevent database bloat, and write to the PostgreSQL database (`sales`, `products`, and `stock_logs` tables) in a single atomic database transaction.
* **User History Validation**: Confirmed that the new button-based navigation satisfies the requirements from the May 23 Stakeholder Interviews:
  * Fast stock checks on buttons for **Chettra (Seller 1)** and **Sochhiet (Seller 2)**.
  * Real-time automated stock updates using database locking (`SELECT FOR UPDATE`) for **David (Owner)**.
  * Robust log auditing and low-stock alerts to prevent missing entries for the **Stock Manager**.
* **Hanging Spinner Fixes**: Inspected and verified the fix for the callback spinner issue. **Udom Vathana** verified that every action handler immediately invokes `ctx.answerCbQuery()` to satisfy the Graceful Spinner Resolution requirement.
* **Project Board Sync**: Audited the Sprint 5 GitHub Project Board, ensuring task cards link directly to verified developers.

---

### ⚙️ Decisions Made
* **Enforce a 100% button-driven inventory workflow for all roles**:
  * **Sellers (seller)**: Browse ➔ View Details ➔ Add to Sales List ➔ Confirm Sale.
  * **Stock Managers (stock-manager)**: Stock Adjustment menu buttons (`Add 1/5/10`, `Sub 1/5/10`, `Clear Stock`) and catalog product creation to perform direct Stock In/Out/Write-offs and catalog additions.
  * **Owners & Managers (owner & manager)**: Main Menu shortcut buttons to generate multi-timeframe sales and stock movement reports (daily, weekly, monthly), and manage, ban, or delete user accounts.
  This completely replaces manual keyboard entries, eliminating typed arguments for all roles.
* **Verify Transaction Lock Durability**: Ensure sales confirmations apply database transaction locks to prevent stock count overlaps.
* **Resolve Callbacks Immediately**: Enforce query resolution in all Telegram callback methods to prevent interface hanging.
* **Finalize Project Board Assignments**: Align all task cards to developers prior to the technical audit.

---

### 📋 Task Assignment

| Member | Task | Deliverable Alignment |
| :--- | :--- | :--- |
| **LORN David** | GitHub Wiki User Guide Compiling & Sprint 5 Review | 1. User Guide Initialization |
| **Udom Vathana** | Telegram Button Navigation, Sales List Service & Callback Logic | 2. Elimination of Typed Arguments & 3. Graceful Spinner Resolution |
| **Lao Panha** | Transaction Safety Testing, Database Validation & Sales logging | 2. Elimination of Typed Arguments (DB Layer) |
| **Meuon Chettra** | Inline Keyboard Integration, Exchange API Testing & Catalog Flow | 2. Elimination of Typed Arguments (UI Layer) |
| **Yeuon Sochiet** | UI Screenshots, Button Map Layouts & Project Board Sync | 4. Agile Progress Verification |

---

### 📈 Progress
* [x] **User Guide Initialization**: Completed and structured in the GitHub Wiki with explicit textual maps of the button interfaces.
* [x] **Elimination of Typed Arguments**: Implemented an in-memory Sales List Service and button-based confirmation workflow, allowing complete sales processing entirely via button clicks.
* [x] **Graceful Spinner Resolution**: Resolved all Telegram loading spinner hanging issues by integrating immediate callback answers.
* [x] **Agile Progress Verification**: Sync'd all Sprint 5 Project Board task cards, verifying developer assignments.

---

### 🗓️ Next Week
* Perform final end-to-end integration and load testing on Render.
* Compile demo scripts and slide decks for the final project presentation.
* Finalize the repository README and database schema documentation.

---

### 🔔 Meeting Outcome
The team successfully completed all Week 10 milestone deliverables. The Smart-Stock Inventory Bot is fully verified and prepared for the technical audit, featuring clean, button-based interfaces that comply with the course requirements.


<h2>Week 9: [06/06/2026] - Business Logic Integration &amp; CI/CD Deployment</h2><p>Attending:</p><ul><li><p>LORN David</p></li><li><p>Udom Vathana</p></li><li><p>Lao Panha</p></li><li><p>Meuon Chettra</p></li><li><p>Yeuon Sochiet</p></li></ul><p>Status:<br>Phase 3 Development</p><h3>Discussion</h3><ul><li><p>Reviewed system architecture.</p></li><li><p>Discussed API Payload Hooking.</p></li><li><p>Planned Synchronous and Asynchronous features.</p></li><li><p>Reviewed Render deployment workflow.</p></li><li><p>Planned GitHub CI/CD integration.</p></li></ul><h3>Decisions Made</h3><ol><li><p>Use Business Logic Layer to separate system functions.</p></li><li><p>Use Synchronous processing for:</p><ul><li><p>Login</p></li><li><p>Product Search</p></li><li><p>Stock Checking</p></li><li><p>Sales Recording</p></li></ul></li><li><p>Use Asynchronous processing for:</p><ul><li><p>Reports</p></li><li><p>Notifications</p></li><li><p>Database Backup</p></li><li><p>Analytics</p></li></ul></li><li><p>Implement automatic deployment from GitHub to Render.</p></li></ol><h3>Task Assignment</h3>
Member | Task
-- | --
LORN David | System Architecture Design & CI/CD Setup
Udom Vathana | Inventory Service Development
Lao Panha | Sales Service Development
Meuon Chettra | Database Integration & Testing
Yeuon Sochiet | Report Service & Documentation
<h3>Progress</h3><ul><li><p>Business Logic Design Completed.</p></li><li><p>API Payload Flow Completed.</p></li><li><p>Synchronous &amp; Asynchronous Flow Planned.</p></li><li><p>Deployment Workflow Designed.</p></li></ul><h3>Next Week</h3><ul><li><p>Implement service modules.</p></li><li><p>Connect database operations.</p></li><li><p>Configure automatic deployment.</p></li><li><p>Begin integration testing.</p></li></ul><h3>Meeting Outcome</h3><p>The team completed the design for Business Logic Integration, API Payload Hooking, Synchronous and Asynchronous processing, and CI/CD deployment workflow for the Smart-Stock Inventory Bot.</p></body></html><!--EndFragment-->
</body>
</html>

## Week 8: [5/30/2026] - Inventory Module & Dashboard Planning

**Attending:** LORN David, Udom Vathana, Lao Panha, Meuon Chettra, Yeuon Sochiet.
**Status:** Sprint Development
**Decisions Made:**
1. Completed user registration testing.
2. Started inventory management module development.
3. Designed inventory database structure.
4. Planned CRUD dashboard architecture.
5. Confirmed Render deployment workflow.
6. Added system health check endpoint.
7. Prepared project for deployment testing.
**Completed Tasks:**
* Tested Telegram user registration.
* Verified PostgreSQL database operations.
* Designed product inventory table.
* Implemented health check API.
* Planned dashboard CRUD workflow.
* Updated GitHub Project Board.
**Action Items:**
* LORN David to update project documentation and sprint report.
* Udom Vathana to implement `/stock` command.
* Lao Panha to prepare inventory sample data.
* Meuon Chettra to implement `/update` command.
* Yeuon Sochiet to design CRUD dashboard interface.
---
## Week 7: [5/23/2026] - Inventory Command Development
**Attending:** LORN David, Udom Vathana, Lao Panha, Meuon Chettra, Yeuon Sochiet.
**Status:** Feature Development
**Decisions Made:**
1. Started inventory management feature development.
2. Defined product database schema.
3. Designed Telegram command workflow.
4. Finalized inventory CRUD requirements.
5. Established API structure for future dashboard integration.
**Completed Tasks:**
* Created inventory table structure.
* Designed `/stock` command logic.
* Designed `/update` command logic.
* Designed `/sell` command logic.
* Updated project architecture documentation.
* Tested database connectivity.
**Action Items:**
* LORN David to review sprint progress.
* Udom Vathana to implement inventory commands.
* Lao Panha to validate inventory data structure.
* Meuon Chettra to test command responses.
* Yeuon Sochiet to prepare dashboard wireframe.
---
## Week 6: [5/16/2026] - User Registration & Database Integration
**Attending:** LORN David, Udom Vathana, Lao Panha, Meuon Chettra, Yeuon Sochiet.
**Status:** Phase 2 Development
**Decisions Made:**
1. Completed Telegram bot setup using Telegraf.
2. Implemented `/start` command.
3. Connected Node.js backend with Neon PostgreSQL database.
4. Added automatic user registration system.
5. Stored Telegram user data into PostgreSQL.
6. Added returning user detection logic.
7. Created system architecture design.
8. Finalized database schema for user management.
**Completed Tasks:**
* Created `.env` configuration.
* Connected Neon PostgreSQL database.
* Created PostgreSQL users table.
* Added database connection pool.
* Added Telegram bot commands.
* Added Express.js server.
* Tested `/start` registration flow.
* Tested returning user workflow.
**Action Items:**
* LORN David to update project Wiki documentation.
* Udom Vathana to improve database queries.
* Lao Panha to review database structure.
* Meuon Chettra to test Telegram bot integration.
* Yeuon Sochiet to prepare dashboard requirements.
---
## Week 5: [5/9/2026] - Project Realignment
**Attending:** LORN David, Udom Vathana, Lao Panha, Meuon Chettra, Yeuon Sochiet.
**Status:** Phase 2 Audit
**Decisions Made:**
1. Selected Scenario 3.4, Smart-Stock Inventory Bot.
2. Confirmed the business case as a wholesale garment or electronics shop in Orussey Market.
3. Reset the repository to remove leaked API keys.
4. Finalized Node.js as the backend language.
5. Confirmed PostgreSQL as the database solution.
6. Confirmed Render as the hosting platform.
7. Defined the Minimum Viable Bot commands.
8. Established GitHub workflow and branching strategy.
**Action Items:**
* LORN David to finish the GitHub Wiki setup.
* Udom Vathana to link the first three Issues to the Project Board.
* Lao Panha to prepare the database structure.
* Meuon Chettra to create the Telegram bot using BotFather.
* Yeuon Sochiet to prepare the dashboard UI mockup.
---
# Team Roles
| Name | Role | Responsibility |
| :--- | :--- | :--- |
| LORN David | Project Manager | Planning, Documentation, GitHub Wiki, Sprint Management |
| Udom Vathana | Backend Developer | Node.js Backend, API Development, Database Integration |
| Lao Panha | Database Manager | PostgreSQL Design, Database Maintenance, Data Validation |
| Meuon Chettra | Bot & API Developer | Telegram Bot Development, API Integration, Testing |
| Yeuon Sochiet | Frontend Developer | Dashboard UI Design, CRUD Interface, User Experience |
---
*(Add new entries at the top of this page every week)*