# E-Services: client requirements for design round V4 (received 2026-12-15)

Sources: client email (pasted by the user), "missing-components - Updated.html" (in
"Missing Components.rar"), 2 screenshots of the Pre-Employment screen. The archive did not
contain "tdra_dls-assessmentcriteria.xls" (still needed).

## Email asks
1. Missing components and accessibility
   - All components in the HTML list (below).
   - Birth and Death System dashboards for different user roles (Hospital User, PMD Admin, ...).
   - Accessibility points from the TDRA audit of V3 (audit report not received yet).
2. TDRA requirements and supporting evidence (full list in the xls), key ones:
   - User research before design and content planning; empathy maps; at least 4 personas
     from ethnographic research; user journeys and flows per persona.
   - Arabic-first content strategy; mobile-first design process.
   - Low-fidelity wireframes, mobile and desktop, Arabic and English.
   - Error pages 404, 403, 500.
   - A list of supporting evidence for each service.
3. Follow-up email: add a new section to the Pre-Employment screen (see below) and apply the
   TDRA audit accessibility points.

## Pre-Employment screen: new section (from screenshots)
Under "Proposed job title *" (search field "Search for a JobTitle"):
- Info panel: "Can't find your expected occupation in the list? Submit an occupation that is
  not available in the occupations list for review." + outline button "+ Add Missing Job Title".
- Button opens a modal "Add Missing JobTitle": fields "JobTitle(English)" (placeholder
  "New JobTitle En"), "JobTitle(AR)" (placeholder "New JobTitle Ar"); buttons Cancel, Save.
Context in the same screen: radio groups "Type of employer *" (Government (Federal),
Government(Local Bodies), Semi-Government, Private [disabled]) and "Nature of the proposed
job *" (Office Based, Field Based); info callout "If the desired job title is not available
in the list, Please contact EHS to request its addition."; "Organization Name *" select;
"Proceed" button.

## Missing components list (HTML) and DLS 4.0 mapping
| Client item | Content in the HTML | DLS 4.0 |
|---|---|---|
| Table (more than 5 columns) | Application No., Applicant Name, Application Date, Date of birth, Category, Status, Actions; sample rows (D/DU/000045/2024, Abdulrahman Mohammed, ...; status "Congratulations on your baby boy!/girl!", "Notification Submitted") | No table component: custom `Container / Data table` from tokens + Aegov-Badge + Aegov-Button sm / Dropdown for actions |
| Pagination | "Showing 1-10 of 174 results", "Page 10 of 13", First / Previous / 1 2 3 4 5 ... 17 / Next / Last | Aegov-Pagination (+ text) |
| Congratulations banners | "Congratulations on your baby boy!" / "baby Girl!" with illustrations (assets: CongratulationBoy/Girl svg) | Custom container + client illustration (ask) |
| Alerts | success / failed / info / warning, some with "View Details"; "Your payment was processed successfully. Thank you!" | Aegov-Callout (variants) |
| Attachments | Upload file; "Upload a file or drag and drop"; "PNG, JPG, GIF up to 10MB"; uploaded item "User-Attachment-1"; Scan Document / Upload Document (scan hidden on desktop) | Aegov-Fileupload (scan option: ask) |
| Application status labels | Not Completed, Ready to Pay, Under Process, Approved, Required More Information, Refund Requested, Refund Approved, Refund Rejected, Pending with MOHAP Medical Committee, Cancelled, Rejected, Deactivated, Fit, Fit with Committee, Fit for 1 Year, Unfit | Aegov-Badge, colour per status group |
| Loader | "Loading...", show/hide | No spinner: Aegov-Button is-loading / Aegov-Progress indeterminate |
| Form: Autocomplete | free-text search with clear (✕) | Aegov-Select (searchable) / Aegov-Input with search icon |
| Form: Mobile number | country code +971 / +91 / +44 | contact-number pattern (Aegov-Input-Group) |
| Form: Dropdown with search | Dubai, Abu dhabi, sharjah | Aegov-Select searchable |
| Tabs | underline; with icon (My account, Settings, Notifications, Support); with background (All services, Category 1-3) | Aegov-Tabs variants |
| Toast | "This is for testing purpose only", Close, check icon | Aegov-Toast |
| Field error | "Field Name", "Error: Please enter valid input." | Aegov-Form-Field error state |
| HCR card for category | People of Determination Health Card, GCC National, UAE National, Expatriate; code 80246002; Lorem description; Apply | Card Pattern / Service card or Aegov-Card (ask) |
| (implied) Step indicator | old flows use steps 1-5 | No stepper: Aegov-Timeline, or custom (ask) |
