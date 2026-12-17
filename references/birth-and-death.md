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
