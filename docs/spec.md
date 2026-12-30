# Accountable MVP specification

## Resolved concerns

1. **Cascade deletion:** Before deletion, the confirmation dialog shows the exact counts and names of linked contacts, deals, and activities that will be removed. Deletion runs as one database transaction: it either removes the selected record and all listed linked records, or removes nothing and reports the error. Deleting an organization cascades to its contacts, deals, and their activities; deleting a contact or deal cascades to its linked activities.
2. **Stage probabilities:** The fixed usual probabilities are New 10%, Qualified 25%, Proposal 50%, Negotiation 75%, Won 100%, and Lost 0%. They live in one backend stage configuration used by deal creation, stage changes, pipeline totals, and dashboard calculations. Editing a deal's probability is allowed; that manual value remains until the deal changes stage, when the new stage probability replaces it.
3. **Deal relationships:** The deal form requires an organization first, then limits the main-contact selector to contacts belonging to that organization. A deal cannot be saved without both relationships. If an organization is changed while editing, the current main contact is cleared when it no longer belongs to the selected organization and must be selected again.
4. **Dashboard and persistence defaults:** The won-deals charts show the current month plus the previous 11 calendar months. Pipeline totals use all currently open deals. Recent activity shows the 10 newest items, and follow-ups show all overdue items plus items due in the next 30 days. The local SQLite database is stored at `backend/data/accountable.db`; the API remains the only access path, and `npm run seed` replaces that file's data with the sample dataset.

## Product scope

Accountable is a local, light-mode sales CRM for one B2B account executive. It runs on the user's computer, works without an internet connection, persists changes in local SQLite, and starts with realistic sample data. The MVP has five sections:

- Dashboard
- Organizations
- Contacts
- Deals
- Pipeline

The MVP excludes authentication, multiple users, dark mode, phone layouts, AI, external communications and calendar integrations, non-USD currencies, custom reports, tags, custom fields, configurable stages, and import/export.

## Functional requirements

### Shared behavior

- Every table has search, sortable columns, create, edit, and delete actions.
- Delete always asks for confirmation and explains the linked records that will also be deleted.
- Duplicate records are allowed.
- Required values are validated before submission. Optional fields may be blank.
- Dates, times, overdue checks, and month boundaries use IST (UTC+05:30).
- Changes remain after refresh and application restart.
- `npm run seed` restores the sample dataset.
- The app opens on the Dashboard with sample data when the database is new.

### Organizations

- List organizations with searchable, sortable rows.
- Create, edit, and delete organizations.
- Organization name is required; website, industry, and notes are optional.
- Organization details show linked contacts and deals.

### Contacts

- List contacts with searchable, sortable rows and a status filter.
- Status values are Lead, Qualified, and Customer.
- Create, edit, and delete contacts.
- Name, organization, and status are required; email, phone, and job title are optional.
- Contact details show the organization and a newest-first activity timeline.

### Deals

- List deals with searchable, sortable rows and columns for stage, value, probability, and close date.
- Create, edit, and delete deals.
- Name, organization, main contact, stage, and value are required.
- Stage values are fixed and ordered: New, Qualified, Proposal, Negotiation, Won, Lost.
- A deal has a probability of close and an expected or actual close date.
- A stage change applies that stage's usual probability. A manually set probability is preserved until the next stage change.
- Changing to Won or Lost does not invent a close date; the user enters it manually.
- Open deals past their expected close date are visibly marked as late.
- Deal details show linked organization, main contact, and a newest-first activity timeline.

### Pipeline

- Show deals as draggable cards in one column per fixed stage.
- Moving a card between columns changes its stage and probability immediately.
- Moving a card within a column persists its position, including when moved above or below its former position.
- A new deal created from a column starts in that stage and is placed at the top of the column.
- Show total value and expected revenue for all open deals, plus the same figures per column.
- Expected revenue is deal value multiplied by probability of close.
- Recalculate totals immediately after a card move or deal edit.
- Mark late deals on both the board and the deals list.

### Activities and follow-ups

- Log a note, call, or email from a contact or deal.
- An activity may relate to a contact, a deal, or both, but must relate to at least one.
- Type, description, and activity date are required. Follow-up date and completion state are optional.
- Activities can be edited and deleted.
- Show activities newest first in relevant timelines.
- A follow-up appears on the Dashboard as upcoming or overdue until marked done.
- Automatically create a timeline and recent-activity entry when a deal changes stage, including Won and Lost.

### Dashboard

- Land on the Dashboard after startup.
- Show month-by-month won deals and won revenue.
- Show open pipeline value and expected revenue.
- Show a value funnel by stage.
- Show recent activity.
- Show upcoming and overdue follow-ups.
- Include at least a line chart, a bar chart, and a visual pipeline summary.
- Recalculate all figures from current data, including after a deal is won or a follow-up is added.

## Data design

The backend owns the canonical data model in SQLite through SQLAlchemy Core. The frontend uses the JSON API and does not access the database directly.

### Entities

| Entity | Required fields | Optional fields and relationships |
| --- | --- | --- |
| Organization | name | website, industry, notes; has many contacts and deals |
| Contact | name, organization, status | email, phone, job title; belongs to one organization |
| Deal | name, organization, main contact, stage, value | probability, expected/actual close date, position; belongs to one organization and one main contact |
| Activity | type, description, occurred-at, contact or deal link | follow-up date, done; may link to both a contact and a deal |

