# 10 — Profile Management

## SCR-P01: Profile Overview

```
┌─────────────────────────────────┐
│  My Profile              ⚙️     │
│                                 │
│  ┌─────────────────────────┐    │
│  │      ┌────────┐         │    │
│  │      │  📷    │         │    │
│  │      │  J.S.  │         │    │
│  │      └────────┘         │    │
│  │                          │    │
│  │   Jane Smith, RN         │    │
│  │   Toronto, ON            │    │
│  │   5 years experience     │    │
│  │                          │    │
│  │   ⭐ 4.8 rating (23 shifts)│  │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 👤 Personal Information ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ 🏥 Professional Details ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ 📄 Documents & Creds   ›│    │
│  │    ⚠️ 1 expiring soon    │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ 📅 Availability        ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ 💰 Earnings            ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ ⚙️ Settings             ›│    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Profile photo tappable to change
- Rating displayed after 5+ completed shifts
- Warning badge on Documents if any credential approaching expiry
- Each row navigates to respective management screen
- ⚙️ icon in header → SCR-P07 (Settings)

---

## SCR-P02: Edit Personal Info

```
┌─────────────────────────────────┐
│ ←  Personal Information   SAVE  │
│                                 │
│  ┌─────────────────────────┐    │
│  │ First name              │    │
│  │ Jane                    │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Last name               │    │
│  │ Smith                   │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Phone                   │    │
│  │ +1 (416) 555-0199      │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Email (read-only)       │    │
│  │ jane.smith@email.com    │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Address ──                  │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Street                  │    │
│  │ 456 Queen St W          │    │
│  └─────────────────────────┘    │
│  ┌────────────┐ ┌──────────┐   │
│  │ City       │ │ Province │   │
│  │ Toronto    │ │ ON       │   │
│  └────────────┘ └──────────┘   │
│  ┌─────────────────────────┐    │
│  │ Postal code             │    │
│  │ M5V 2T6                 │    │
│  └─────────────────────────┘    │
│                                 │
│  ⚠️ Address changes will update │
│  your matching radius.          │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Pre-populated with current data
- Email is read-only (change via support)
- Address change triggers re-calculation of matching distances
- "SAVE" → API `PATCH /nurse/profile/personal`
- Unsaved changes prompt "Discard changes?" on back navigation

---

## SCR-P03: Credentials & Documents

```
┌─────────────────────────────────┐
│ ←  Documents & Credentials      │
│                                 │
│  ── Active ──                   │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Nursing License (CNO) │    │
│  │    #CNO-123456           │    │
│  │    Expires: Mar 15, 2027│    │
│  │    Status: Verified      │    │
│  │    ┌──────┐ ┌────────┐  │    │
│  │    │ VIEW │ │REPLACE │  │    │
│  │    └──────┘ └────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⚠️ CPR Certification     │    │
│  │    Expires: Jun 25, 2026│    │
│  │    ⚠️ Expires in 28 days │    │
│  │    Status: Verified      │    │
│  │    ┌──────┐ ┌────────┐  │    │
│  │    │ VIEW │ │ RENEW  │  │    │
│  │    └──────┘ └────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ Vulnerable Sector     │    │
│  │    Expires: Dec 01, 2026│    │
│  │    Status: Verified      │    │
│  │    ┌──────┐ ┌────────┐  │    │
│  │    │ VIEW │ │REPLACE │  │    │
│  │    └──────┘ └────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ✅ TB Test Results       │    │
│  │    Expires: Aug 10, 2026│    │
│  │    Status: Verified      │    │
│  │    ┌──────┐ ┌────────┐  │    │
│  │    │ VIEW │ │REPLACE │  │    │
│  │    └──────┘ └────────┘  │    │
│  └─────────────────────────┘    │
│                                 │
│  + Upload additional document   │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Sorted: expiring soon first, then by date
- ⚠️ badge for credentials within 30 days of expiry
- "VIEW" opens document in full-screen viewer
- "RENEW" / "REPLACE" → SCR-P04
- Status values: Pending Review | Verified | Expired | Rejected
- API: `GET /nurse/credentials`

---

## SCR-P04: Upload / Renew Document

```
┌─────────────────────────────────┐
│ ←  Renew: CPR Certification     │
│                                 │
│  Current document expires:      │
│  June 25, 2026 (28 days)       │
│                                 │
│  Upload your renewed            │
│  certification below.           │
│                                 │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  │   ┌───────────────┐    │    │
│  │   │  📷 CAMERA    │    │    │
│  │   └───────────────┘    │    │
│  │                         │    │
│  │   ┌───────────────┐    │    │
│  │   │  📁 FILE      │    │    │
│  │   └───────────────┘    │    │
│  │                         │    │
│  │  Accepted: PDF, JPG, PNG│    │
│  │  Max size: 10MB         │    │
│  └─────────────────────────┘    │
│                                 │
│  ── After file selected: ──     │
│                                 │
│  ┌─────────────────────────┐    │
│  │  📄 cpr_renewal.pdf     │    │
│  │  Preview available       │    │
│  │  2.3 MB                  │    │
│  └─────────────────────────┘    │
│                                 │
│  New expiry date *              │
│  ┌─────────────────────────┐    │
│  │ MM / DD / YYYY      📅  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │    SUBMIT FOR REVIEW    │    │
│  └─────────────────────────┘    │
│                                 │
│  Your document will be          │
│  reviewed within 24-48 hours.   │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Camera opens device camera for photographing physical documents
- File opens native file picker
- Preview shows thumbnail of uploaded file
- Expiry date required (must be in the future)
- "SUBMIT FOR REVIEW" → API `POST /documents/upload`
- After submission → credential shows "Pending Review" status
- If replacing while current is still valid → old remains active until new is approved
- Admin review queue notified of pending upload

