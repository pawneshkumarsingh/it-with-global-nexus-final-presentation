# Global Nexus

## Current State
- Full multilingual news platform with Hindi/English toggle
- Role-based auth using access-control.mo (admin/user/guest roles)
- Backend `getUserRole` traps with "User is not registered" for unknown principals
- `getCallerUserProfile` requires #user permission — crashes for any newly logged-in user who hasn't been registered
- Admin principal `zp4yw-opure-zd32q-abgvl-2uyfg-abiqw-tqwyy-hej2s-mzler-4n37y-dqe` needs to be hardcoded
- Login flow causes connection errors because the actor initialization calls `_initializeAccessControlWithSecret` but after that any query to `getCallerUserProfile` etc. fails for unknown users

## Requested Changes (Diff)

### Add
- Hardcode admin principal `zp4yw-opure-zd32q-abgvl-2uyfg-abiqw-tqwyy-hej2s-mzler-4n37y-dqe` in backend so it is always admin
- Auto-register any authenticated (non-anonymous) caller as #user on first interaction via a `registerSelf` function
- `getCallerRole` public query that returns the caller's role without trapping (returns #guest for unknown principals)

### Modify
- `getCallerUserProfile` — should not trap for unregistered users; return null instead
- `access-control.mo` `hasPermission` — when checking #user permission, also pass if user is not yet registered (return false gracefully instead of trapping)
- Frontend `useQueries.ts` / `useActor.ts` — after actor is initialized, call `registerSelf` so the caller gets auto-registered as a user
- Frontend error handling — catch backend errors gracefully, don't crash the UI

### Remove
- Nothing removed

## Implementation Plan
1. Update `access-control.mo` to not trap for unknown principals — return #guest by default
2. Update `main.mo` to hardcode the admin principal and add `registerSelf` and `getCallerRole` functions
3. Update frontend `useActor.ts` to call `registerSelf()` after actor init
4. Update frontend `useQueries.ts` to handle errors gracefully
5. Validate and deploy

## UX Notes
- Login should be seamless — no "connection failed" errors for new users
- Admin gets full dashboard access immediately after login
- New users auto-registered as #user on first login so they can comment and submit citizen posts
