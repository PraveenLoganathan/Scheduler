# Handover: replace the repository with this package (3 December 2026)

This package is the **whole project**: the app, the flows, the Dataverse setup and the scripts. It replaces your repository's code in one go. **It replaces every earlier handover** (`HANDOVER-2026-11-03` through `HANDOVER-2026-12-03`, including `12-01b`). Don't apply those, and don't look for them.

**Not included: the CRM files.** They hold the bank's CRM table and column names, so they stay in your repository and Copilot keeps your copies (see *Your CRM files* below). The package won't build until they're back in place; the steps below do that.

## What's in this version

It's your 13 October version of the app (**Book a set time**, Duration, Other times, Review and book, photos) with everything since then added:

- **The scheduler (service account) does the booking**, for both *Propose 3 times* and *Book an agreed time*. Its mailbox is the watched mailbox (`mailboxMode: personal`). It owns the flows and their connections.
- **The proposal email is sent by the app from the banker's mailbox**, with a *reply by* date. Each time button opens a pre-written 1:1 reply to the watched mailbox; there's no booking web page any more.
- **Rooms:** the banker no longer chooses a room, and rooms aren't held. Times are only offered when at least one office room is free (**Room free**, or **1 room left** in amber), and the booking takes the first free room. *Book an agreed time* checks rooms too and offers the **nearest free times** when there's a clash.
- **One customer email address**, with clear errors for no address, an address that isn't valid, and CRM not responding.
- **Must be free** is a checkbox for each colleague.
- **Check calendars** shows people only, the meeting and the cleaning time, and how many rooms are free.
- **15 minutes are added for cleaning** to every meeting; the screens say so.
- **CRM is written by the app as the banker** (temporary). The banker gets a Teams card or email with *Open in app*, and a *CRM reminder* flow nudges again until CRM is updated.
- **Watch booked meetings:** front of house moving a meeting to another room, or a room accepting or declining, is picked up.
- **Removed:** the room picker and room holds (13 Oct), the reply-mode switch and booking page (`captureReplyLink`), and `inspectTrigger`.

`README.md` has the details. 198 tests pass; the typecheck, the app build and the flow build are clean (with the CRM files in place).

## Your CRM files

These are **not** in the package. Copilot restores them from your `main` branch.

| File | What this package needs from it | Changed since 13 Oct? |
|---|---|---|
| `app/src/data/live/crmMapping.ts` | `export const CrmMapping` with the keys `contacts`, `users`, `customers`, `coverage`, `contactCoverage`, `coverageConnections`, `defaultTimeZone`, `appointmentMeetingType` | **One fix**, see *Partner fix* below |
| `app/src/data/live/crmCustomers.ts` | `export class CrmCustomers implements CustomerDirectory`, constructor `(crm: DataverseConnector)` | **New file.** It's your `CrmCustomers` class, moved out of `liveAdapters.ts` unchanged |
| `app/src/data/live/crmAppointments.ts` | `export class LiveCrmAppointments implements CrmAppointments` (constructor `(crm: DataverseConnector)`), `export class NoCrm implements CrmAppointments`, `export const CRM_MEETING_TYPE` | **Added 24 Nov.** Keep yours if you have it; otherwise see below |
| `platform/src/flows/crmAppointment.ts` | `crmAppointmentOnBooked`, `crmAppointmentOnCancelled`, `CRM_MEETING_TYPE`, `crm` | No |
| `platform/src/flows/testData.ts` | `TestDataOptions`, `seedTestCustomers`, `cleanTestCustomers`, `TEST_CUSTOMERS` | No |
| `platform/src/cli/checkCrmAppointment.ts`, `inspectAppointment.ts`, `findCustomerWithPlan.ts`, `inspectRelationshipPlan.ts`, `inspectPlanLink.ts` | Nothing imports them (developer tools run with `tsx`) | No |

**Moving `CrmCustomers`.**
1. In `main`, `CrmCustomers` sits in `app/src/data/live/liveAdapters.ts`, from `type Row = Record<string, unknown>;` down to the comment *"The generated Office 365 Outlook service"*.
2. Move that block, unchanged, into `app/src/data/live/crmCustomers.ts`, under this header:

```ts
/**
 * Customers from CRM (Dataverse), read as the signed-in banker. Column and table
 * names come from ./crmMapping.ts. This file and crmMapping.ts are specific to
 * the bank's CRM and are kept out of the shared package.
 */
import { config } from '../../config';
import type { CustomerDetail, CustomerEmail } from '../../domain/types';
import { displayName, firstOf } from '../../lib/format';
import type { CustomerDirectory } from '../ports';
import { CrmMapping as M } from './crmMapping';
import type { DataverseConnector } from './dataverseConnector';
```

