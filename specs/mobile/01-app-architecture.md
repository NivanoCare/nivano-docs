# 01 — App Architecture

## Navigation Structure

```
┌─────────────────────────────────────────────────────┐
│                   ROOT NAVIGATOR                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────┐     ┌──────────────────────────┐  │
│  │ Auth Stack  │     │     Main Tab Navigator    │  │
│  │             │     │                           │  │
│  │ • Welcome   │     │  ┌─────┬──────┬───────┐  │  │
│  │ • Login     │     │  │Home │Shifts│Profile│  │  │
│  │ • Register  │     │  └─────┴──────┴───────┘  │  │
│  │ • Forgot PW │     │                           │  │
│  │ • Verify    │     │  Each tab has its own     │  │
│  └─────────────┘     │  nested stack navigator   │  │
│                      └──────────────────────────┘  │
│         │                       │                   │
│         │    ┌──────────────┐   │                   │
│         └───►│  Onboarding  │───┘                   │
│              │  Stack       │                       │
│              │              │                       │
│              │ • Step 1-5   │                       │
│              │ • Pending    │                       │
│              └──────────────┘                       │
└─────────────────────────────────────────────────────┘
```

## App States

| State | Condition | Visible Screens |
|-------|-----------|-----------------|
| **Unauthenticated** | No valid token | Auth Stack only |
| **Onboarding** | Registered but profile incomplete | Onboarding Stack |
| **Pending Approval** | Profile complete, awaiting admin verification | Pending screen + limited profile |
| **Active** | Fully verified, credentials valid | Full Main Tab Navigator |
| **Suspended** | Credential expired, auto-suspended | Document upload screen only |

## State Machine

```
┌──────────────┐   Register   ┌──────────────┐
│Unauthenticated│────────────►│  Onboarding  │
└──────────────┘              └──────┬───────┘
       ▲                             │ Complete
       │ Logout                      ▼
       │                     ┌───────────────┐
       │                     │Pending Approval│
       │                     └──────┬────────┘
       │                            │ Admin Approves
       │                            ▼
       │                     ┌──────────────┐
       ├─────────────────────│    Active    │
       │                     └──────┬───────┘
       │                            │ Credential Expires
       │                            ▼
       │                     ┌──────────────┐
       └─────────────────────│  Suspended   │
                             └──────────────┘
                                    │ Upload + Admin Re-approves
                                    ▼
                             ┌──────────────┐
                             │    Active    │
                             └──────────────┘
```

## Technical Stack

| Layer | Technology |
|-------|-----------|
| Framework | React Native 0.76+ |
| Navigation | React Navigation 7 |
| State Management | Zustand + React Query |
| Push Notifications | Firebase Cloud Messaging |
| Auth Token Storage | react-native-keychain (secure enclave) |
| API Communication | Axios + interceptors for token refresh |
| Offline Support | NetInfo + request queue |
| Forms | React Hook Form + Zod validation |

## API Integration Pattern

```
┌──────────┐       ┌──────────┐       ┌──────────┐
│  Screen  │──────►│  React   │──────►│  Nivano  │
│  (UI)    │◄──────│  Query   │◄──────│  API     │
└──────────┘       └──────────┘       └──────────┘
                        │
                   Cache Layer
                   (stale-while-revalidate)
```

## Deep Link Routes

| Route | Target Screen |
|-------|--------------|
| `nivano://shift/{id}` | Shift detail |
| `nivano://checkin/{shiftId}` | Check-in prompt |
| `nivano://checkout/{shiftId}` | Check-out prompt |
| `nivano://credential/{id}` | Credential renewal |
| `nivano://timesheet/{id}` | Timesheet detail |
