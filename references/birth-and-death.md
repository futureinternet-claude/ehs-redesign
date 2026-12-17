# Birth and Death Certification: old design content (source file)

Source: Figma `neVm0OujjtCLe5SE2gig2N`, page `All Services Design` 2094:44. Captured 2026-12-15.
No new role screens (Hospital User, PMD Admin): user, 2026-12-15.

## Services on the page (9 flows, ~45 frames, 1440 wide)
1. Issue of a Birth Certificate: All Requests 2137:22697, Birth Details 2134:19161, Application
   details 2134:19700, Delivery details 2134:20035, Preview 2134:20446, Pay 2134:21283
   (second set 4004:4725 … 4004:5416 = variant copies).
2. Issue of an Authenticated Copy of Birth Certificate: 2137:23380, 2137:23860, 2137:24084,
   2137:25045, 2137:25838.
3. Issue of a Replacement for Lost Birth Certificate: 2137:26637, 2137:26983, 2137:27572,
   2137:28156, 2137:28941.
4. Modification of Birth Certificate Details: 2143:4976, 2137:29620, 2137:30740, 2137:31341,
   2137:32007, 4074:13961.
5. Issue of Age Estimation Certificate: 2143:5276, 2143:5519, 2143:6584 Details, 2143:7112
   Delivery, 2143:7697 Preview, 2143:8482 Pay.
6. Issue of a Death Certificate: 4004:4216 (+ flow 1 copies 4004:4871, 4004:5036, 4004:5552).
7. Issue of an Authenticated Copy of Death Certificate: 4004:6363 … 4004:7152.
8. Issue of a Replacement of a Death Certificate (sic "loginDeath"): 4004:11349 … 4004:12714.
9. Modification of Death Certificate Details: 4004:13923 … 4004:14712.

