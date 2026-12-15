# Pre-University Fitness Screening: old design content (UAE DS 3.0)

Source: Figma `cP8rILvFGaM9KcweMigR9G`, page `Page 1` 0:1. Captured 2026-12-15.
Frames: step 1 1000:7558 (empty form), step 3 1004:7903 (same form, filled), step 2 1003:9567
(review), step 4 1010:8514 (payment), paid 1010:8886 (rail only). Same portal frame as the
other services (welcome bar, Help box with Lorem ipsum, 2-step rail + 0/25/75/100% tracker).

## Step 1: Application details (1000:7558)
- Breadcrumb: Home > Services > Pre-University Fitness Screening. H1 "Pre-University Fitness Screening".
- Info: "All fields with sign (*) are mandatory." / "Fasting is not required for the lab tests,
  and having a guardian present is recommended."
- **Medical History**
  - Requesting For? * (select, value "Me")
  - If yes, please select at least one (select, "Select"; review value "Anemia")
  - Do you have a surgical history? * (select, Yes)
  - Do you use any assistive or prosthetic medical devices? * (select, yes)
  - Do you take medication on regular basis? * (select, Yes)
- **Allergies**
  - Do you have any allergies? * / Are you allergic to any food? * / Are you allergic to any
    medicine? * / Do you have insect allergy? * / Do you have any other allergies? *
    (all selects; Yes / No values)
- **Appointment Details**
  - Emirate * (Ajman), Medical Facility * (Al Hamedia Health Center), Date * ("Select date",
    calendar icon)
- Did you take all required vaccines * (select, Yes)
- Pledge checkbox (grey box): "I pledge that all previous data in the medical examination form
  are correct and complete to the best of my knowledge and that I have not concealed any facts,
  and that I bear responsibility for the consequences of providing any false data, and that I
  agree to the Emirates Health Services Corporation sharing my health information, my health
  condition, and my physical fitness certificate with educational institutions."
  Followed in the same text box by a designer note (not UI copy): "Higher/Universities/Colleges
  Single Select The patient must agree/select this option to proceed to the next step."
- Button: Proceed.

## Step 2: Review Application (1003:9567)
- Breadcrumb [sic] "Apply for Health Card".
- Medical History (Text / Description table): Surgical history Yes; Surgical/ medical history
  Anemia; Medication on regular basis Yes; Using an assistive medical device Yes.
- Allergies: Allergies yes; Allergic to food Yes; Allergic to insects No; Allergic to any
  medicine Yes; Other allergies None.
- Appointment Details: Emirate Ajman; [label sic "Allergic to food"] Al Hamedia Health Center;
  Date 12 May 2024.
- Fee Details: EHS service 5 AED / 0.00 AED / (qty) / 5 AED; Total.
- Bank fees: Request fees 0.03 AED / 0.03 AED.
- Grey box: Smart Cube Health Fitness Application AED 5.00; Health Fitness AED 250.00;
  Fitness Application entered by individuals or companies; MOHAP fees AED 10.
- Green box: "A transaction of total amount AED 265.00 Excluding bank service charges will be
  initiated on your confirmation" 265.00 AED.
- Checkbox "I agree to all payment terms provided by the Emirates Health Services".
- Back / Proceed to payment.

## Step 4: Payment (1010:8514)
Same as Residency: Payment Method, "Select the required payment method", Card / Google pay,
Card Details (Cardholder name, Card Number, Preferred area for screening *, Preferred centers *,
Month, Year), with placeholder helper texts copied from a template ("Get notified when ...").

## Paid (1010:8886)
Rail only, no content: use the approved receipt pattern.

## Source issues to flag
- Review label "Allergic to food" for the medical facility; breadcrumb "Apply for Health Card".
- Total AED 265.00 vs grey box items (5 + 250 + 10 MOHAP) and fee tables (5.03).
- Designer note inside the pledge text.
