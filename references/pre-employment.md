# Pre-Employment Fitness Screening: reference capture (2026-12-15)

Two sources that disagree. Personal data seen in source B (a real applicant's name, ID number,
nationality) is NOT copied; the design uses source A's sample applicant.

## Source A: old Figma design (cP8rILvFGaM9KcweMigR9G, Page 1)
Unique screens: step 1 form 847:13500 (copy 898:8637) and step 2 review 847:13039 (copy 898:8041).
Logged-in header: "Welcome / Abdulrahman Mohammed", menu Services, My applications, Switch user,
Other; My Favorites, My Profile, Notifications, Logout. Breadcrumb Home > Services >
Pre-Employment Fitness Screening. H1 "Pre-Employment Fitness Screening".
Left rail: steps "1 Application details", "2 Review Application"; "Help" box with Title A/B/C +
lorem (placeholder). Status tracker: 0% Submitted, 75% Under review, 100% Completed.
Info callout: "Please note contact details are retrieved from UAE Pass, if you wish to update
them, please update in UAE Pass"

### Step 1 form (2 columns)
- Applicant Details: Do you have Emirates ID (Yes) | Emirates ID \ Unified number * (784 - 1996 -
  1234567 - 8); Full name in Arabic * (Enter your full name in arabic) | Full name in English *
  (Enter your full name in english); Date of birth * (Select date) | Gender * (Select gender)
- Occupation details: Do you have a previous job? * (yes) | Proposed job title * ; Nature of the
  proposed job * (Select nature of proposed job) | Type of employer * (Select type); New employer/
  organization name * | Are you pregnant* (No); Medical history * (Select)
- Personal Habits: Do you smoke? * (No) | Do you consume alcohol * ; Family history * (I do not
  have any of the following diseases)
- Drug History: Did you receive medications during the past 2 years regularly? * (Yes) |
  Medication; Reason for medication (Select reason for medication) | Are you currently on this
  medication? (No); button "+ Insert new record"
- Surgical History: Surgeries and hospitalization that you have experienced * (Yes) |
  Hospitalization/procedures/operations; "+ Insert new record"
- Attachment and Declaration: Select Attachment Type * (Select type); Upload attachment * "This
  can be in either JPG, PNG or PDF format. Maximum file size is 10MB", "Drag files here or choose
  from folder"
- Declaration (2 checkboxes): "I declare that the information I have given is true and complete
  to the best of my knowledge and that I have not withheld any facts and I bear the consequence
  of providing any incorrect information." / "I give my consent to Emirates Health Services to
  share my health information and medical condition as well as my medical fitness certificate
  with the employer."
- Button: Proceed

### Step 2 review (label / value)
Review Application: Emirates ID 784-2000-1234567-8; Full name in English Abdulrahman Mohammed;
Full name in Arabic عبدالله محمد; Date of Birth 19/12/1996; Gender Male.
Occupation Details: Previous job Yes; Proposed job title Creative Director; Nature of proposed
job Office; Type of employer Government; New employer/organization name Emirates Health
Services; Medical history None; Pregnant No.
Personal Habits: Smoking No; Consuming alcohol No; Family history I do not have any of the
following diseases.
Drug History: Did you receive medications during the past 2 years regularly? Yes; Medication
Medication A; Reason for medication Reason A; Are you currently on this medication? No.
Surgical History: Surgeries and hospitalization that you have experienced Yes;
Hospitalization/procedures/operations Appendix operation.
Attachment: Attachment type Type A; Attachment Document.pdf. Buttons: Back, Submit.

## Source B: current production screen (image 3157:5304 on page "Medical Compliants | Pre
Employment Fitness Screening") + client screenshots of the new section
Header: MY APPLICATIONS, START A NEW APPLICATION, عربي; Welcome / <name>; Logout.
H1 "Pre-Employment Fitness Screening". Status tracker: New (done), 25% Paid, 75% Submitted,
100% Completed.
Left "Information" panel: "Your personal details are automatically retrieved from ICP/UAE PASS."
Occupational Details: "Federal Government applications must be initiated through Federal
Authority HR Gate (Bayanati). Other government applications can be initiated via this platform
and are available for both UAE Nationals and expatriates. Private sector applications are only
available for UAE Nationals and GCC citizens." Payment: "Ensure all required details are
completed, proceed with the payment, and receive confirmation via your registered email or
mobile number." Medical Screening Result: "An electronic certificate will be issued after the
medical screening and sent to your registered email or mobile number."
Form:
- Personal Information (read-only): Full Name (EN), Full Name (AR), Identity Number, Nationality;
  callout "Please note contact details are retrieved from UAE Pass, if you wish to update them,
  please update in UAE Pass"
- Occupational Details: Type of employer * radios Government (Federal), Government(Local Bodies),
  Semi-Government, Private; Nature of the proposed job * radios Office Based, Field Based;
  callout "If the desired job title is not available in the list, Please contact EHS to request
  its addition."; Organization Name * select (e.g. "Minister of State - Ahmed Al Sayegh");
  Proposed job title * search ("Search for a JobTitle"); callout "Please click on reset button
  to modify Employer details"
- NEW (client, V4): callout "Can't find your expected occupation in the list? Submit an
  occupation that is not available in the occupations list for review." + outline button
  "+ Add Missing Job Title" → modal "Add Missing JobTitle": JobTitle(English) "New JobTitle En",
  JobTitle(AR) "New JobTitle Ar"; Cancel, Save
- List of Examination Centers: Emirate select (Dubai); scroll list: Al Baraha Smart Medical
  Examination Center for Residency; Ibn Battuta Medical Examination Center for Residency; Dragon
  Mart Medical Examination Center for Residency; Alnahda Medical Examination Center for
  Residency; Salah Al Din Medical Examination Center for Residency; Al Refaa Medical Examination
  Center for Residency; Al Qouz Medical Health Center (cut off); warning note "Please visit one
  of the listed centers to complete the medical examination after submitting your application.
  Please note that these centers operate on a walk-in basis."
- Declaration (one checkbox, both sentences as in source A)
- Buttons: Reset, Save as Draft, Pay And Submit, Cancel