Use stable IDs for all records. Store money as a numeric value in US dollars. Store timestamps with an explicit timezone-aware representation or a documented UTC representation and convert at the API/UI boundary to IST. Store pipeline position per deal so ordering survives reloads.

### Relationships and deletion

- Organization → Contacts and Deals: one-to-many.
- Organization → Activities indirectly through its contacts and deals.
- Contact → Deals: a contact can be the main contact for many deals.
- Contact and Deal → Activities: either or both can be linked.
- Cascade deletion follows the intent: deleting a record deletes its linked records. The API should return the affected-record summary so the confirmation dialog can state the impact before deletion.

### System-generated events

Stage changes create an activity/event containing the previous and new stage, timestamp, and related deal. These events feed both the deal timeline and Dashboard recent activity.

## API design

Use REST-style JSON endpoints behind the local FastAPI server. Keep list responses consistent so tables can share search, sorting, and pagination behavior if pagination is added later.

Suggested resources:

- `GET/POST /api/organizations`
- `GET/PATCH/DELETE /api/organizations/{id}`
- `GET/POST /api/contacts`
- `GET/PATCH/DELETE /api/contacts/{id}`
- `GET/POST /api/deals`
- `GET/PATCH/DELETE /api/deals/{id}`
- `GET/POST /api/activities`
- `GET/PATCH/DELETE /api/activities/{id}`
- `GET/PATCH /api/deals/{id}/position` or an equivalent deal update for pipeline moves
- `GET /api/dashboard`
- `POST /api/seed` for the documented reset command

Validate required fields and relationships on the backend as well as in the UI. A failed mutation returns a clear, field-level error without partially applying the change. Pipeline moves should update stage, probability, position, and the generated stage event in one transaction.

## Frontend design

Use React and TypeScript in the Vite frontend. Use mature, well-supported libraries for tables, charts, and drag-and-drop rather than hand-rolled equivalents.

### App shell

- A persistent desktop-oriented sidebar or top navigation exposes the five sections.
- The active section is clear, and the page title and primary action are consistent on every screen.
- The Dashboard is the default route.
- Use responsive behavior for laptop and desktop widths; phone layout is out of scope.

### Brand system

- Page background: `#F0F4F5`.
- Cards and panels: white, rounded, with no outlines or single-edge borders.
- Primary ink: Midnight `#073B4C`.
- Use Sea Green `#06D6A0`, Marigold `#FFC145`, and Coral `#F78C6B` for the three-part visual hierarchy such as stage groups or chart series.
- Use Cerulean `#118AB2` for information and Raspberry `#EF476F` for alerts such as overdue items, with readable text contrast.
- Use Instrument Sans for headings and body copy, Instrument Serif only for an accent tagline or quote, and JetBrains Mono for numbers, currency figures, and identifiers.
- Keep labels plain and short. Always show a currency symbol and currency for money.
- Avoid gradients and decorative borders. Visual hierarchy should come from spacing, type, color, and rounded surfaces.

### Screen patterns

- Tables share a common toolbar with search, filters where applicable, a create button, and sortable headings.
- Detail pages use a clear summary area followed by related records and the timeline.
- Forms use labeled fields, inline validation, sensible defaults, and a clear save/cancel path.
- Destructive confirmation dialogs show exactly what will be deleted.
- Empty states explain what is missing and provide a relevant create action.
- Loading and error states are explicit and do not leave blank panels.

### Dashboard composition

Use a balanced grid of white rounded cards:

- KPI cards for won revenue, open pipeline, expected revenue, and follow-ups.
- A line chart for month-by-month won revenue.
- A bar chart for won deals by month.
- A horizontal funnel or stacked stage visualization for open deal value.
- Recent activity and follow-up panels with clear overdue treatment.

Charts must use the same API values as the KPI cards and provide readable labels, tooltips, and empty-data handling.

### Pipeline composition

- A horizontally scrollable board suited to desktop widths.
- Each column has a stage header, open-deal count, total value, and expected revenue.
- Cards show deal name, organization, value, probability, expected close date, and a late indicator where relevant.
- Drag feedback makes the destination clear without relying on color alone.
- After a successful drop, update the card, column totals, and timeline activity without a full page reload. On failure, restore the prior position and show an error.

## Persistence, commands, and testing

- `npm run dev` starts the backend and frontend together.
- `npm run seed` resets the local database to realistic sample data.
- `npm test` runs frontend unit tests, backend unit tests, and browser end-to-end tests.
- Tests use a separate database and must not alter the user's local data.
- Cover CRUD validation and persistence, cascade deletion confirmation, status filtering, calculations, stage event generation, follow-ups, pipeline ordering, seed reset, and Dashboard accuracy.
- The final acceptance pass uses a real browser end to end and checks each screen visually and the browser console for errors.

## Acceptance checklist

- A non-technical user can start the app with one documented command and sees sample data on every screen.
- CRUD, search, sorting, filtering, validation, confirmation, persistence, and reset work for the in-scope records.
- Pipeline stage changes, probability updates, ordering, totals, and late indicators work after refresh.
- Activities, stage events, timelines, and follow-ups appear in the correct places and order.
- Dashboard figures match the underlying records.
- The UI follows the brand system and is sharp, modern, professional, and usable on a laptop or desktop.
- The browser-based end-to-end walkthrough completes with no console errors.
