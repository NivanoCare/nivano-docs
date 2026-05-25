# 11 — Push Notification System

## Notification Architecture

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Nivano API   │───►│   Firebase   │───►│  Nurse's     │
│ (triggers)   │    │   Cloud Msg  │    │  Device      │
└──────────────┘    └──────────────┘    └──────────────┘
                                               │
                                               ▼
                                        ┌──────────────┐
                                        │ Deep Link    │
                                        │ Router       │
                                        └──────────────┘
```

## Notification Categories & Behaviors

### Category 1: Shift Lifecycle

| Trigger | Title | Body | Deep Link | Priority |
|---------|-------|------|-----------|----------|
| Admin confirms shift | Shift Confirmed ✅ | You're booked for {facility} on {date} | `nivano://shift/{id}` | High |
| Application declined | Application Update | Another candidate was selected for {facility} | `nivano://shifts/mine` | Normal |
| 30 min before shift | Shift Reminder ⏰ | Your shift at {facility} starts in 30 min | `nivano://shift/{id}` | High |
| Shift start time | Check In 📍 | Time to check in! Tap to confirm arrival at {facility} | `nivano://checkin/{id}` | Critical |
| Shift end time | Check Out 🏁 | Shift ending soon! Tap to review hours and submit | `nivano://checkout/{id}` | Critical |

### Category 2: Timesheets & Pay

| Trigger | Title | Body | Deep Link | Priority |
|---------|-------|------|-----------|----------|
| Facility approves timesheet | Timesheet Approved 💰 | Your {date} shift at {facility} — ${amount} | `nivano://timesheet/{id}` | Normal |
| Facility disputes timesheet | Timesheet Disputed ⚡ | {facility} flagged a concern with your {date} shift | `nivano://timesheet/{id}` | High |
| Dispute resolved | Dispute Resolved ✅ | Your dispute for {facility} on {date} has been resolved | `nivano://timesheet/{id}` | Normal |

### Category 3: Compliance (Non-Dismissable)

| Trigger | Title | Body | Deep Link | Priority |
|---------|-------|------|-----------|----------|
| 30 days before expiry | Credential Expiring 📋 | Your {credential} expires in 30 days. Upload renewal. | `nivano://credential/{id}` | Normal |
| 7 days before expiry | Action Required ⚠️ | Your {credential} expires in 7 DAYS. Upload now! | `nivano://credential/{id}` | High |
| 1 day before expiry | FINAL WARNING 🚨 | Your {credential} expires TOMORROW. Suspension imminent. | `nivano://credential/{id}` | Critical |
| Suspension activated | Account Suspended 🚫 | Your account is suspended. Upload credentials to restore. | `nivano://suspended` | Critical |
| Credential re-approved | Account Restored ✅ | Your credentials have been verified. Account active! | `nivano://home` | High |

### Category 4: Account

| Trigger | Title | Body | Deep Link | Priority |
|---------|-------|------|-----------|----------|
| Profile approved | Welcome! 🎉 | Your profile has been approved. Start browsing shifts! | `nivano://home` | High |
| Profile needs changes | Action Needed | Admin requested changes to your profile. Tap to review. | `nivano://profile` | High |

## Priority Levels

| Level | Behavior (iOS) | Behavior (Android) |
|-------|---------------|-------------------|
| **Critical** | Shows even in DND, persistent banner | Heads-up notification, high-importance channel |
| **High** | Banner + sound + badge | Default notification with sound |
| **Normal** | Badge update, notification center | Silent notification, appears in shade |

## In-App Notification Storage

All push notifications are mirrored to the in-app notification center (SCR-H02):

```json
{
  "id": "notif_abc123",
  "type": "shift_confirmed",
  "title": "Shift Confirmed ✅",
  "body": "You're booked for Maple Grove Care on May 27",
  "deep_link": "nivano://shift/shift_456",
  "read": false,
  "created_at": "2026-05-25T14:30:00Z",
  "metadata": {
    "shift_id": "shift_456",
    "facility_name": "Maple Grove Care"
  }
}
```

## Notification Permissions Flow

```
┌─────────────────────────────────┐
│                                 │
│    Enable Notifications?        │
│                                 │
│  Nivano Care needs to send      │
│  you important alerts about:    │
│                                 │
│  • Shift confirmations          │
│  • Check-in/out reminders       │
│  • Credential expiry warnings   │
│  • Timesheet updates            │
│                                 │
│  ┌─────────────────────────┐    │
│  │    ENABLE (Recommended) │    │
│  └─────────────────────────┘    │
│                                 │
│  Not now (you may miss          │
│  critical shift alerts)         │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- Shown during onboarding (SCR-O06) and on first app launch post-approval
- If declined → reminder shown every 5th app launch
- Compliance notifications are marked Critical → bypass DND on supported devices
- User can toggle categories in Settings (SCR-P07) except compliance alerts