The package's `liveAdapters.ts` no longer contains `CrmCustomers`, and `app/src/data/index.tsx` imports it from `./live/crmCustomers`.

**If you don't have `crmAppointments.ts`** (you skipped the 24 Nov handover), Copilot writes it. It mirrors `platform/src/flows/crmAppointment.ts`, which already holds the same CRM names, but uses the app's `DataverseConnector` (`list`, `create`, `update`) as the signed-in banker.
- **`create(a: CrmAppointmentInput)`:**
  1. Refuse a contact id that isn't a GUID.
  2. Find the contact's latest relationship plan, the same way the flow does.
  3. Look up the CRM meeting type value for `a.meetingType` in `stringmaps`, falling back to `CRM_MEETING_TYPE`, then to General.
  4. Create the `appointments` row: subject, `scheduledstart`, `scheduledend`, location, description, meeting type, `regardingobjectid_contact_appointment@odata.bind`, and the plan binding when a plan is found.
  5. Return `activityid`.
- **`cancel(id)`:** set `statecode` 2 and `statuscode` 4.
- **`NoCrm`:** `enabled = false`; `create` throws *"No CRM org is configured (VITE_CRM_ORG_URL)."*; `cancel` does nothing.
- **When to stop:** if any name isn't in `crmAppointment.ts` or `crmMapping.ts`, Copilot stops and asks you.

**Partner fix (reported 1 Dec): the relationship manager was showing as Partner.**
1. In `crmMapping.ts`, under `contactCoverage`, delete the `{ reason: 'Partner', lookup: … }` entry whose lookup is the relationship manager column. Keep the lead partner and the other partner entry.
2. Add a TODO saying that *Partner* must come from the *Known to Partner* section of the contact form.
3. To find the field behind it, open the contact form's designer, or set `VITE_DEBUG_CRM_COVERAGE=true`, which logs every coverage lookup the app reads to the browser console.
4. Add the field as `{ reason: 'Partner', lookup: '_<logicalname>_value' }`. If that section is a subgrid of connections, put its role name in `coverageConnections.roleKeywords.Partner` instead.
5. Copilot asks you for the field; it doesn't guess.

## Kick-off prompt for Copilot

Unzip the package into a folder **outside** your repository (for example `Downloads/Scheduler-2026-12-03-full`). Then open your repository in VS Code, start a Copilot **agent mode** chat and paste this, with the path filled in:

> I'm replacing this repository's code with a complete package at `<PATH TO UNZIPPED PACKAGE>`. Read its `HANDOVER.md` first; it replaces every earlier handover, so ignore any other `HANDOVER-*.md`. Work on a new branch and stop where I say.
> 1. Check `git status` is clean (if not, stop and tell me). Run `git switch main`, `git pull`, then `git switch -c replace-2026-12-03`.
> 2. Run `git rm -r -q .`. This removes tracked files only; ignored files (`pbs.config.json`, `app/.env.local`, `app/src/generated/`, `app/.power/`, `app/power.config.json`, `SETUP_LOG.md`, `node_modules`) stay. Don't delete anything else.
> 3. Copy everything from the package folder into the repository root, including hidden files such as `.gitignore` and `.nvmrc`.
> 4. Restore my own files from `main`: `git checkout main -- app/src/data/live/crmMapping.ts platform/src/flows/crmAppointment.ts platform/src/flows/testData.ts platform/src/cli/checkCrmAppointment.ts platform/src/cli/inspectAppointment.ts platform/src/cli/findCustomerWithPlan.ts platform/src/cli/inspectRelationshipPlan.ts platform/src/cli/inspectPlanLink.ts`, plus `app/src/data/live/crmAppointments.ts` and `.github/` if they exist in `main`. If a file in that list doesn't exist in `main`, tell me.
> 5. Create `app/src/data/live/crmCustomers.ts` from the `CrmCustomers` class in `main`'s `app/src/data/live/liveAdapters.ts`, as *Moving CrmCustomers* in `HANDOVER.md` says. Don't change the class.
> 6. If `crmAppointments.ts` wasn't in `main`, write it as `HANDOVER.md` describes, using only names already in `crmAppointment.ts` and `crmMapping.ts`; ask me for anything missing.
> 7. Apply the *Partner fix* in `crmMapping.ts`: remove the relationship manager entry, add the TODO, and ask me for the *Known to Partner* field rather than guessing.
> 8. Run `npm ci`, `npm test` (expect 198 passing), `npm run typecheck`, `npm run build` and `npm run flows:build`. Fix only import or type errors in the CRM files; if anything else fails, stop and show me.
> 9. Compare with `main`: `git diff --stat main` and `git diff main --name-status`. List every file that is in `main` but not on this branch, and any function or screen that `main` has that this branch doesn't. These deletions are expected: `captureReplyLink.ts`, `inspectTrigger.ts`, the room picker (`meetingRooms`, `VITE_ROOM_LIST`, *Room name*), `replyMode`. Explain anything else.
> 10. Commit on the branch with a message starting `Replace with full package 2026-12-03`, then **stop** and give me the comparison from step 9. Don't push, merge, deploy, run `setup:dataverse`, `flows:deploy`, `flows:verify` or `envvar:set`, or delete anything in the environment until I say so.
>
> Rules: flows are changed only in `platform/src/flows/` (never in the designer). Never commit `pbs.config.json`, `app/.env.local`, `app/src/generated/`, `app/.power/` or `app/power.config.json`. Don't record ids or secrets in `SETUP_LOG.md`. Stop and ask for sign-ins, connections, admin rights, real email addresses and CRM column names.

