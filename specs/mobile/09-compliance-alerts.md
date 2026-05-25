# 09 — Compliance Alerts & Credential Expiry

## Overview

The compliance alerting system implements the automated 30/7/1-day countdown from the blueprint (§4.4). These screens handle the nurse's experience when credentials are approaching expiry or have expired.

## Push Notification Timeline

```
Day -30        Day -7         Day -1         Day 0
  │              │              │              │
  ▼              ▼              ▼              ▼
┌──────┐    ┌──────┐     ┌──────┐     ┌──────────┐
│Info  │    │Warning│    │Urgent │    │SUSPENDED │
│Alert │    │Alert  │    │Alert  │    │Auto-lock │
└──────┘    └──────┘    └──────┘    └──────────┘
  │              │              │              │
  │              │              │              ▼
  │              │              │        ┌──────────┐
  │              │              │        │ SCR-X01  │
  ▼              ▼              ▼        │Suspension│
┌──────────────────────────────────┐    └──────────┘
│    SCR-P04 (Upload/Renew Doc)    │
└──────────────────────────────────┘
```

## Alert Notifications

### 30-Day Warning (Informational)

**Push:**
```
┌─────────────────────────────────┐
│ NIVANO CARE                     │
│ 📋 Credential expiring soon    │
│ Your CPR Certification expires  │
│ in 30 days (Jun 25). Upload     │
│ your renewal to stay active.    │
└─────────────────────────────────┘
```

**In-App Banner (appears on Dashboard SCR-H01):**
```
┌─────────────────────────────────┐
│ ℹ️  CPR Certification expires   │
│    in 30 days. Renew now ›     │
└─────────────────────────────────┘
```

### 7-Day Warning (Urgent)

**Push:**
```
┌─────────────────────────────────┐
│ NIVANO CARE                  ⚠️  │
│ ⚠️ Action required!             │
│ Your CPR Certification expires  │
│ in 7 DAYS. Upload renewal now   │
│ or your account will be         │
│ restricted.                     │
└─────────────────────────────────┘
```

**In-App Banner (persistent, cannot dismiss):**
```
┌─────────────────────────────────┐
│ ⚠️  URGENT: CPR Certification   │
│    expires in 7 days!           │
│    Upload renewal NOW ›         │
└─────────────────────────────────┘
```

### 1-Day Warning (Critical)

**Push:**
```
┌─────────────────────────────────┐
│ NIVANO CARE                  🚨 │
│ 🚨 FINAL WARNING                │
│ Your CPR Certification expires  │
│ TOMORROW. Your account will be  │
│ suspended at midnight if not    │
│ renewed.                        │
└─────────────────────────────────┘
```

**In-App Full-Screen Interstitial:**
```
┌─────────────────────────────────┐
│                                 │
│         ┌──────────┐            │
│         │   🚨     │            │
│         └──────────┘            │
│                                 │
│    FINAL CREDENTIAL WARNING     │
│                                 │
│  Your CPR Certification         │
│  expires TOMORROW.              │
│                                 │
│  At midnight tonight, your      │
│  account will be automatically  │
│  suspended and you will lose    │
│  access to all shifts.          │
│                                 │
│  Any pending applications will  │
│  be revoked.                    │
│                                 │
│  ┌─────────────────────────┐    │
│  │  UPLOAD RENEWAL NOW     │    │
│  └─────────────────────────┘    │
│                                 │
│  Remind me later (not           │
│  recommended)                   │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- This interstitial appears on app launch until dismissed
- "UPLOAD RENEWAL NOW" → SCR-P04 (with pre-selected credential type)
- "Remind me later" dismisses for 4 hours then reappears
- Cannot be permanently dismissed until document uploaded

---

## SCR-X01: Suspended Screen

When a credential expires at 00:00 without renewal, the nurse is auto-suspended.

```
┌─────────────────────────────────┐
│                                 │
│                                 │
│         ┌──────────┐            │
│         │   🚫     │            │
│         └──────────┘            │
│                                 │
│    Account Suspended            │
│                                 │
│  Your account has been          │
│  temporarily suspended due to   │
│  expired credentials.           │
│                                 │
│  ── Expired Documents ──        │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ❌ CPR Certification     │    │
│  │    Expired: Jun 25, 2026│    │
│  │    ┌──────────────────┐ │    │
│  │    │  UPLOAD RENEWAL  │ │    │
│  │    └──────────────────┘ │    │
│  └─────────────────────────┘    │
│                                 │
│  ── What happened ──            │
│                                 │
│  • Your shifts have been        │
│    cancelled                    │
│  • Your applications were       │
│    revoked                      │
│  • You are hidden from the      │
│    matching system              │
│                                 │
│  ── How to restore ──           │
│                                 │
│  1. Upload your renewed         │
│     credential above            │
│  2. Wait for admin approval     │
│     (24-48 hours)               │
│  3. Your account will be        │
│     fully restored              │
│                                 │
│  ┌─────────────────────────┐    │
│  │   CONTACT SUPPORT       │    │
│  └─────────────────────────┘    │
│                                 │
│        Log out                  │
│                                 │
└─────────────────────────────────┘
```

**Behavior:**
- This is the ONLY screen accessible when suspended (per blueprint §4.4)
- No tab navigation visible — full lockdown
- Lists all expired credentials with individual upload buttons
- "UPLOAD RENEWAL" → document picker (same flow as SCR-P04)
- After upload → document goes to admin review queue
- Once admin approves → push notification + auto-transition back to Active state
- Account restored: re-appears in matching, access fully unlocked
- "CONTACT SUPPORT" opens email to support@nivanocare.com
- "Log out" available as escape hatch

**API:**
- Upload: `POST /documents/upload` (same endpoint as onboarding)
- Status check: `GET /nurse/profile/status` (polls or WebSocket)
