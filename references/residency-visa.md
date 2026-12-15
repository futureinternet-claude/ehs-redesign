# Examination Of Medical Fitness For Residency Visa (E-Services)

Source: old E-Services Figma cP8rILvFGaM9KcweMigR9G, page 0:1. Captured 2026-12-15.
Flow: info-1 421:19817 -> review-2 421:8235 -> card details-5 421:24466 -> paid 421:27519
-> success 571:15877 (receipt and success content: e-services-payment.md).
421:16482 (payment method: "Select the required payment method", Card / Bank transfer) and
421:21378 (fee table only) are partial frames; 421:24466 is the full payment step.
Old rail: Application details / Review Application (+ hidden 4-step: Request information,
Payment method, Confirmation, Payment). Lifecycle order there: Submitted, Paid, Under review,
Completed. Help box = lorem (not copied).

## Step 1: Application (421:19817)
- Info box (top): "Please provide the applicant's details when filling out the application.
  Your information is obtained, and should be updated from / ICP / DNRD, should you require to
  update it." / "Please ensure you bring the following original documents to our center"
  bullets: Passport, Emirates ID.
- "Application Details": Residency visa application type (Select type); Where was the residency
  visa application submitted? (Select Emirate).
- "Retrieve Applicant Details": helper text = first paragraph of the info box (repeated);
  Emirates ID \ Unified number * (784 - 1996 - 1234567 - 8); Date of birth (Select date, calendar);
  Gender (Select gender); button "Verify applicant".
- "Additional Information": Email * (Enter your email); Preferred centers * (Select preferred
  centers); Preferred area for screening * (Select preferred area for screening); Alternative
  sponsor contact number * (Enter alternative sponsor contact number); Mobile Number * (+971 |
  50 1234567); Profile Picture * "This can be in either JPG, PNG or PDF format. Maximum file size
  is 10MB", drop area "Drag files here or choose from folder".
- Button: Proceed.

## Step 2: Review (421:8235)
- "Review Application" rows: Application type: Renew Residency Visa; Gender: Female; Date of
  Birth: 19/12/1996; Profession: Project Manager; Email: Abdulrahman@hotmail.com; Mobile Number:
  +971 50 1234567; Alternative sponsor contact number: Patient portal [sic]; Residence \ Visa
  Issued place: Dubai; Preferred area for screening: Dubai; Preferred center: Al Nahda; Profile
  Picture: Picture.jpg (link).
- "Fee Details" table: Description | Amount | Tax amount (AED) | Quantity | Total with tax
  amount; EHS service | 5 AED | 0.00 AED | 1 | 5 AED; Total | 5 AED | 0.00 AED | | 5 AED.
- "Bank fees" table: Description | Amount | Tax amount (AED) | Total with tax amount;
  Request fees | 0.03 AED | 0.00 AED | 0.03 AED; Total | 5 AED [sic] | 0.00 AED | 0.03 AED.
- Grey box: Smart Cube Health Fitness Application AED 5.00; Health Fitness AED 250.00; Fitness
  Application entered by individuals or companies 1.
- Green box: "A transaction of total amount AED 265.00 Excluding bank service charges will be
  initiated on your confirmation" 265.00 AED.
- Checkbox: "I agree to all payment terms provided by the Emirates Health Services".
- Buttons: Back, Proceed to payment.
- Sample data inconsistencies: fee tables total 5.03 AED but the boxes say 265.00 AED; bank fees
  Total row shows "5 AED" amount; Alternative sponsor contact number = "Patient portal".

## Step 3: Payment (421:24466)
- "Payment Method": "Select the required payment method"; Card / Google pay.
- "Card Details": Cardholder name (Enter card holder name); Card Number (xxxx xxxx xxxx xxxx);
  Preferred area for screening * ; Preferred centers * ; Month (Select); Year (Select); CVV
  (Enter CVV). Buttons: Back, Pay now.
