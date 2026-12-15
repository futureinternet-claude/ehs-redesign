# HCR Health Card Service: old design content (UAE DS 3.0)

Source: Figma `cP8rILvFGaM9KcweMigR9G`, page `Page 1` 0:1. Captured 2026-12-15.
Title / breadcrumb on every frame: "Apply for Health Card" (Home > Services > Apply for Health Card).
Left rail (3 steps): 1 Application details, 2 Upload Attachments, 3 Review Application; Payment
follows as its own screen. Tracker 0% Submitted / 25% Paid / 75% Under review / 100% Completed.
Help box = Lorem ipsum (Title A/B/C).

Frames: UAE Citizen 665:4171 (1), 665:8921 (2), 665:3571 (3), 665:4672 (4 payment), paid 665:5084.
GCC 665:13672, 665:14206, 665:12985, 665:18604, paid 665:18976.
Expatriate 666:20359 (1), 666:19672 (review), 666:21417 (payment), paid 666:21789 (no attachments step).
People of Determination 668:29393, 712:10535, 725:13498, 668:29878, paid 668:30250.

Client list (e-services-client-requirements.md): "HCR card for category" cards: People of
Determination Health Card, GCC National, UAE National, Expatriate; code 80246002; Lorem
description; Apply. No frame for this in the old file.

## UAE Citizen, step 1 Application details (665:4171)
- Info: "Your information is obtained, and should be updated from UAE Pass/ICP, should you require to update it."
- Request type (select, "UAE Citizen health card") | Applying for (select, "I am the applicant");
  Application type (select, "New").
- **Express Health Card**: "Dear Abdulrahman Mohammed, if you are a husband of UAE citizen, now
  you canapply [sic] for express health card by just providing Emirates ID no. of your wife."
  Emirates ID \ Unified number * ("784 - 1996 - 1234567 - 8"); button Verify.
- **Identification Document**: Identification document (select) | Date of birth * (date);
  Emirates ID \ Unified number * | Gender (select); button "Get details".
- **Application Details**: Full name in English * | Full name in Arabic*; Date of birth * |
  Nationality *; Mobile Number * (+971 | 50 1234567) | Email*.
- **UAE Citizen Details**: Relationship * (select) | UAE Citizen Name* (input).
- Button: "Proceed to payment" [source; it leads to Upload Attachments].

## UAE Citizen, step 2 Upload Attachments (665:8921)
"Attachments"; each = label, hint "This can be in either JPG, PNG or PDF format. / Maximum file
size is 10MB", dropzone "Drag files here or choose from folder" (error text "Show an error message here"):
Valid Emirates ID for the applicant *; Family book " Khulasat AL Qaid" UAE National Relative *;
Residence permit for applicant *; Valid passport for applicant *; The birth certificates or
marriage continuity certificate the does not exceed 6 months, if more than 1 year has passed
since the marriage contract *; Valid passport UAE National relative *; Valid Emirates ID UAE
National relative *; Other 1; Other 2; Marriage certificate. Back / Proceed to payment.

## UAE Citizen, step 3 Review Application (665:3571)
- Rows: Applicant name Abdulrahman Mohammed; Date of Birth 19/12/1996; Mobile Number +971 50
  1234567; Email Abdulrahman@hotmail.com; Nationality Kuwait; Request type UAE Citizen health
  card; Application type New.
- EIDA Details: Emirates ID Number 784-1996-1234567-8; Emirates ID expiry date 30/12/2026.
- "EIDA Details" [sic, = attachments]: the 7 required documents, each "File A.pdf".
- Fee Details, Bank fees, grey box (Smart Cube 5.00, Health Fitness 250.00, Fitness Application
  ... 1, MOHAP fees AED 10), green total 265.00 AED; terms checkbox; Back / Proceed to payment.

## Step 4 Payment (all types): as Residency (Card / Google pay, card fields, Pay now).

## GCC Citizen (differences from UAE Citizen)
- Step 1: Request type "GCC Citizen health card"; no Express Health Card; adds **Visa Details**
  (Visa type, e.g. "Visitor visa"; Passport number *; Passport expiry date *); "Full name in Arabic *";
  **GCC Details** instead of UAE Citizen Details: GCC citizen name *, GCC passport *
  ("Enter your gcc passport"), GCC nationality * ("Select gcc nationality"); button Proceed.
- Step 2 attachments: identical to UAE Citizen (looks copied; confirm with the client).
- Step 3 review: as UAE Citizen; attachments group titled "Attachments".

## Expatriate (differences)
- Step 1: Request type "Expatriate health card"; no Express card, no Identification Document,
  no Citizen details; adds Visa Details; buttons Back / Proceed.
- No attachments step: step 2 is the review (no attachments group), then payment.

## People of Determination (differences)
- Step 1: as Expatriate (Visa Details, no Identification Document); "People of determination
  health card"; Back / Proceed.
- Step 2 attachments: Valid Emirates ID for the applicant *; Valid passport for applicant *;
  Medical report from government medical facility issued no less than 3 months *; Visa entry or
  residence permit *; Other 1; Other 2.
- Step 3 review: Visa Details (Visa type Resident; Passport number 12345678; Passport expiry
  date) instead of EIDA Details; Attachments (Valid Emirates ID, Valid passport, Medical report
  from government medical facility, Visa entry or residence permit, Other 1, Other 2).

## Source issues to flag
- Step 1 button "Proceed to payment" leads to attachments; GCC attachments copy UAE's family
  documents; "canapply"; second "EIDA Details" title on the attachments group; fee block copied
  from the fitness services (Health Fitness 250, MOHAP fees) on a health card.
