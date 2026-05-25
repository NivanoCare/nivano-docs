# 04 — Onboarding Screens

## Flow Overview

```
SCR-O01          SCR-O02           SCR-O03          SCR-O04          SCR-O05          SCR-O06
Personal    →   Professional  →   Documents   →   Availability →   Review &    →   Pending
Info             Details           Upload          Setup            Submit           Approval
   
Progress:  ████░░░░░░   ██████░░░░   ████████░░   ██████████   ██████████
           Step 1/5      Step 2/5     Step 3/5     Step 4/5     Step 5/5
```

---

## SCR-O01: Personal Information

```
┌─────────────────────────────────┐
│     Step 1 of 5                 │
│     ████░░░░░░░░░░░░░░░░░░     │
│                                 │
│     Personal Information        │
│     Tell us about yourself      │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📷  Upload Photo        │    │
│  │     (Optional)          │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Date of birth           │    │
│  │ MM / DD / YYYY      📅  │    │
│  └─────────────────────────┘    │
│                                 │
│  Gender                         │
│  ┌──────┐ ┌──────┐ ┌────────┐  │
│  │Female│ │ Male │ │Other   │  │
│  └──────┘ └──────┘ └────────┘  │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Street address          │    │
│  └─────────────────────────┘    │
│  ┌────────────┐ ┌──────────┐   │
│  │ City       │ │ Province │   │
│  └────────────┘ └──────────┘   │
│  ┌─────────────────────────┐    │
│  │ Postal code             │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │         NEXT →          │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Photo upload optional, uses camera or gallery picker
- Date picker native component (must be 18+)
- Province dropdown: Canadian provinces only
- Address used for geo-matching proximity calculations
- All fields saved locally on "Next" (draft persistence)

**Validation Rules:**
| Field | Rule |
|-------|------|
| Date of Birth | Required, must be 18+ years old |
| Gender | Required selection |
| Street Address | Required, 5-100 chars |
| City | Required, 2-50 chars |
| Province | Required, valid Canadian province |
| Postal Code | Required, format A1A 1A1 |

---

## SCR-O02: Professional Details

```
┌─────────────────────────────────┐
│ ←   Step 2 of 5                 │
│     ████████░░░░░░░░░░░░░░     │
│                                 │
│     Professional Details        │
│     Your nursing credentials    │
│                                 │
│  Profession *                   │
│  ┌─────────────────────────┐    │
│  │ Select profession    ▼  │    │
│  └─────────────────────────┘    │
│  • Registered Nurse (RN)        │
│  • Registered Practical (RPN)   │
│  • Personal Support (PSW)       │
│                                 │
│  ┌─────────────────────────┐    │
│  │ License / Registration # │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Licensing body       ▼  │    │
│  └─────────────────────────┘    │
│  • CNO (College of Nurses ON)   │
│  • BCCNM                        │
│  • Other...                     │
│                                 │
│  Years of Clinical Experience   │
│  ┌─────────────────────────┐    │
│  │ ◄━━━━━━━●━━━━━━━━━━━► │    │
│  │         5 years         │    │
│  └─────────────────────────┘    │
│                                 │
│  Specializations (select all)   │
│  ┌──────────┐ ┌──────────────┐  │
│  │☐ ER/ICU │ │☐ Long-Term  │  │
│  └──────────┘ └──────────────┘  │
│  ┌──────────┐ ┌──────────────┐  │
│  │☐ Med/Surg│ │☐ Pediatrics │  │
│  └──────────┘ └──────────────┘  │
│  ┌──────────┐ ┌──────────────┐  │
│  │☐ Mental  │ │☐ Community  │  │
│  └──────────┘ └──────────────┘  │
│                                 │
│  ┌─────────────────────────┐    │
│  │         NEXT →          │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Profession selection determines which credentials are required in Step 3
- License number validated against format per licensing body
- Years of experience feeds into the `Epremium` pay calculation
- At least one specialization required
- Back arrow saves draft, returns to Step 1

**Validation Rules:**
| Field | Rule |
|-------|------|
| Profession | Required selection |
| License # | Required, alphanumeric, 6-15 chars |
| Licensing Body | Required selection |
| Years Experience | Required, 0-50 range slider |
| Specializations | Min 1 selected |

---

## SCR-O03: Document Upload

