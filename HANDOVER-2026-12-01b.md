# Handover: 1 December 2026, afternoon (partner field, "Must be free", finding times)

This note covers three fixes:

1. **The partner shown on New meeting** is wrong: it's the relationship manager, not the person in the contact's *Known to Partner* section. The wrong mapping is removed; finding the right field needs your CRM, so that part is for Copilot (below).
2. **"Must be free" / "Can be busy"** is now a plain checkbox.
3. **The three best times** now use the same free/busy as Check calendars, so free people are never missed.

Apply it on top of `HANDOVER-2026-12-01.md`. 190 tests pass, the typecheck is clean, and the screens were checked in a browser with sample data.

## Kick-off prompt (paste into Copilot on your work laptop, in the repository folder)

> Read `HANDOVER-2026-12-01b.md` and `scheduler-2026-12-01b.patch`. If the 1 December morning changes aren't in this repository yet, do `HANDOVER-2026-12-01.md` first.
> The patch was made against an older copy of this repository, so don't apply it blindly. Make each change so the checks below hold, and keep the existing room picker, room holds and front of house behaviour.
> Then do the task "Map the partner from Known to Partner" below. Ask me before guessing a CRM column name.
> Run `npm test` and `npm run typecheck` after each change.
> Do not commit `pbs.config.json`, `app/.env.local`, `app/src/generated/`, `app/.power/` or `app/power.config.json`.

## 1. Partner field (bug)

**What users see.** The lead partner is right. Under "Partner", the app shows the contact's **relationship manager** instead of the person in the **Known to Partner** section of the CRM contact form.

**Cause.** In `app/src/data/live/crmMapping.ts`, `contactCoverage` mapped `_chc_relationshipmanager_value` to the reason `'Partner'`. It was a stand-in from before the real field was known. The patch removes that line and leaves a TODO.

**Task for Copilot: map the partner from Known to Partner**

1. Find what the *Known to Partner* section is on the contact form. Open the form in the maker portal (or ask me to), or set `VITE_DEBUG_CRM_COVERAGE=true` in `app/.env.local` and open a known customer: the browser console lists every coverage lookup the app reads and its value.
2. Then one of:
   - **A lookup field** (e.g. `chc_knowntopartner`): add `{ reason: 'Partner', lookup: '_<logicalname>_value' }` to `contactCoverage` in `crmMapping.ts`. If the account (relationship group) has the same field, add it to `coverage` too.
   - **A subgrid of connections**: put the connection role's name in `coverageConnections.roleKeywords.Partner`. `contactCoverage` stays as it is.
   - **A subgrid of another table**: tell me its table and columns before writing code; `loadCoverage()` in `liveAdapters.ts` needs a new query.
3. Ask me whether the **previous lead partner** (`_chc_previousleadpartner_value`, still mapped to Partner) should stay. It's probably wrong for the same reason.
4. **Check:** for a customer whose CRM record has a lead partner, a relationship manager and a Known to Partner person, New meeting shows the lead partner as "Lead partner", the Known to Partner person as "Partner", and does **not** show the relationship manager.

## 2. "Must be free" is a checkbox

**Why.** Users found the pill confusing. Its label flipped between "Must be free" and "Can be busy", and it was filled in when the person could be busy. It wasn't clear whether the label was the current setting or what pressing it would do.

**What changed:**
- **New meeting (`NewMeetingPage.tsx`, `BusyToggle`):** each colleague has a checkbox labelled **Must be free**, ticked by default. Unticked means they're still invited, but their calendar doesn't decide the times. The tooltip says so with their name. The CSS is the `.must-free` class in `styles.css`.
- **What it means, in words:** the line beside "Three best times" now reads "Free for you and Priya · not checked: James".
- **Check calendars:** someone unticked who is busy shows "James is busy, but doesn't need to be free" with a tick, instead of a red warning.

## 3. Finding times: same data as Check calendars

**What users saw.** Check calendars showed everyone free, but the app offered fewer than three times, or none.

**Causes.** The three best times came from Outlook's *find meeting times*, while Check calendars used free/busy (`getSchedule`). *Find meeting times*:
- only returns times it's fully sure of, so one colleague whose calendar it couldn't read removed whole days without saying so;
- treats tentative entries as not free;
- uses each person's Outlook working hours (`ActivityDomain: 'Work'`) on top of ours;
- returned at most 8 times a day, and one failed day failed the whole search.

**What changed:**
- **`app/src/domain/freeSlots.ts` (new):** `freeSlotsFromBusy()` works out every half-hour start on weekdays within `config.workingDay` (09:00–17:30) where the meeting plus cleaning fits and overlaps nobody's busy time. Tested in `freeSlots.test.ts`.
- **`OutlookAvailability.freeSlots` (`liveAdapters.ts`):** reads everyone's free/busy with `getSchedule`, two weeks a call, and passes it to `freeSlotsFromBusy()`. If a calendar can't be read, it says whose and why: *"Couldn't read the calendar of …. Untick 'Must be free' for them to find times without it, or try again."*
- **Fallback:** *find meeting times* is now only used where `getSchedule` doesn't work in the tenant (the existing `useFindMeetingTimesDayFallback`). There it uses `ActivityDomain: 'Unrestricted'` and up to 20 times a day, and a failed day is skipped rather than failing everything.
- **`daySchedule`:** its `getSchedule` call is now a shared `schedules()` method.
- **New setting `config.tentativeIsBusy` (default `true`):** tentative entries, including other requests' holds, block a time. Set it to `false` to offer times over tentative entries.
- **Fewer than three times:** New meeting explains the rules: *"Only 2 times fit. Times are looked for on weekdays, 09:00–17:30, 75 minutes long (including 15 minutes for cleaning), at least two hours apart…"*.
- **Check calendars** shades the hours outside the working day ("Outside working hours: no times offered"), so a gap at 08:00 or 17:45 is no longer read as a missed time.

## Checks

1. `contactCoverage` no longer contains `_chc_relationshipmanager_value`.
2. New meeting shows a **Must be free** checkbox per colleague, ticked by default. Unticking it changes the line to "… · not checked: <name>", and the times no longer depend on that person.
3. `freeSlots.test.ts` passes: an empty day gives 09:00…16:00 for 75 minutes; back-to-back meetings leave the exact gap; weekends and the past are skipped.
4. **In live mode:**
   - with a colleague who is free all day, New meeting offers three times;
   - with a colleague whose calendar you can't read (e.g. an external address added as a colleague), it shows the "Couldn't read the calendar of …" error, and unticking "Must be free" for them clears it.

## To confirm in the POC (👤)

- **The partner:** which field, or which connection role, holds the *Known to Partner* person.
- **Tentative entries:** whether bankers expect them to block a time. Today they do. If they don't, set `tentativeIsBusy` to `false`.
- **The working day:** whether 09:00–17:30 is right for all offices.