---

## SCR-P05: Availability Calendar

```
┌─────────────────────────────────┐
│ ←  My Availability        SAVE  │
│                                 │
│  ── Default Weekly Schedule ──  │
│                                 │
│  Preferred Shifts               │
│  ┌─────┐ ┌──────┐ ┌──────┐    │
│  │☑ Day│ │☑ Eve │ │☐Night│    │
│  └─────┘ └──────┘ └──────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Mon  ●━━━━━━━━━━━━━━━━  │    │
│  │ Tue  ●━━━━━━━━━━━━━━━━  │    │
│  │ Wed  ●━━━━━━━━━━━━━━━━  │    │
│  │ Thu  ○────────────────  │    │
│  │ Fri  ●━━━━━━━━━━━━━━━━  │    │
│  │ Sat  ○────────────────  │    │
│  │ Sun  ○────────────────  │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Time Off / Blocked Dates ── │
│                                 │
│  ┌─────────────────────────┐    │
│  │  Jun 10-14: Vacation    │ ✕  │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │  Jul 1: Holiday         │ ✕  │
│  └─────────────────────────┘    │
│                                 │
│  + Add blocked dates            │
│                                 │
│  ── Preferences ──              │
│                                 │
│  Max travel distance            │
│  ┌─────────────────────────┐    │
│  │ ◄━━━━━━━━━●━━━━━━━━━► │    │
│  │        25 km            │    │
│  └─────────────────────────┘    │
│                                 │
│  Min hours per week             │
│  ┌─────────────────────────┐    │
│  │ ◄━━━●━━━━━━━━━━━━━━━► │    │
│  │        12 hrs           │    │
│  └─────────────────────────┘    │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Changes affect which shifts appear in the matching engine
- Blocked dates prevent nurse from appearing in matching for those dates
- "SAVE" → API `PATCH /nurse/availability`
- Travel distance feeds Tier 1/Tier 2 matching radius
- Confirmation dialog: "Changes to availability will affect future shift matching"

---

## SCR-P06: Earnings Summary

```
┌─────────────────────────────────┐
│ ←  Earnings                     │
│                                 │
│  ┌─────────────────────────┐    │
│  │   May 2026              │    │
│  │                          │    │
│  │   Total Earned           │    │
│  │   $2,847.50              │    │
│  │                          │    │
│  │   Shifts: 8              │    │
│  │   Hours: 61.5            │    │
│  │   Avg Rate: $46.30/hr   │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌───────────┐ ┌───────────┐   │
│  │  ◄ Apr   │ │  Jun ►    │   │
│  └───────────┘ └───────────┘   │
│                                 │
│  ── This Month's Shifts ──      │
│                                 │
│  May 26  Sunnybrook   $320.88  │
│  May 23  Maple Grove  $320.10  │
│  May 20  St.Michael's $377.81  │
│  May 18  Grace Comm.  $345.00  │
│  May 15  Sunnybrook   $340.00  │
│  May 12  Maple Grove  $306.25  │
│  May 8   St.Michael's $487.46  │
│  May 5   Sunnybrook   $350.00  │
│                                 │
│  ── Year to Date ──             │
│                                 │
│  Total Earned:    $14,230.75    │
│  Total Shifts:    42            │
│  Total Hours:     318.5         │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Monthly view with navigation arrows
- Each shift row taps to SCR-T02 (Timesheet Detail)
- Year-to-date summary at bottom
- Only shows approved/paid timesheets in totals
- API: `GET /nurse/earnings?month=2026-05`

---

## SCR-P07: Settings

```
┌─────────────────────────────────┐
│ ←  Settings                     │
│                                 │
│  ── Notifications ──            │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Push notifications  [●] │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Email notifications [●] │    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ SMS alerts          [○] │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Security ──                 │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Change password        ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Biometric login    [●]  │    │
│  └─────────────────────────┘    │
│                                 │
│  ── Support ──                  │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Help center            ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Contact support        ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Report a problem       ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ── Legal ──                    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ Terms of Service       ›│    │
│  └─────────────────────────┘    │
│  ┌─────────────────────────┐    │
│  │ Privacy Policy          ›│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │       LOG OUT           │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │     DELETE ACCOUNT      │    │
│  └─────────────────────────┘    │
│                                 │
│  App Version 1.0.0 (Build 42)  │
│                                 │
├─────────────────────────────────┤
│  🏠 Home    📋 Shifts   👤 Me  │
└─────────────────────────────────┘
```

**Behavior:**
- Toggle switches for notification channels
- Push notifications cannot be fully disabled (compliance alerts always fire)
- "Change password" → in-app form (current + new + confirm)
- Biometric login → Face ID / Touch ID / Android Biometric
- "LOG OUT" → clears tokens, navigates to Auth Stack
- "DELETE ACCOUNT" → confirmation dialog → API `DELETE /nurse/account` → 30-day grace period
