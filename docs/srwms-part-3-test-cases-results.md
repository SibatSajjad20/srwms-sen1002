# SRWMS Part 3 — Test Cases & Results

## Test Environment

* **Prototype File:** `src/index.html`
* **Browser:** Google Chrome (Windows 11)
* **Date Tested:** December 27, 2026
* **Storage / Auth Mode:** Client-side `localStorage` (`srwms_proto_v4`) with demo password hashing
* **Tested By:** Saaim Mujtaba Awan (099) & Sibat Sajjad (102)

---

## Functional & Edge Test Cases

| TC ID | FR / NFR Ref | Test Scenario | Steps / Input | Expected Result | Actual Result | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | FR-01 | Register new account & login | Registered a new Customer account (`ali@test.local`, 6+ char password), then signed in. | Account is saved with hashed password; user logs in to the matching role view. | Account saved and redirected straight to the Customer dashboard after sign in. | Pass | Verified password was stored as a hash in `localStorage`. |
| TC-02 | FR-02 | Logout & session termination | While signed in, clicked **Logout** in the top bar. | Session clears, workspace hides, and login screen appears. | Session cleared immediately and returned to the sign-in screen. | Pass | Checked that workspace stayed hidden on refresh. |
| TC-03 | FR-03 | Submit new service request | Signed in as Customer, picked `Electrical`, typed issue description, clicked **Submit Ticket**. | Request is saved and appears at the top of the Customer's request list. | Ticket appeared at the top of the table with `Pending` badge and confirmation flash. | Pass | Clean layout; form resets after submit. |
| TC-04 | FR-04, SR-01 | Unique Ticket ID generation | Submitted two consecutive tickets back to back as Customer. | Sequential unique IDs generated (`SRW-1003`, `SRW-1004`). | Generated `SRW-1003` and `SRW-1004` with no duplicate IDs. | Pass | *Initially failed in v2 after cancelling a ticket (ID collided); fixed with `nextTicketNum` counter and re-tested.* |
| TC-05 | FR-05 | Customer status view | Opened Customer dashboard after submitting tickets. | Only the logged-in Customer's tickets and current statuses are displayed. | Only the Customer's own tickets showed up with accurate status badges. | Pass | Confirmed other users' tickets are filtered out. |
| TC-06 | FR-06 | Cancel a `Pending` request | Clicked **Cancel** on a `Pending` ticket (`SRW-1003`). | Status changes to `Cancelled` and Cancel button disappears. | Status updated to `Cancelled` (red badge) and the action button disappeared. | Pass | Worked as expected. |
| TC-07 | FR-07 | Manager unassigned queue | Signed in as Manager and set the status filter to `Pending`. | Unassigned `Pending` tickets are visible in the queue. | Filter showed only `Pending` tickets (`SRW-1001` flagged `Overdue`). | Pass | Search and filter work together smoothly. |
| TC-08 | FR-08 | Assign technician | As Manager, selected `Tech Demo` on `SRW-1001`. | Technician is linked and status updates to `Assigned`. | Dropdown saved `tech@srwms.local` and status badge switched to `Assigned`. | Pass | Flash message confirmed assignment. |
| TC-09 | FR-09 | Reassign or clear technician | As Manager, cleared the technician dropdown back to `Assign tech...`, then reassigned `Tech Demo`. | Technician updates cleanly without losing ticket data; clearing on `Assigned` returns status to `Pending`. | Ticket reverted to `Pending` when cleared and moved back to `Assigned` when reassigned. | Pass | *Fixed an earlier edge case where clearing a tech left the ticket stuck as `Assigned`.* |
| TC-10 | FR-10 | Technician work order view | Signed in as Technician via quick demo login. | Only tickets assigned to that technician are listed. | Only `Tech Demo`'s assigned work orders appeared in the table. | Pass | Unassigned tickets stay hidden from tech view. |
| TC-11 | FR-11, SR-02 | Valid status transitions | As Technician, clicked **Start Job** (`Assigned` -> `In Progress`), then **Complete** (`In Progress` -> `Completed`). | Status advances strictly in order without skipping states. | Drawer enforced `Assigned` -> `In Progress` -> `Completed` step by step. | Pass | No way to skip directly to `Completed`. |
| TC-12 | FR-12 | Add completion work notes | Typed `"Replaced starter and bulb"` in the Technician drawer before confirming completion. | Note is saved and visible in the table's **Notes** column. | Work note saved and displayed accurately under the **Notes** column. | Pass | Also tested pressing `Escape` to close drawer without saving. |
| TC-13 | FR-13 | Submit rating & feedback | Signed in as Customer, clicked **Rate** on the `Completed` ticket, picked `5`, added comment, clicked **Save Feedback**. | Rating and comment appear in the **Feedback** column; **Rate** button hides. | Showed `5/5` along with the comment; **Rate** button disappeared. | Pass | Feedback button only unlocks once status is `Completed`. |
| TC-14 | FR-14, SR-05 | Summary report KPI counts | Signed in as Manager and compared top KPI cards against table rows. | Total, Open Queue, Completed, and Overdue (>48h) counts match actual data. | All four KPI numbers matched the live rows in the table. | Pass | Overdue badge triggered properly on `SRW-1001` (>48h old). |
| TC-15 | FR-15, SR-03 | Admin role update & disable user | Signed in as Admin, changed test user's role, clicked **Toggle** to disable, logged out, and tried signing back in as that user. | Role updates properly; disabled user is blocked from signing in. | Role updated in table; login was blocked with `Account is disabled. Contact Admin.` | Pass | Self-disable also logs out cleanly. |
| TC-16 | NFR-04 | Empty ticket validation | As Customer, clicked **Submit Ticket** with an empty description field. | Flash message warns that a description is required; no empty ticket is created. | Displayed `Enter an issue description.` and table stayed unchanged. | Pass | Prevents blank records. |
| TC-17 | NFR-01 | Invalid password check | Attempted sign in with `customer@srwms.local` and password `wrongpass`. | Flash message displays `Invalid email or password.` and access is denied. | Login rejected with the expected error banner. | Pass | Worked for both wrong password and unknown email. |
| TC-18 | NFR-05 | Browser reload persistence | Created a new ticket, pressed `F5` to refresh, and signed back in. | Ticket and updated status persist from `localStorage`. | Ticket, status, notes, and feedback all remained intact after reload. | Pass | Checked in Chrome DevTools -> Application -> Local Storage. |

---

## Summary

* **Total Test Cases Run:** 18 (`TC-01` to `TC-18`)
* **Passed:** 18
* **Failed (at final run):** 0 *(2 minor issues found during early testing in `TC-04` and `TC-09` were fixed and re-tested)*

## Known Limitations (Prototype Scope)

* Data is stored locally in the browser (`localStorage`) rather than a central server database.
* Password hashing uses a lightweight client-side demo function rather than `bcrypt`/`Argon2`.
* Role-based access checks are enforced in client-side JavaScript handlers rather than a backend REST API.

## Evidence Screenshots

Save 4–6 screenshots in `/docs/screenshots/` and reference them in the final Part 3 report:

1. `01-login-quick-access.png` — Login screen with quick demo role cards
2. `02-customer-submit.png` — Customer submitting a new service request
3. `03-manager-queue.png` — Manager KPI strip and technician assignment dropdown
4. `04-technician-drawer.png` — Technician slide-over drawer updating status and notes
5. `05-feedback-admin.png` — Completed ticket with feedback / Admin user directory