## After you've reviewed the branch: deploy as the service account

Do these in the POC environment, signed in as the **service account**. They're README *Switching to the service account* and steps 2–6. Copilot asks before each command that changes the environment.

1. 👤 **Connections, as the service account.** Create Dataverse, Office 365 Outlook and Microsoft Teams (`shared_commondataserviceforapps`, `shared_office365`, `shared_teams`). Put the three ids in `pbs.config.json` under `connections`.
   - Delete any connection reference you made by hand in the maker portal (for example the test one), so no flow can be bound to it. `setup:dataverse` creates and binds `pbs_dataverse`, `pbs_outlook` and `pbs_teams`.
2. 👤 **`pbs.config.json`:**
   - `"mailboxMode": "personal"`;
   - `pbs_ReplyMailbox` = the service account's address;
   - `pbs_RoomCandidates` = the office's room mailboxes, semicolon-separated;
   - `pbs_ReplyWindowDays` (default 5).
3. **`npm run setup:dataverse`** (as the service account). It adds what's new since 13 Oct: *Reply by*, *CRM update pending*, *Room response* and the `pbs_ReplyWindowDays` variable. It relabels *Response token* to *Reply reference value*. Columns from the 13 Oct room picker (*Room name*, *Reply buttons*) and the old link variables are no longer used: leave them, don't delete them.
4. **`npm run flows:verify`**, then **`npm run flows:deploy`** (as the service account, so it owns the flows). The deploy also removes the old booking-page flows if they exist.
5. 👤 **The app.** In `app/.env.local`, set:
   - `VITE_REPLY_MAILBOX` = the service account's address;
   - `VITE_ROOM_CANDIDATES` = the same list as `pbs_RoomCandidates`;
   - `VITE_REPLY_WINDOW_DAYS` = the same as `pbs_ReplyWindowDays`.

   Remove `VITE_ROOM_LIST` if it's there. Then `npm run build` and `pa app push`, and set `pbs_AppUrl` to the app's URL if it changed.
6. **Bankers' connections.** The app sends the proposal from each banker's own mailbox with their own Office 365 Outlook connection; they consent the first time they open it. Nothing to set up centrally.
7. **Check.** In Power Automate, every *PBS -* flow shows the service account as owner. Then run README section 3, tests 1–7.

## What Copilot will ask you for

| # | What | How |
|---|---|---|
| 1 | Sign in to the Power Apps CLI and the scripts, as the service account | `pa auth login`; `az login` or the device code |
| 2 | Three connection ids | Dataverse, Office 365 Outlook and Teams, created as the service account |
| 3 | Room mailboxes | The office's rooms, in the order to try; they must auto-accept, and bankers must be able to see their free/busy |
| 4 | The service account's address | For `pbs_ReplyMailbox` and `VITE_REPLY_MAILBOX` |
| 5 | The *Known to Partner* field | For the Partner fix |
| 6 | Front of house rights | Edit (delegate) access to the service account's calendar, so they can move a meeting to another room |
| 7 | CRM rights for bankers | Create and write on Appointment, and read on Contact, Relationship Plan and Meeting Type; the app writes the Appointment in their name |

## What's in the box

| Path | What |
|---|---|
| `shared/` | Schema, statuses, time ranking, reply rules, reply-by date, the branded email template |
| `platform/src/flows/` | The flows as TypeScript, plus a linter (`crmAppointment.ts` and `testData.ts` come from your repository) |
| `platform/src/cli/` | `doctor`, `setup:dataverse`, `flows:verify`, `flows:deploy`, `envvar:set`, `data:archive` |
| `app/` | The code app: Tracker, New meeting (Propose 3 times, Book an agreed time), Check calendars, Review email, Review and book. `npm run dev` runs it on sample data. The customers *Pemberton Trust* and *Grace Lindqvist* show the email address errors |

**Status:** 198 automated tests pass, and the New meeting, Check calendars and Review and book screens have been checked in a browser with sample data. Nothing in this package has run against your tenant yet.
