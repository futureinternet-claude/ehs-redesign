# EHS page decisions

Read only the section for the page you are working on. Add a section per page once the
user approves its decisions.

## Home
- Header and Footer: place the library Aegov-Header / Aegov-Footer instances as-is, do
  not customise or rebuild them (instances can't take extra children; footer holds 3
  columns / 5 socials only). Focus all effort and 100% of the content on the BODY.
- Services: every card shows "Start Service".
- "Alnahwa Helth Center" corrected to "Alnahwa Health Center"; truncated titles use full
  text.
- Voice input dropped; carousels get simple dots (Slick.js); logo strip is a carousel
  with dots.
- Hero: slide 1 only in the design, other slides listed in the outline. This exception is
  Home-only; no other page may drop content. (Mapping: hero slider = image banner +
  Aegov-Pagination-Compact + Aegov-Button; aegov-header-banner not used.)
- Reusing a section's layout for new content: change the card text, counter, disclaimer
  and icons together; no leftover text or icons from the old content.
- Latest Initiatives: image-led cards in 4 columns (`Pattern / Initiative image card`).
  Home v2 (user's redesign, then prototype built and approved 2026-11-23, taglines
  approved): one large
  slide (photo left; badge, title, description, Know More right) as the interactive
  `Pattern / Initiative slider` 218:5739 (instance 218:5758; old heading row 133:14341 and
  slide 195:6464 hidden). 4 live initiatives with live descriptions; photos from the
  "Initiative cards" frame (Tameni keeps the user's photo). Badge taglines are new copy
  for approval: Keeping Families Informed (user's), Empowering Young Talent, Building
  Future Nurses, Digital Health Services.
- Prevention check-ups (new section, not on the live site), placed after Latest
  Initiatives: stacked deck, state 1 of 4 shown (card 1 on top, two plain cards behind).
  Content comes from the user's brief. Open: clinical sign-off on ages and intervals, CTA
  link target, Arabic copy, card 4 meta text ("Ask your doctor").
- Open Data (2026-11-23): reuses the Prevention section layout (left column + gradient
  panel with `Pattern / Deck card`) and replaces its content on Home. Source:
  https://www.ehs.gov.ae/en/open-data (intro + 16 "Read more" links, no card descriptions
  on the live page). Option A (live text only) was chosen, then the user built the left
  column with the Option B copy, which stands as built (user's own edit):
  - Left: eyebrow "Open Data"; H2 "Open Data For Everyone" (new copy); lede = live intro
    verbatim; rows: Reports and statistics / Real time data / Propose Display or Request
    Data (bold labels and the "Can't find what you need? Ask for it." line are new copy);
    CTA "Explore Open Data" (new label) -> /en/open-data.
  - Deck: 6 datasets (Real Time Data - Outpatient Appointments, Numbers & Statistics,
    Geospatial Data - Hospitals, Open Data Charts, EHS Budget, EHS Research), order as
    listed but Numbers & Statistics on top (1 / 6). Approved card content (title / sub-line
    / badge / meta):
    1. Numbers & Statistics / Search by Category, SDGs and Date range / Statistics /
       Downloadable reports
    2. Real Time Data - Outpatient Appointments / Total appointments by citizenship / Real
       time / By facility, emirate and age group
    3. Geospatial Data - Hospitals / Hospitals on the map, with directions / Map /
       Outpatient and Inpatient Occupancy 2021 (live typo "InpatientOccupancy" fixed)
    4. Open Data Charts / Choose a topic to view the charts. / Charts / 2023, 2024, 2025
    5. EHS Budget / Budget Allocation, Revenues and Expenses / Finance / Budget 2022 to 2024
    6. EHS Research / Research Publications, Data Driven Reports and more / Research /
       4 resources
    Disclaimer: "Use of this data is subject to the Open Data Usage Policy." (links to the
    policy page). Each card links to its dataset page.
  - Approved 2026-11-23 on `Check Ups (v2 open data)` 189:5075. Later the same day
    (approved): left-column icons ChartBar / Pulse / ChatCircleText; deck
    replaced by the interactive `Pattern / Open Data deck` 209:5464 (instance 209:5489;
    old stage 189:5097 and controls 189:5101 hidden). Card icons: ChartBar, Pulse,
    MapPin, ChartPie, Coins, BookOpen (Fill weight); tones camel, aegreen, seablue,
    primary, camel, aegreen. Arrows disabled at 1/6 and 6/6 (no loop).
  - Placed in Home v2 as `Open Data (v2 deck)` 210:4734 (Home v2 padding); the
    Prevention `Check Ups` 162:19409 hidden, not deleted (answers the open question:
    Prevention is off Home v2 for now).
  - Open: whether the Prevention section stays anywhere on Home; client approval of the
    new copy.
- Services (2026-11-23, approved on `Services (v2 panel)` 193:5102, standalone frame).
  Placed in `EHS / Home / Desktop / EN (v2)` 125:8571 as `Services (v2 panel)` 197:5346
  (user's instruction to edit Home v2 directly); old `Services` 127:12902 hidden, not
  deleted. Home sample 162:16950 not changed. Pattern
  `services-panel-with-side-actions`, variant B (user's refs):
  - Heading "Services" (live) + "Search a service" field (copied from Services Directory).
  - "Most Used" badge + row of 4 `Card Pattern` Service cards (live Most Used items 1-4;
    the 5th, Submit Medical Complaints, via View all).
  - Category tabs: the 5 live categories only (All Services, Most Used, My Favourites
    dropped from this row); Health, prevention and periodic Screening selected.
  - Category panel = Aegov-Card lg: category name as title, no lede (none live), 4
    full-width rows in live tab order (no overlap with Most Used): title, 2-line excerpt,
    meta (duration live; fee and audience shortened = [new wording], approved), Start
    Service on the right; "View all Services" in the footer.
  - "Track your application" replaced by "Find a doctor" (gradient panel): Facility and
    Specialty selects + Search -> /en/services/doctors (380 doctors, no booking on the
    live page). "Need help?" Aegov-Card with live channels (Toll free call 8008877,
    Working Time 7:30 AM-3:30 PM, info@ehs.gov.ae, Tawasul 171) + Contact Us. No live chat.
  - Open: search field still shows the mic icon (copied as approved on the directory);
    client approval of the [new] copy.
  - Later the same day (user's redesign): category panel and Need help are plain boxes,
    not Aegov-Card (`Container / Category panel` 195:6024, `Container / Need help`
    198:5577, aegreen/700); rows are `Pattern / Service row` 198:5480 instances; Find a
    doctor is solid primary/600 with white text.
  - Working category tabs (2026-11-24, built, APPROVED by the user 2026-11-24; edited in Home v2
    directly): the category panel is now an instance of the interactive
    `Pattern / Service category tabs` 273:9582 (starts on Health prevention); the old
    panel is kept, hidden, "(old)". Click any tab = that category, Dissolve 200 ms.
    Rows per tab = the first services of that category in the live Services menu
    (Customer service: first 4 of 5 in the directory, the menu lists none). 9 services
    captured from their live pages into references/home-services-tabs.md; descriptions
    verbatim (live typos kept); duration / fee / audience shortened = [new wording]
    (layer names say so). New: "View All ( n )" link under each panel (live menu
    wording and counts; Customer service count 5 from the directory list). Icons:
    Stethoscope, FirstAid, FileText, Headset (UAE DLS icons, Weight=Regular). The tab
    row is wider than the panel (as before); it now scrolls sideways in the prototype so
    the 5th tab can be reached.
- Services Most Used cards (2026-11-23): a duration / fee / audience row was tried and
  REMOVED at the user's request (did not fit). Cards in Home v2 197:5346 now hug content
  at an equal height of 196 (was a fixed 214). Live values found, for later use:
  Pre- Employment Medical Examination 24 hours, 266 AED, applicants above 18;
  Pre-University Fitness Screening 3 working days, 250 AED, students planning to join a
  university.
- Our Updates (2026-11-23, approved): `Our Updates (v2 news)` 201:5499 in
  Home v2, old 162:19468 hidden. Pattern `news-carousel-image-cards` (user's ref).
  Eyebrow "Media Center" (live menu name, uppercase via text case), H2 "Our Updates"
  (live), no lede; "View all" outline button + arrows on the right; live tabs News /
  Events / E-Consultations kept; 4 live news as `Card Pattern` = News card v2 (3 full + a
  peek). Live dates corrected (03 Nov, 21 Oct, 16 Oct, 05 Oct 2026). Old News card
  variant kept for Home v1 and the 1920 Sample.
  - Open: 4th card image (Global Patient Safety Award 2026) not captured, grey
    placeholder.
  - Prototype (approved 2026-11-23): tabs + cards replaced by the interactive
    `Pattern / Our Updates carousel` 213:5856 (instance 213:5879); old tabs, card row and
    heading arrows hidden. Arrows moved to the tabs row (a click can only change its own
    component). Events tab: 4 live events (photos not captured, placeholders);
    E-Consultations tab: 5 live items on the new E-Consultation card (status badge
    Current = aegreen, Planned = neutral; "Closing/Opening dd/mm/yyyy").
- Facility cards (2026-11-24, built, APPROVED by the user 2026-11-24): the user asked for cards like the
  live site (reference screenshot) with icons and View Details + Get Directions on each,
  keeping the emirate tabs and Centres near me. `Pattern / Facility card finder` 310:13535,
  instance 311:8946 inside `Health Care Facilities` 304:17699 of Home frame 304:17505
  (name is a blank space; the user removed frame 288:11107 and the map finder from this
  section). Cards = Card Pattern Facility card (Aegov-Card), icons FirstAid / Clock / MapPin
  (DLS icons) in primary/600, "Get Directions" [new wording], equal heights per row.
  "Alnahwa Health Center" keeps the corrected spelling (live: "Helth").
- Facility finder (2026-11-24, built, APPROVED by the user 2026-11-24; edited in Home v2 288:11107, the
  newer of the two frames named `EHS / Home / Desktop / EN (v2)`; 195:7264 untouched):
  section `Health Care Facilities (v3 finder)` 292:13104 with `Pattern / Facility finder`
  292:11920 (instance 292:13122). The map version (288:11325) and the hours list version
  (288:11339) are hidden, not deleted.
  - Emirate tabs: All + the 6 live emirates; each tab shows the live first 4 centres of
    that emirate (live order) and the first centre in the details card. No counts: the
    live site shows 12 per page and no totals.
  - "Centres near me" [new wording] button + Aegov-Callout states: Asking (info, "Allow
    location access to see the health care centres nearest to you." Turn on location /
    Not now), Found (success, "Showing the health care centres nearest to your
    location."), Off (warning, "Location access is off. Turn it on in your browser
    settings, or choose an emirate above."). All callout texts [new wording].
  - Found uses the Dubai list with [sample distance] values (2.1 / 4.8 / 6.3 / 9.5 km) and a
    "You are here" marker; real distances come from geolocation in the build.
  - Map base is still the single placeholder map; the pin does not move per emirate. In
    the build the map recentres on the emirate or the user's location.
  - Library additions used: Aegov-Callout 7a95c212d68ec3b15ed6f48d4c07d0a7a5362793,
    Crosshair (DLS icons, Weight=Regular) e22ea51734a517c0edf329c2e24f0e0b950f8cea.
- Health Care Facilities (2026-11-23, approved): `Health Care Facilities
  (v2 hours)` 206:4625 in Home v2, old selector + map section 150:14714 hidden. Pattern
  `facility-finder-hours-timeline` (user's ref). H2 + View All; emirate tabs "All" [new
  label] + the 6 live emirates (no Abu Dhabi on the live filter); `Container / Facilities
  panel` (white, radius-2xl, same shadow as the Services category panel) with 4
  `Pattern / Facility hours row` instances: live name, type · location, full live hours
  text, hours bar = main weekday range (Almadar 08-18, Alshrooq 07:30-22, Alnahwa 08-13,
  Abu Mousa 08-14), Directions (live map link on each detail page) + View Details.
  - Not shown (no real-time data): "open right now" line, Open now badge, now marker,
    "x of y shown". Map and `Pattern / Facility details card` no longer used on Home v2.
  - Aegov-Range was planned for the bar but its fill cannot be positioned per instance;
    replaced by a token-bound track (tell the user if a library fix is wanted).
- Health Care Facilities: selectable list on the left (name and location), map on the
  right with the details card inside it (type, full hours, location, Directions and Call
  buttons, View Details). Open: captured map image, each centre's coordinates, phone
  numbers and map links (not on the live cards).
- Facility Type is shown as label + Aegov-Badge so the live text is preserved.
- Details-on-map card is fixed at the bottom-left of the map (not anchored to the pin);
  the left selector shows only name + location; actions live in the details card.

## Header mega menus (all nav items except Home and AI)
- Live menu content: `references/main-navigation.md` (2026-11-23).
- Pilot built 2026-11-23 (awaiting feedback): `Pattern / Mega menu` 221:5771, Services
  only, on Home v2. The library has no mega menu (Aegov-Dropdown-Panel is a single list),
  so the panel is a custom container styled like it. The Aegov-Header is untouched; the
  menu is an overlay instance with hover areas.
- Services panel: "Service categories" [new heading] with the 5 live categories, Phosphor
  icon tiles, one-line descriptions [new copy] and live "View All ( n )" links; side
  column "Other services" and "Related links" [new headings] with live links; feature
  card "Doctors" (live label) + [new] line "Find EHS doctors by facility and specialty."
- User feedback: not full width. Panel hugs its content (left column 520, side column
  360, about 882 wide), start-aligned under its nav item; the open state's hover area is
  trimmed to the panel so leaving the panel closes it. Apply to every menu.
- All 6 menus built and approved 2026-11-23 (new copy approved), live links only,
  groupings as planned. New copy: eyebrows (Take part, Data sets, About EHS, Health
  topics), group titles (Real Time Data, Who we are, Strategies, Quality and policies),
  side headings (Contact and policies, Policies and plans, More about EHS, More topics),
  every one-line description, and feature cards (Contact the Director General, Bayanat.ae,
  Careers, Blood Donation). Open Data descriptions reuse the approved deck sub-lines.
  Media Center has no side column (3 links). Awareness Center panel is shifted left to
  stay inside the page.

## Services Directory
- Filter sidebar: Type, Gender, Age Group and Health Condition groups each use an
  Aegov-Label for the heading; options are Aegov-Checkbox instances; Age Group and Health
  Condition use Aegov-Select.
- Service cards use Card Pattern (Property 1 = Service card). The last 4 cards (General
  Dentistry, Inpatient Services, Issue of a Birth Certificate, Issue of a Health Card)
  still need their real text.
- v2 (2026-11-23, built, awaiting approval): `EHS / Services Directory / Desktop / EN
  (v2)` 214:5529, a copy of V1 72:3605 (V1 untouched).
  - Banner: `sub-page-banner` Layout=Search (new variant): left-aligned breadcrumb Home /
    Services / Services Directory, H1, no subtitle (none live), "Search a service" field;
    the toolbar search is hidden.
  - 8 live category tabs (All Services selected; the row is wider than the page, as live).
  - `Container / Filter panel` (white box, 336 wide, same shadow as the Home panels):
    approved filter groups + "Clear all" [new label]; Age Group heading fixed to the live
    "Age Group" (V1 read "Age Group Label").
  - List view active; `Container / Results panel` with the 12 live page-1 services as
    `Pattern / Service row`: live durations; fee and audience shortened = [new wording]
    for approval (Fee by case level, From 250 AED, Free for UAE locals with a health card,
    Free with a valid health card, Case by case, 65 AED, From 20 AED; Investors and
    businesses, Residents 18 and above, Parents of newborns, ...). Card grid kept, hidden.
  - Pagination: live 1-4, page 1 current, Previous disabled.
  - Not changed (from V1): header, feedback panel, footer (footer still shows sample
    text such as "Entity name" and info@entity.gov.ae).
- v3 (2026-11-23, built, awaiting approval): `EHS / Services Directory / Desktop / EN
  (v3 top filters)` 228:6126, a copy of v2 (v2 untouched). The user chose banner option 3
  and layout option A (top filter bar, no sidebar, full-width results).
  - Banner: `sub-page-banner` Layout=Centered Search: centred breadcrumb Home / Services /
    Services Directory, H1, no subtitle (none live, layer hidden), "Search a service",
    "Most used:" + 3 live Most used services as Aegov-Checkbox-Pill (Issue of a Health
    Card, Communicable disease service, Issue of a Birth Certificate), aurora background.
  - `Container / Filter bar` 228:7171 (aeblack/50 fill, aeblack/200 stroke, radius-2xl,
    padding spacing-4 / spacing-6): Type, Gender, Age Group, Health Condition, each an
    Aegov-Label + Aegov-Select (Type and Gender show "All" = [new] placeholder; Age Group
    "I am a" and Health Condition "I am feeling" live), "Clear all" [new], list/grid
    toggle on the right (grid active, as live). Old sidebar and toolbar hidden.
  - Results: 12 live page-1 services as `Card Pattern` Service card in a 3 x 4 grid at
    full width, titles and descriptions truncated at 2 lines; list panel and old grid
    hidden. Pagination unchanged.
  - States frame `EHS / Services Directory / Filter bar states (v3)` 230:5726: Type
    dropdown open (`Container / Filter dropdown (Type)` 230:5789, white, aeblack/200
    stroke, radius-xl, shadow-xl, 9 live Aegov-Checkbox, Patient checked) and the
    active-filter pills row (Aegov-Checkbox-Pill Checked + Clear all).
  - Card details: a duration / fee / audience `meta` row was tried on the v3 cards and
    REMOVED the same day at the user's request (it did not fit the card). Cards show
    title, 2-line description and Start Service only; cards in a row share the tallest
    card's height. Details stay in the list view (Service rows).
  - Open: filter bar and dropdown not yet saved as `Pattern / ...` (after approval);
    selects are single-select components shown for multi-select Type/Gender (no
    multi-select in the library); search still shows the mic icon.

- v4 (2026-11-23, built, APPROVED by the user 2026-11-24): `EHS / Services Directory / Desktop / EN
  (v4 side filter)` 237:5850, a copy of v3 (v3 untouched). The user preferred a side
  filter over the v3 top bar (felt crowded) and chose the collapsible option.
  - Banner and category tabs as v3 (tabs show Style=simple, as found in v3).
  - `Container / Filter panel (collapsible)` 237:6778 (same box as v2's filter panel):
    "Filter" heading + Clear all [new], then 4 groups separated by an aeblack/200 top
    border. Each group header is a library Aegov-Accordion-Item (Heading = live group
    name, Divider off, content text hidden); the options sit under it because the item's
    content is text only. Type expanded: first 5 live options + "Show all (9)" [new
    label] (the other 4 are hidden in this default state, not dropped). Gender, Age Group
    and Health Condition collapsed (their checkboxes / selects are kept, hidden).
    Long labels wrap.
  - Results: list view active, the 12 live Service rows with duration / fee / audience
    (as v2); the v3 card grid and top filter bar are hidden. Pagination unchanged.
  - Prototype (2026-11-23, user's OK): the 4 groups are now instances of the interactive
    `Pattern / Filter group / ...` sets (Type starts Expanded, others Collapsed); click a
    header to open/close, "Show all (9)" opens all 9 Type options. Static groups kept,
    hidden. Flow starting point "Services Directory v4 (side filter)" added on the page.
  - Open: a selected-state frame (counts in headers, chips) not built; no "Show less".
  - List/grid toggle (2026-11-24, APPROVED by the user, edited in v4 directly): toolbar + results now
    one instance of the new interactive `Pattern / Service results` 264:9016 (starts in
    List). Click Grid = the same 12 live services as Card Pattern Service cards, 3 per
    row (title, 2-line description, Start Service, as approved in v3); click List =
    back to the Service rows. Dissolve 200 ms; page height follows the view; pagination
    unchanged below. Old toolbar and results panel kept, hidden, named "(old)"; the v3
    grid stays hidden. Not included: the toggle does not change count or pagination.

## Service detail template
- Template for all service detail pages. Layout: NEW (not the 3.0 layout).
- No sub-page banner on this template. Breadcrumb, title and actions sit at the top of
  the body.
- Key facts (duration, service type, sub service type, target audience) go in an
  Aegov-Bento-Grid; this changes the order from the live page and is approved.
- Service Process uses Aegov-Timeline (vertical); FAQ uses Aegov-Accordion.
- Not designed (listed in the outline as "not designed"): chat launcher, sign-language
  launcher, survey / customer pulse widget.
- Typos in source text stay as live text until the user approves fixes (list in the
  outline).
- v3 redesign (2026-11-23, built, awaiting approval): `EHS / Service Detail / Desktop / EN
  (v3 summary card)` 245:6771, a copy of 93:3580 (untouched). New layout, live content
  of Child Health and Vaccinations only. Inspiration: the user's "appointment card"
  screenshot (eyebrow pill, status badge, title, date tile, dark panel), mapped to live
  content; floating elements left out.
  - Hero: aurora background (same glow as the banner), breadcrumb, badges Social /
    Variation (the leftover "Governmental facilities: Free" badge, not live for this
    service, is hidden), H1, intro, actions row under the intro (Start Service first, then
    share / print / download).
  - `Container / Service summary card` (white, aeblack/200 stroke, radius-2xl,
    shadow-xl, 600 wide): Service channels label + 4 badges; Target audience label +
    aegreen badge with the live fee; audience as title; Service Limitations line;
    `Container / Duration row` (tile "30 / mins", "Service completion duration", live
    timings line); `Container / Process preview` (primary/700, 4 numbered dots, first
    step text, "4 steps" = [new]).
  - Body: `Container / On this page` (vertical Aegov-Tab, Style=simple, 6 live section
    names; sticky in build) + main column: Service Process as 4 `Container / Step card`
    (aeblack/50, radius-2xl, equal height); `Container / Before you go panel`
    (aeblack/50) with Conditions & Requirements (CheckCircle icons) and a white
    `Container / Required Documents` box (FileText icons); Service locations with 6
    emirate pill tabs and `Container / Location chip` (MapPin) for all 54 live centres
    (Dubai shown, other emirates hidden per tab), timings line + Health Care Facilities
    link; FAQ's (5 live Aegov-Accordion-Items, first open) beside `Container / Help panel`
    (primary/600, EnvelopeSimple, live heading, "Click here to email us" button);
    Related Services moved in unchanged. Old key facts and columns hidden.
  - Declutter pass (user: "too much text in one area"): the summary card keeps only
    Target audience + title, the duration tile with the fee badge, and the Process
    preview dots ("4 steps"). Moved out, nothing dropped: Service channels = one Body SM
    line under the hero actions; Service Limitations = first row of Conditions &
    Requirements; the timings sentence stays under Service locations (hidden in the
    card); step 1 text hidden in the dark panel. FAQs all start collapsed; main column
    gap spacing-16; Before you go panel padding spacing-12; On this page tabs Size=sm.
  - User's own cleanup (2026-11-23): Start Service + share/print/download moved into the
    summary card, Process preview removed, On this page = floating card on the right,
    content in one white panel, Conditions and Required Documents stacked, Help panel
    under the FAQs.
  - Service Process (user's request): horizontal library Aegov-Timeline 253:7502
    (Style=default, Size=lg), 4 steps with the full live step text as Label, Description
    off, every step Status=active (no fake progress), all connectors dashed, steps fill
    the width equally (280 each). Step cards row hidden, not deleted.
  - Rule from the user: Clip content OFF on every auto-layout frame I create.
  - Replaces two approved decisions for this version (key facts in a bento grid,
    vertical Aegov-Timeline) - to be confirmed by the user.
  - Open: the moved `section/Related Services` frame has an unbound white fill (from the
    original); prototype (tabs, accordion, nav) not wired; reference screenshot not yet
    saved to the inspiration library (after approval).

## About detail (content page) — Health Knowledge Management Strategy
- Built 2026-11-24, APPROVED by the user 2026-11-24 after their own edits in Figma
  (reviewed 2026-11-24): `EHS / About Detail / Desktop / EN (v1)` 259:7106.
  Outline: `references/health-knowledge-management-strategy.md`.
- The user's edits (the approved state; the original build notes follow):
  - Content runs the full 1488 width (content frame padding spacing-6 left/right,
    spacing-12 top/bottom, section gap spacing-16) instead of a centred 1200 column.
  - `Container / Mission panel` hidden (section / Mission 260:7572), so the live H2
    "Knowledge Management Mission: Sustainable institution memory with strong
    infrastructures" is not shown at the moment.
  - Introduction opens with `Image + Description Box` 262:9598: a photo (hands holding a
    brain, 684x460, radius 20 unbound) left and H2 "Introduction" + 2 paragraphs right,
    gap spacing-15, centred vertically. Then the "two types" lead and the 2 knowledge-type
    boxes below at full width.
  - Banner: Centered, no subtitle, 220 high.
- Original build layout: header (+ mega menu overlay), `sub-page-banner` Layout=Centered (breadcrumb Home
  / About us / page; H1; no subtitle), one centred 1200 column (no "On this page" list, the
  user's choice), sections in different layouts:
  - `Container / Mission panel` (primary/700, white text) with grey image placeholder
    (live knowledge.png not captured). Hidden by the user.
  - Introduction: 2 paragraphs + "two types" split into `Container / Knowledge type`
    boxes (Explicit / Tacit, icon tile, aeblack/50).
  - Strategic approach: lede + 3 `Container / Theme` boxes (01/02/03, title, definition,
    objectives with CheckCircle).
  - Policy statement: paragraphs, "International standards" [new copy] grid of 6
    `Container / Standard tile`, leadership commitments as numbered 2-column list,
    `Container / Closing note` (primary/50).
  - Feedback panel and footer cloned from Services Directory v2.
- Wording: the user asked to correct the live typos and grammar. Every corrected text
  layer is marked [corrected wording] for the client to check (e.g. "considered as" ->
  "is", "invest on" -> "invest in", "institution memory" -> "institutional memory",
  "Generation 04" -> "Generation 4", verb forms in the commitments list).
- Banner fix: all `sub-page-banner` variants were stuck at a fixed 120 height (after the
  set was made); restored to hug content (Centered 270, Search 334).

## E-Services (new template 11: step-by-step service forms)
- Source: the old design file `cP8rILvFGaM9KcweMigR9G` (inventory in
  references/e-services-old-inventory.md); same flows, rebuilt with DLS 4.0 components on
  page `E-Services` 453:8945. Client V4 requirements: references/e-services-client-requirements.md.
- 2026-12-15, user: Birth and Death System: no new role screens (Hospital User, PMD Admin);
  follow what the current E-Services design has.
- 2026-12-15, user: TDRA evidence work (research, personas, empathy maps, journeys,
  wireframes) is out of scope. Accessibility is covered by building on DLS 4.0 components
  (WCAG AA), checked in qa-check.
- 2026-12-15, user: E-Services in scope (7): 1 HCR Health Card (UAE Citizen, GCC Citizen,
  Expatriate, People of Determination); 2 Birth and Death Certification (Figma
  neVm0OujjtCLe5SE2gig2N, page All Services Design 2094:44); 3 Pre-Employment; 4 Pre-University
  Fitness; 5 Medical Fitness for Embassy; 6 Medical Complaint; 7 Examination Of Medical Fitness
  For Residency Visa. No missing-components sheet: library components are used directly; local
  components only for DLS gaps, built first (approved to build 2026-12-15).
- Gaps built 2026-12-15: Pattern / Status badge, Pattern / Data table row, Pattern / Data table
  (section Tables & status), Pattern / Congratulations banner. Step indicator = Aegov-Timeline
  (no local component). Data table sample rows copy the client HTML (incl. its "Table Head" /
  "Data name" placeholders); statuses shown = Approved, Under Process, Ready to Pay, Rejected.
- Open: the congratulations illustrations are placeholders (client SVGs too large to place via
  the API; drop CongratulationBoy.svg / CongratulationGirl.svg in by hand). TDRA audit report
  not received.

### Pre-Employment Fitness Screening (approved 2026-12-15)
- Source: option B, the current production screen (references/pre-employment.md); the old
  Figma form (source A) only for sample applicant values and the review layout. Real
  applicant data in the production image is not copied; Nationality left empty (user).
- Frames on E-Services 453:8945: Application 463:9380, Add Missing JobTitle (overlay)
  465:12691, Review Application 470:9600.
- Layout (user chose this over a 3-column v2 test, which was deleted): portal Aegov-Header
  (My Applications, Start a New Application), Container / Welcome bar (primary/600, avatar,
  name, Logout solid neutral-min), H1 + "Application status:" [new wording] + Pattern /
  Status badge (Not Completed); left rail 360 = vertical Aegov-Timeline form steps
  (Application details / Review Application / Payment, descriptions [new wording]:
  "Personal and occupational details", "Check your details before payment", "Pay the
  service fee") + Information (Aegov-Callout info, production text); main column = form.
- The New / Paid / Submitted / Completed lifecycle tracker is NOT on the form: those
  states live on the dashboard as Pattern / Status badge.
- Buttons: step 1 Cancel (link) + Reset (outline) | Save as Draft (outline) + Proceed
  (solid; production said "Pay And Submit", moved to the Review step). Review: Back |
  Pay And Submit. Prototype: Proceed -> Review, Back -> form, "+ Add Missing Job Title"
  (callout's own outline action) -> overlay; Cancel / Save / close -> close; Dissolve 200 ms.
- Modal: library Aegov-Modal backdrop with its dialog hidden + Container / Modal dialog
  (whitely/50, shadow-xl, radius-xl, spacing-6, 600 wide), because Aegov-Modal-Dialog's
  body is text only. Option for later: add a content slot to the library dialog.
- Centres list = Container / Centres list (Results panel style), all 7 rows shown, no
  scroll (clip off rule). Read-only personal fields = Aegov-Input State=Disabled.
- Open for the client: the 4 Occupational Details callouts (two contradict each other:
  "contact EHS" vs "Submit an occupation"); recommended keeping only the new one.
- Next: Payment step screens, shared with Residency Visa.

### Pre-Employment: Book Appointment, Review row, Payment (approved 2026-12-15)
- Source C (old file page 3157:5313): Book Appointment 3183:5276, Review 3157:5997, Payment
  3157:6388 (references/pre-employment.md).
- Book Appointment 479:10072 = copy of the form: "I declare my Pregnancy Status" radios after
  Nationality; "Schedule Appointment" replaces the centre list and walk-in note (Emirate +
  Facility selects, Resource Name, From / To as Aegov-Input with CalendarBlank end icon: DLS
  4.0 has no date picker; "Select Date & Time" in Container / Centres list style, time slots =
  Aegov-Checkbox-Pill sm, one Checked). The walk-in form 463:9380 stays.
- Review 470:9600: added "Examination Center" row (Al Baraha Smart Medical Examination Center
  for Residency). Open: whether the appointment flow needs its own Review rows (Facility,
  Resource, date and time).
- Payment 480:10765: steps 1-2 completed, 3 active; status badge Ready to Pay; Payment Method =
  Aegov-Radio rows (Card checked, Google Pay) with CreditCard / GoogleLogo icons in a
  Container / Review summary box; Card Details: Card Holder Name, Card Number, Month and Year
  (Aegov-Select), CVV; Back | Pay Now. Prototype: Review "Pay And Submit" -> Payment, Back ->
  Review. Pay Now has no target yet (no success screen in source).
- Left out, open for the client: "Preferred are [area] for screening" and "Preferred centers"
  inside Card Details (the centre or appointment is chosen on step 1).
- Fix: the left column of Review and Payment was fixed at 10 px high; now hugs.

### E-Services portal bar (approved 2026-12-15)
- Every E-Services page = full site header (Aegov-Header, set by the user) + `Pattern / Portal bar`
  485:13605 instead of the old two-row blue welcome bar (Welcome / name, My Favorites, My
  Profile, Notifications, Logout + Services, My applications, Switch user, Other).
- One row, primary/600 (user's choice over the proposed primary/50), spacing-3 top and bottom
  (81 high): left Services, My applications, Other (Aegov-Navbar-Item, submenu); right My
  Favorites and Notifications icon buttons (count badge "3" = sample), account trigger (avatar,
  Welcome, name). Account menu (Open state): Welcome / name, My Profile, Switch user, Logout.
  Switch user moved from the nav row into the account menu; all labels kept.
- Bar text and icons are whitely/50 overrides on library instances (no on-dark variant).
- Frames: Application 463:9380, Review 470:9600, Book Appointment 479:10072, Payment
  480:10765 (overlay 465:12691 has no page bar). Old Container / Welcome bar kept hidden in each
  frame; page frames have itemReverseZIndex on so the open menu sits above the content.

### Payment receipt (approved 2026-12-15)
- Source: old Residency "paid" 421:27519 + "success" 571:15877 (references/e-services-payment.md).
- Frame Pre-Employment / Payment receipt 490:11609 (copy of Payment): all 3 steps completed;
  status badge Under Process (Pattern / Status badge has no "Submitted").
- Success shown inline as Aegov-Callout success ("Success" + the source sentence with the
  reference number) instead of the old modal: stays visible next to the receipt, no extra click.
- Payment details and Service details in Container / Review summary boxes; "Successful" =
  Aegov-Badge soft aegreen; Total amount and Amount paid bold; the old green fee box folded
  into the Service details rows (no new container).
- Buttons: Back to application (outline) | Receipt print (solid, Printer icon).
  Prototype: Payment "Pay Now" -> receipt; Back to application -> form 463:9380.
- Values are the old Residency sample (service description, 5.00 AED): box named
  "(sample values)"; replace with the real Pre-Employment fee and description when supplied.
- Meant as the shared payment result screen for all paid E-Services.

### Examination Of Medical Fitness For Residency Visa (approved 2026-12-15)
- Source: references/residency-visa.md (old frames 421:19817, 421:8235, 421:24466; receipt
  421:27519 / 571:15877). Second row on E-Services: Application 491:12151, Review 493:12781,
  Payment 493:13563, Payment receipt 493:14206. Same page frame as Pre-Employment (site header,
  Pattern / Portal bar, 3-step rail; step 1 description "Application and applicant details"
  [new wording]; Information = the source info box text).
- Application: Application Details (2 selects); Retrieve Applicant Details (helper text,
  Emirates ID \ Unified number, Date of birth = Aegov-Datepicker, Gender, Verify applicant
  outline); Additional Information regrouped (Email | Mobile Number = Aegov-Input-Group "+971";
  Alternative sponsor contact number; Preferred area | Preferred centers; Profile Picture = label,
  hint, Aegov-Fileupload-Dropzone). Button Proceed only (as source).
- Review: 11 summary rows; Fee Details and Bank fees as small tables inside Container / Review
  summary boxes; the source's Smart Cube / Health Fitness rows and the "AED 265.00" success
  callout kept as in source (user's choice, 2026-12-15); payment terms checkbox; Back | Proceed
  to payment. Source values kept verbatim, incl. Bank fees Total "5 AED" and sponsor contact
  "Patient portal".
- Open for the client: the 265.00 AED total vs the 5.03 AED fee tables; Bank fees Total amount;
  sponsor contact sample value; "Preferred area / centers" in Card Details (left out, as on
  Pre-Employment).
- Payment = copy of the approved Payment (+ "Select the required payment method", "Google pay");
  receipt = copy of the approved receipt (values are Residency's own).

### E-Services icon and date fix (2026-12-15)
- Icons taken from the 3.0 "UAE Design System (DLS)" listing were swapped for the Phosphor 4.0
  sets (Format=Outline, Weight=Regular), same size and colour: Pattern / Portal bar (Heart, Bell,
  CaretDown, UserCircle, UserSwitch, SignOut) and the E-Services frames (MapPin, CalendarBlank,
  CreditCard, GoogleLogo, Printer). No 3.0 icon instances remain on E-Services.
- Book Appointment 479:10072: From / To are now Aegov-Datepicker (single) instead of Aegov-Input
  with a calendar icon.

### Pre-University Fitness Screening (approved 2026-12-15)
- Source: references/pre-university.md (old frames 1000:7558, 1003:9567, 1010:8514). Third row
  on E-Services: Application 497:15587, Review 497:16734, Payment 497:17539, Payment receipt
  497:18182. Same page frame as Residency; step 1 description "Medical history and appointment
  details" [new wording]; Information = source info text.
- Application: all Yes / No questions are Aegov-Radio pairs (Yes | No, none selected) instead of
  the source selects (user's choice, 2026-12-15); "If yes, please select at least one" sits next
  to the surgical history question it depends on; Date = Aegov-Datepicker; pledge = Aegov-Checkbox
  with the label set to wrap (text Fill + Height). The designer note inside the source pledge
  text is left out.
- Review: Medical History, Allergies and Appointment Details as three Review summary boxes; fee
  tables, grey box (+ MOHAP fees AED 10) and the AED 265.00 callout kept as in source. Facility
  row labelled "Medical Facility" (source sic "Allergic to food"); "yes" shown as "Yes".
- Open for the client: 265.00 AED total vs 5 + 250 + 10 MOHAP and the 5.03 fee tables; source
  breadcrumb "Apply for Health Card" on the review; pledge designer note; receipt sample line.
- Payment and receipt = copies of the Residency screens.

### HCR Health Card, phase 1 (approved 2026-12-15)
- Source: references/hcr-health-card.md. New row on E-Services: Choose health card 498:23366,
  UAE Citizen Application 498:18270, Upload Attachments 498:19427, Review 498:21152, Payment
  498:21976, Payment receipt 498:22682.
- Chooser: 4 Card Pattern Service cards (UAE National, GCC National, Expatriate, People of
  Determination Health Card; client names), body "Code 80246002" + "Description to be supplied by
  the client." (client copy is Lorem), link "Apply", share button hidden, status line hidden.
  Heading "Select the health card you want to apply for" [new wording].
- 4-step rail = a fresh Aegov-Timeline (vertical base has 4 steps; the copied 3-step instance
  cannot take a 4th): Application details / Upload Attachments / Review Application / Payment,
  descriptions [new wording].
- Application: source sections; step 1 button "Proceed" (source "Proceed to payment" led to the
  attachments step); "canapply" fixed to "can apply".
- Attachments: 10 documents, 2 per row, label + hint in a `header` frame and the group set to
  Space between, so dropzones line up even under the long marriage-certificate label.
- Review: Application Details, EIDA Details and Attachments (source titled it "EIDA Details")
  groups; fee block as in source.
- Phase 2 (GCC, Expatriate, People of Determination: differing screens only) not started.

### E-Services form card and review groups (user's design, rolled out 2026-12-15)
- Form screens (applications, Book Appointment, Upload Attachments, Payment): `column / Form` is a
  card: whitely/50 fill, whitely/400 border inside, radius-2xl, padding spacing-7, gap spacing-8
  (user's design on Pre-Employment / Application). Reviews and receipts keep no card (their
  content is already in boxes).
- Review screens: each group = `Category` (gap spacing-5) with a Group title (EN Body Base Bold,
  brand colour) and its Review summary box (user's design on Pre-University / Review). Applied to
  the Residency review (Application Details title added) and the Pre-Employment review groups.
- Fix: Pre-University review blocks that ran 180 px past the form column now fill the column.

### HCR Health Card, phase 2 (approved 2026-12-15)
- One row per type below UAE Citizen. GCC Citizen: Application 504:20354, Upload Attachments
  504:21237, Review 504:21318. People of Determination: Application 504:22645, Upload Attachments
  504:23474, Review 504:24196. Expatriate: Application 504:24928, Review 504:25653.
- GCC: Visa Details (Visa type | Passport expiry date; Passport number) replaces Express Health
  Card; GCC Details (Relationship | GCC citizen name; GCC passport | GCC nationality) replaces UAE
  Citizen Details; attachments = the UAE ten (as in source; client to confirm).
- People of Determination: Request, Visa Details, Application Details; Back | Proceed; six
  attachments; review = Application Details, Visa Details, Attachments.
- Expatriate: same form as People of Determination with a 3-step rail (4th Timeline step
  hidden); review without attachments.
- Payment shared: UAE Citizen payment frames renamed `HCR / Payment` 498:21976 and
  `HCR / Payment receipt` 498:22682; all four reviews link there; receipt Back goes to the chooser.
  Each chooser card's Apply opens its own Application.
- New wording: "Enter passport number" (source used the Emirates ID format), "Enter GCC citizen
  name" (source "Enter your full name in arabic"), "Enter your GCC passport"; Expatriate step 1
  button "Proceed" (source "Proceed to payment").
- Attachment labels wrap inside their column (label and text set to Fill) on all upload screens.

### E-Services heading colour (user's request, 2026-12-15)
- Every Section title and Group title on E-Services uses Theme/primary/600 (was aeblack/800 or
  aegold/600). Applies to all new E-Services frames.

### Medical Fitness for Embassy (approved 2026-12-15)
- Source: references/embassy.md (old frames 423:2634, 423:5111; no payment frames). New row on
  E-Services: Application 508:25207, Review 508:26138, Payment 508:26844, Payment receipt
  508:27479. Copied from the Residency screens (form card, primary/600 headings, 3-step rail).
- Application: Application Details (purpose | Preferred Area for Screening; Preferred center);
  Retrieve Applicant Details as Residency; Applicant Details (names; Passport number | Nationality);
  Contact Details (Mobile | Email; Address; Profile Picture). The source's duplicate Nationality
  and Address fields are shown once each (user's choice, 2026-12-15).
- Review: Application Details (9 source rows); Fee Details = the source's grey box only (no fee
  tables), MOHAP fees shown once (source repeats it); AED 265.00 callout; terms; Back | Proceed to
  payment.
- Open for the client: "Profession" in the review has no form field; review lacks name, passport
  and purpose; 265.00 total vs listed fees.

### Prototype flow names (2026-12-15)
- Every flow starting point on E-Services is named "<Service> <n>. <Screen>" (e.g. "Residency Visa
  1. Application", "HCR 0. Choose health card") and listed in flow order. Clones copy the
  "Flow 1" start: rename it in the same script when a frame is cloned.

### Medical Complaint (approved 2026-12-15)
- Source: references/medical-complaint.md (old frames 841:6643 form, 847:9822 review; no fee,
  no screen after Submit). New row on E-Services: Application 511:27513, Review 511:31263,
  Complaint submitted 511:32012 (added at the user's request).
- Application: from the Embassy form; 2-step rail (third Timeline step hidden), Information
  panel hidden (none in source). Sections Application Details, Patient Details, Facility
  Information (Complaint details = Aegov-Textarea), Documents (Comments = Aegov-Textarea; Upload
  document hint lines + dropzone). Proceed.
- Review: Category groups Patient Details, Facility Information, Documents; Back | Submit; no fee
  box or terms.
- Complaint submitted: from the Embassy receipt; success callout, Complaint details (Reference
  number, Service, Date, Status = Pattern / Status badge "Under Process", also under the title);
  both rail steps completed; Back to application only.
- New wording: "Sample complaint details", "Sample comments" (source Lorem ipsum); the whole
  Complaint submitted screen ("Your complaint has been submitted successfully. Your reference
  number is MC150426001.", row labels, sample reference).
- Flow starts: Medical Complaint 1. Application, 2. Review Application, 3. Complaint submitted.

### Birth and Death: Issue of a Birth Certificate (approved 2026-12-17)
- Source: references/birth-and-death.md (file neVm0OujjtCLe5SE2gig2N, flow 1). New row on
  E-Services: All Requests 513:29150, Birth Details 513:30027, Application Details 513:30888,
  Delivery Details 513:31740, Preview 513:32576, Pay 513:33421, Payment receipt 513:34159.
- 5-step rail = two stacked Aegov-Timeline instances (steps 1-4, then step 5 with steps 2-4
  hidden), because the library Timeline holds 4 steps. Step numbers typed on the instance.
- Birth Details: Review summary box + Aegov-Accordion-Item "What to do if the above details are
  incorrect" (collapsed; source content is Lorem ipsum). Delivery: `Container / Delivery option`
  boxes (Aegov-Radio, Aegov-Badge "fastest option"); selected = primary/600 2 px border. Preview
  Add ons: `Container / Add on` boxes (Aegov-Checkbox); add-on images placed by the user.
  "Change" = Aegov-Button link sm, label typed on the instance (sm text not bound).
- Pay keeps the approved "Pay Now"; receipt = approved receipt + Pattern / Congratulations
  banner (Boy) + callout "Your payment was processed successfully. Thank you!".
- [corrected wording]: "Issue of a Birth Certificate" (source "Blth"); "Qaid (registration
  number)" bracket; "Father's nationality" (source repeated "Father Name"); "Number of Arabic /
  English certificates" (source "Number Of … certification"); Place of birth "Hospital" in
  Preview (source showed a date); Mother Name "Fatema" on both screens (source also "LIza").
- [new wording]: headings "Search results", "Delivery address"; full stop in the delivery-fee
  line; rail descriptions "Check your child's birth record", "Baby's name and number of
  certificates", "Self pickup or delivery address", "Check your application before payment".

### E-Services step rail (user, 2026-12-17)
- Every Aegov-Timeline on E-Services is Size lg with step descriptions on. Changing the size
  resets the step numbers: retype them (1..n over visible steps) after any size change.

### Birth and Death: the other 8 services (approved 2026-12-17)
- Source: references/birth-and-death.md, "All Services Design" 2094:44, one numbered row per
  service. The user's list repeated the birth names; the last four read as the death services.
  Each row on E-Services copies the Birth Certificate flow (lg rail with descriptions):
  - 2 Authenticated Copy of Birth Certificate, 3 Replacement for Lost Birth Certificate:
    Select certificate, Application Details, Delivery Details, Preview, Pay.
  - 4 Modification of Birth Certificate Details: Select certificate, Search with QAID number,
    Birth Certificate Modification, Application Details ("Modify" links), Delivery, Preview
    (+ "Modify birth certificate details" group), Pay.
  - 5 Issue of Age Estimation Certificate: Requests (toolbar + Pattern / Data table), Request
    form, Application Details (attachments Photo, Passport, Other, Other), Delivery, Preview, Pay.
  - 6 Issue of a Death Certificate: Search, Death Details, Application Details, Delivery,
    Preview, Pay (5-step rail).
  - 7 Authenticated Copy of Death Certificate, 8 Replacement of a Death Certificate:
    Select certificate, Search with QAID number, Application Details, Delivery, Preview, Pay.
  - 9 Modification of Death Certificate Details: as 4, with deceased rows and attachments
    (Valid Emirates ID for the applicant *, Other 1, Other 2).
- Previews: attestation add-on only (Health Card is service 1 only, as in the source).
- Select screens: Next full width under the select (user's fix, rolled out to every single-Next
  select/search screen); FAQ block = "Frame 2" (spacing-5) > heading + "Frame 1" (spacing-2-5)
  > 4 Aegov-Accordion-Items (user's fix, rolled out to every Birth and Death select/search screen).
- Source notes: row 6 has a single frame; "9> Pay" sits in row 8 and is treated as row 8's Pay;
  row 2 ends with a second "Deli…" frame, built as Pay.
- [corrected wording]: death screens copied from birth ones in the source (deceased details used
  instead); rail "Birth Details" -> "Death Details"; "loginDeath" -> "Death"; "Mohammaf" ->
  "Mohammad"; rows 7/8 "---" titles; death search uses Deceased Date of Birth.
- [new wording]: rail descriptions ("Certificate details and number of copies", "Check the death
  record", "Number of certificates"); "Apply for a death certificate"; Next on the Certificate
  Modification screens (source has Back only); lorem ipsum attachment hints -> standard hint.
- Issue of a Death Certificate keeps all 6 screens, not cut to the single row-6 frame (user,
  2026-12-17: "keep 6").
- No payment receipts for the 8 services: kept as the reference design has them, Pay Now
  unlinked; the hidden Birth Certificate receipt 513:34159 stays as it is (user, 2026-12-17).