```
┌─────────────────────────────────┐
│ ←   Step 3 of 5                 │
│     ████████████░░░░░░░░░░     │
│                                 │
│     Required Documents          │
│     Upload clear, legible copies│
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📄 Nursing License       │    │
│  │    Status: Not uploaded  │    │
│  │    Expiry: Required      │    │
│  │    ┌──────────────────┐  │    │
│  │    │  UPLOAD FILE 📎  │  │    │
│  │    └──────────────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📄 CPR Certification    │    │
│  │    Status: Not uploaded  │    │
│  │    Expiry: Required      │    │
│  │    ┌──────────────────┐  │    │
│  │    │  UPLOAD FILE 📎  │  │    │
│  │    └──────────────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📄 Vulnerable Sector    │    │
│  │    Check                 │    │
│  │    Status: Not uploaded  │    │
│  │    Expiry: Required      │    │
│  │    ┌──────────────────┐  │    │
│  │    │  UPLOAD FILE 📎  │  │    │
│  │    └──────────────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📄 TB Test Results      │    │
│  │    Status: Not uploaded  │    │
│  │    ┌──────────────────┐  │    │
│  │    │  UPLOAD FILE 📎  │  │    │
│  │    └──────────────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  + Add additional document      │
│                                 │
│  ┌─────────────────────────┐    │
│  │         NEXT →          │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**After upload, each card transforms:**

```
┌─────────────────────────────────┐
│ ✅ Nursing License              │
│    Status: Uploaded (Pending)   │
│    Expiry: 2027-03-15           │
│    File: nursing_license.pdf    │
│    ┌────────┐ ┌──────────┐     │
│    │  VIEW  │ │ REPLACE  │     │
│    └────────┘ └──────────┘     │
└─────────────────────────────────┘
```

**Behavior:**
- Required documents determined by profession (Step 2)
- Upload triggers `POST /documents/upload` (multipart/form-data)
- Accepted formats: PDF, JPG, PNG (max 10MB)
- Each document requires an expiry date entry after upload
- "NEXT" only enabled when all required documents uploaded
- Documents go to `Pending Admin Review` status
- Camera capture option for photographing physical documents

**Required Documents by Profession:**

| Document | RN | RPN | PSW |
|----------|:--:|:---:|:---:|
| Nursing License | ✓ | ✓ | — |
| PSW Certificate | — | — | ✓ |
| CPR Certification | ✓ | ✓ | ✓ |
| Vulnerable Sector Check | ✓ | ✓ | ✓ |
| TB Test Results | ✓ | ✓ | ✓ |
| Immunization Records | ✓ | ✓ | ✓ |

---

## SCR-O04: Availability Setup

```
┌─────────────────────────────────┐
│ ←   Step 4 of 5                 │
│     ████████████████░░░░░░     │
│                                 │
│     Set Your Availability       │
│     When can you work?          │
│                                 │
│  Preferred Shift Types          │
│  ┌────────┐ ┌────────┐ ┌─────┐ │
│  │☑ Day  │ │☑ Eve  │ │☐Night│ │
│  │7a-3p  │ │3p-11p │ │11p-7a│ │
│  └────────┘ └────────┘ └─────┘ │
│                                 │
│  Weekly Availability            │
│  ┌─────────────────────────┐    │
│  │ Mon  ●━━━━━━━━━━━━━━━━  │    │
│  │ Tue  ●━━━━━━━━━━━━━━━━  │    │
│  │ Wed  ●━━━━━━━━━━━━━━━━  │    │
│  │ Thu  ○────────────────  │    │
│  │ Fri  ●━━━━━━━━━━━━━━━━  │    │
│  │ Sat  ○────────────────  │    │
│  │ Sun  ○────────────────  │    │
│  └─────────────────────────┘    │
│  ● = Available  ○ = Unavailable │
│                                 │
│  Maximum travel distance        │
│  ┌─────────────────────────┐    │
│  │ ◄━━━━━━━━━●━━━━━━━━━► │    │
│  │        25 km            │    │
│  └─────────────────────────┘    │
│                                 │
│  Minimum hours per week         │
│  ┌─────────────────────────┐    │
│  │ ◄━━━●━━━━━━━━━━━━━━━► │    │
│  │        12 hrs           │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │         NEXT →          │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- At least one shift type required
- At least one day must be marked available
- Travel distance sets the nurse's max radius for matching (impacts Tier 1/2 logic)
- These preferences are editable later from Profile
- Data feeds matching engine for shift recommendations

---

## SCR-O05: Review & Submit

```
┌─────────────────────────────────┐
│ ←   Step 5 of 5                 │
│     ████████████████████████    │
│                                 │
│     Review Your Profile         │
│     Make sure everything        │
│     looks correct               │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 👤 Personal Info     ✎  │    │
│  │ Jane Smith               │    │
│  │ Toronto, ON M5V 2T6     │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🏥 Professional      ✎  │    │
│  │ Registered Nurse (RN)    │    │
│  │ License: CNO-123456      │    │
│  │ Experience: 5 years      │    │
│  │ Specializations: ER/ICU  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📄 Documents (4/4)   ✎  │    │
│  │ ✓ Nursing License        │    │
│  │ ✓ CPR Certification      │    │
│  │ ✓ Vulnerable Sector      │    │
│  │ ✓ TB Test Results        │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 📅 Availability      ✎  │    │
│  │ Day & Evening shifts     │    │
│  │ Mon-Wed, Fri              │    │
│  │ Max travel: 25km         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │   SUBMIT FOR REVIEW     │    │
│  └─────────────────────────┘    │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- ✎ icons navigate back to respective step for editing
- "SUBMIT FOR REVIEW" → API `POST /nurse/profile/submit`
  - Transitions profile to `pending_approval` state
  - Navigates to SCR-O06
- Cannot proceed until all required sections complete

---

## SCR-O06: Pending Approval (Waiting Room)

```
┌─────────────────────────────────┐
│                                 │
│                                 │
│         ┌──────────┐            │
│         │  ⏳      │            │
│         │  Clock   │            │
│         └──────────┘            │
│                                 │
│     Under Review                │
│                                 │
│  Your profile is being          │
│  reviewed by our team.          │
│                                 │
│  This typically takes           │
│  24-48 hours.                   │
│                                 │
│  We'll notify you via push      │
│  notification and email once    │
│  your account is approved.      │
│                                 │
│  ─────────────────────────      │
│                                 │
│  While you wait:                │
│  • Ensure notifications are on  │
│  • Check your email for updates │
│                                 │
│  ┌─────────────────────────┐    │
│  │   ENABLE NOTIFICATIONS  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │     VIEW PROFILE        │    │
│  └─────────────────────────┘    │
│                                 │
│        Log out                  │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- This is a holding state — app polls or uses WebSocket for status change
- Push notification fires on admin approval → auto-navigate to Main Dashboard
- "Enable Notifications" → OS permission prompt (iOS/Android)
- "View Profile" → read-only profile view
- If admin requests changes → transitions to edit state with rejection reasons displayed
- Pull-to-refresh checks approval status