## Flow 1, Issue of a Birth Certificate (sic breadcrumb "Issue of a Blth Certificate")
Breadcrumb Home > Services > Services > Issue of a Birth Certificate. Rail 5 steps: Birth
Details, Application Details, Delivery Details, Preview, Pay. Tracker Submitted / Paid / Under
review / Completed.
- **All Requests** (2137:22697): "Search with QAID number" (value B/DU/000109/2024); result
  row Qaid (registration number | Date of birth 13/11/2024 12:00:00 Am | "Apply for a birth
  certificate".
- **Birth Details** (2134:19161): rows Qaid (registration number) B/DU/000109/2024; Gender Male;
  Date of birth 16/12/2024 6:00:00 AM; Place of birth Hospital; Mother Name LIza; Mother's
  nationality Jordan; Father Name Ashraf; "Father Name" (sic, = Father's nationality) Jordan.
  Expandable "What to do if the above details are incorrect" (Lorem ipsum). Back / Save & Continue.
- **Application details** (2134:19700): Baby's name in Arabic | Baby's name in English ("Name");
  "Select number of certificates": Number Of Arabic certification | Number Of English
  certification, hint "Each certificate costs AED 50. You can order between 1 and 10".
  Back / Save & Continue.
- **Delivery details** (2134:20035): option cards "Self pickup" (badge "fastest option", "Pickup
  From Public Health Center - Union Service Center - Dubai") / "Deliver to an address" ("AED
  20.75 delivery fee applicable Delivery requires 1 working day"); Receiver contact name * |
  Flat / Villa Number and Name; Street | Area; Number * (+971) | Receiver city * (Dubai).
  Back / Save & Continue.
- **Preview** (2134:20446): Certificate details (Baby full name in English Mohammed, in Arabic
  محمد, each with "Change"; Qaid; Gender; Date of birth; Place of birth (sic shows a date);
  Mother Name Fatema; Mother's nationality; Father Name; Father's nationality); Number of
  certificates (Arabic 04, English 06, "Change"); Add ons: "Apply for attestation" ("select this
  if you need to use the certificate outside of the UAE", "Choose Attestation Country"), "Health
  Card" ("By Emirates Health Services AED 110, in addition to birth certificate fees"); terms
  checkbox; Back / Save & Continue.
- **Pay** (2134:21283): Certificate fee x 2 AED 100; Service fee AED 10; Total AED 110; Back / Pay.
- Congratulations banner (client requirement) = local `Pattern / Congratulations banner`.

## Source issues
- Typos: "Blth", "Qaid (registration number" (no bracket), "Father Name" twice, Place of birth
  shows a date in Preview, "LIza" vs "Fatema", "loginDeath". Fee examples inconsistent
  (x2 = AED 100 vs 4 + 6 certificates).

## Services 2-9 (captured 2026-12-17)
All use a 4-step rail: Application Details, Delivery Details, Preview, Pay (service 6 uses the
5-step rail of flow 1). Delivery and Pay are the same as flow 1 (Delivery adds the subtitle
"Choose how you would like your certificate to be delivered" in service 2). Preview Add ons
= "Apply for attestation" only (no Health Card) in services 2-9.

### Select screen (services 2, 3, 4, 7, 8, 9)
Title = service name; "Select a birth certificate to reissue a copy" (death services: "Select a
death certificate to reissue a copy"; service 9 says birth, sic) with a Select ("Select") and
button "Next"; collapsed "Search with QAID number" (inside: Registration (Qaid) Number
B/AJ/000049/2024; Mother Date Of Birth | Father Date of Birth, DD-MM-YYYY, "Or"; Search;
result: Qaid (registration number, Baby name Ahmad, Date of birth 13/11/2024 12:00:00 Am, Status
Submitted, "Request for Authenticated Birth Certificate Copy", "Request"); "Frequently Asked
Questions": What are the key EHS regulations in the UAE? / What are the employer's
responsibilities under EHS laws? / How can businesses comply with environmental regulations? /
How can companies improve occupational health and safety? (answers Lorem ipsum).
Source titles: 3 and 4 select screens say "Issue of a Replacement for Lost Birth Certificate";
8 says "Issue of an Authenticated Copy of Death Certificate"; 9 says "Request Death Certificate
Modification".

### 2 Authenticated Copy of Birth / 3 Replacement for Lost Birth
- Application Details: "Details" = flow 1 Preview rows (with Change), then "Select number of
  certificates" (as flow 1). Preview = flow 1 Preview without Health Card.

### 4 Modification of Birth Certificate Details
- "BIRTH CERTIFICATE MODIFICATION" (2137:29620): Application Number: B00614600049;
  Registration (Qald, sic) Number B/AJ/000049/2024; Status Notification Submitted; table
  Attributes | Current Value | New Value | Action (Add, Select; محمد / Mohammad; Abdul Kader ->
  Abdul / Kader); Back.
- Application Details: "Details from the certificate": Qaid B/DU/000109/2024; Father name (AR)
  عمر / حمدان; Father name (EN) Umer; Father nationality Antigua and Barbuda; Mother name (AR)
  عمر / حمدان; Mother name (EN) Umer; Baby name (AR) عمر / حمدان; Baby name (EN) Umer (each
  "Current Value" + "Modify"); Baby gender Male; Baby date of birth 11/13/2024 12:00:00 AM;
  then Select number of certificates.
- Preview: Certificate Details (Qaid, Gender Male, Date of birth); "Modify birth certificate
  details": Father name (AR) Mohammaf (sic) + Change; Number of certificates; Add ons.

### 5 Issue of Age Estimation Certificate
- List (2143:5276): "Issue of age estimation certificate"; Search, Filter, Add; table
  Registration (Qaid) Number | Person Name | Date of Birth | Nationality | Status | Transaction
  Date | ACTIONS.
- Request (2143:5519): "Age estimation certificate request"; Application details "Enter your
  child's name in English and Arabic": Arabic name | Name; Gender | Nationality (Select); Birth
  Place | Submitted place; Mobile Number * (+971) | Email* ("Enter your email").
- Details (2143:6584): "Details from the Certificate" (flow 1 rows with Change); Attachments
  (4007:21355: Photo, Passport, Other, Other; descriptions Lorem ipsum; "Upload A file / Choose
  File / No file Chosen"); Select number of certificates.

### 6 Issue of a Death Certificate
- Search (4004:4216): "New death certificate": Registration (Qaid) Number B/AJ/000049/2024 |
  Deceased Date of Birth DD-MM-YYYY; Search.
- Step 1 (rail label "Birth Details", sic): Deceased Name (AR) (value shows a Qaid, sic);
  Deceased Name (EN) Omar Hussam; Qaid B/DU/000109/2024; Nationality Jordan; Date of Death
  16/12/2024 6:00:00 AM; Gender Male; Religion Islam; Place of Death Medical Institute
  (Hospital); Age 24; "What to do if the above details are incorrect".
- Application details: source repeats the baby's-name fields (sic) + number of certificates.
- Preview: Certificate Details (Qaid, Gender, Date of birth); number; Add ons.

### 7 Authenticated Copy of Death / 8 Replacement of a Death Certificate (sic "loginDeath")
- Application Details: "Details from the certificate": Deceased Name (EN) (value shows a Qaid,
  sic); Deceased Name (AR) عمر; Gender Male; Qaid D/AJ/000009/2024; Date of Death 30/10/2024
  12:00:00 AM; Place Of death Medical Institute (Hospital); Select number of certificates (7:
  values 01 / 01, hint "AED 50 Per certificate").
- Preview: copies service 4's Preview (birth modification rows, sic).

### 9 Modification of Death Certificate Details (source frame names say Birth, sic)
- Application Details: "Details from the certificate" with Modify: Deceased name (AR) عمر /
  حمدان; Deceased name (EN) Umer; Deceased date of birth 11/25/1989 12:00:00 AM; Deceased religion
  Muslim; Deceased nationality (garbled sample); Deceased emirates Ajman; Deceased date of death
  10/30/2024 12:00:00 AM; Deceased gender Male; Deceased marital status Single; Attachments (Valid
  Emirates ID for the applicant *, Other 1, Other 2; standard hint + dropzone); Select number of
  certificates. Preview copies service 4's (sic).
