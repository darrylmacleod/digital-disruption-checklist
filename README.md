# Digital Disruption Checklist: Interactive Companion

A single-file, offline web app that turns the Government of Canada's **Digital Disruption Checklist** into an interactive checklist. Each item includes expanded guidance and links to its sources.

> **Unofficial.** The app is built from the checklist published by the Canadian Centre for Cyber Security (December 2026). It is not affiliated with or endorsed by the Government of Canada. It gives general information, not professional advice.

## Quick start

1. Download `digital-disruption-checklist.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox or Safari) on a computer, phone or tablet.
3. Work through the checklist. Your progress saves automatically.

You don't need to install anything, create an account or have an Internet connection. Source links are the only part that needs a connection.

## Files

| File | Purpose |
|---|---|
| `digital-disruption-checklist.html` | The whole app: HTML, CSS, JavaScript and content in one file (about 100 KB) |
| `README.md` | This document |

## Features

### Checklist tab
- **All 40 items in 8 sections**, worded exactly as in the official PDF:
  1. Protect Your Technology (7)
  2. Prepare Your Finances (4)
  3. Make a Household Plan (5)
  4. Keep Essential Records Available (3)
  5. Be Ready for Scams and False Information (7)
  6. Test Your Preparedness (6)
  7. After a Digital Disruption (6)
  8. Emergency Preparedness Reminder (2)
- **Sub-items** (for example, the list of records to print) can be checked one at a time. Checking every sub-item checks the parent item, and checking the parent checks all its sub-items.
- **"Why and how" panel** on every item, with four parts:
  - *Why it matters*
  - *How to do it* (step-by-step instructions)
  - *Good to know* (tips and caveats)
  - *Sources* (links to the official pages the guidance comes from)
- **My notes**: a private notes box for each item. A 📝 marker shows which items have notes.
- **Search** covers item text, guidance and your notes. If a search term matches only the guidance, that item's panel opens automatically.
- **Hide completed**, **Expand all**, **Collapse all** and **Print**.

### Dashboard
- An overall progress ring and a progress bar for each section. Click a section name to jump to it.
- **Plan review tracker**: record when you last reviewed the plan and choose an interval (3, 6 or 12 months). A badge shows when the next review is due or how long it is overdue.

### During a disruption tab
A quick reference based on the Cyber Centre's "What to do during a disruption" advice (ITSAP.10.009). It covers understanding the situation, verifying information, being careful with money, keeping security on, keeping notes of offline work, and checking in on schedule.

An **"If the power is out too"** panel adds Canada.ca's power-outage advice: keeping the fridge and freezer closed (a full freezer keeps food frozen for 24 to 48 hours), generator and carbon monoxide safety, and saving phone battery.

### My plan tab
A fillable household plan you can print:
- Primary and backup out-of-area contacts
- Meeting places (near home and outside the neighbourhood), check-in times, a virtual meeting place, and a designated person to pick up children
- Important phone numbers (pre-filled categories; add or remove rows)
- Services you depend on, what happens if each one stops, and your backup
- Backup arrangements for people who rely on medical devices, medications, accessibility technologies or home care
- Official sources you trust
- Where records, the kit, cash and the offline backup drive are kept, and where the utility shut-offs and fire extinguishers are
- Where pets can stay in an emergency
- A safe-word confirmation checkbox (the safe word itself is never stored)

**Print wallet cards** prints two cut-out cards with your out-of-area contacts, meeting places, check-in times, child pick-up person and up to six key numbers, plus 911, the Anti-Fraud Centre and 7726.

### Disruption log tab
The Cyber Centre advises keeping a record of what you do during a disruption: documents you change, messages you send and transactions you make. This helps prevent duplicate actions and lost work when services reconnect. The log records:
- when it happened, filled in automatically by **+ Add entry (now)**;
- the type of action (payment or transfer, message, document, call, other);
- details and any reference or confirmation number;
- a **Verified** box to tick once you've confirmed the action after services return.

**Print log** prints your entries followed by blank rows, so you can keep a paper log when devices are down.

### Contacts & sources tab
Contacts checked against official pages on 18 December 2026 and re-checked on 25 December 2026. Phone numbers are tap-to-call on mobile.

| Contact | Number / channel |
|---|---|
| Emergency | 911 |
| Canadian Anti-Fraud Centre | 1-888-495-8501 (Mon to Fri, 10:00 am to 4:45 pm Eastern, closed on holidays). Online: reportcyberandfraud.canada.ca |
| Canadian Centre for Cyber Security | 1-833-CYBER-88 (1-833-292-3788), contact@cyber.gc.ca |
| Spam text messages | Forward to 7726 (free) |
| Canada Revenue Agency (identity fraud) | 1-800-959-8281 |
| Service Canada (identity fraud) | 1-800-622-6232 |
| Credit bureaus | Equifax (consumer.equifax.ca), TransUnion (transunion.ca) |

The tab also lists all 29 sources the app uses.

### Save, print & privacy tab
- **Export** saves everything (checks, notes, plan, review date) to a `.json` file. **Import** restores from that file.
- **Print** has four options here: *Checklist only*, *Checklist with full guidance* (includes your notes and the source URLs), *My plan* (a clean form, with placeholder text hidden), and *Wallet cards*. The disruption log prints from its own tab.
- **Reset everything** clears all data, after asking you to confirm.
- **Several tabs:** if the app is open in more than one tab, a change saved in one tab updates the others. A tab you are editing is never overwritten.

### Display
- Responsive layout for phones, tablets and desktops.
- Follows the system's dark mode setting automatically.
- Accessible: labelled controls, keyboard-navigable tabs (arrow keys, Home and End), visible focus outlines, and a skip link.

## Privacy and data storage

- The app **makes no network requests**. Nothing you enter leaves your device. (This was verified during testing.)
- Data is saved in the browser's `localStorage` under the key `ddc-companion-v1`. It is:
  - **specific to one browser on one device**, so use Export and Import to move it;
  - **not encrypted**, so anyone using the same browser profile can read it;
  - **erased if you clear site data**, so keep an exported copy.
- **Never enter** passwords, PINs, MFA codes, full account or card numbers, or your family safe word. The app reminds you of this in the plan and in each notes box.
- The export file and printouts contain your notes and plan in plain text. Store them as carefully as you would other personal records.
- In some browsers, storage is blocked for files opened directly from disk or in private mode. If that happens, the app tells you, and you can still use Export to keep your data.

## How the content was built and verified

- **Item wording:** every item and sub-item was checked automatically against the text extracted from the official PDF. All 40 matched, and the total equals the 40 checkboxes in the PDF.
- **Expanded guidance:** taken from the official sources cited under each item, mainly:
  - *Preparing for a digital disruption* (ITSAP.10.009), the Cyber Centre's companion guide to the checklist
  - Cyber Centre guidance on passphrases (ITSAP.30.032), password managers (ITSAP.30.025), MFA (ITSAP.30.030), updates (ITSAP.10.096), backups (ITSAP.40.002), identity theft (ITSAP.00.033), phishing (ITSAP.00.101), vishing (ITSAP.00.102), mis-, dis- and malinformation (ITSAP.00.300) and generative AI (ITSAP.00.041)
  - Canadian Anti-Fraud Centre reporting and victim guidance
  - Canada.ca pages on emergency kits, emergency preparedness, making an emergency plan, power outages and Alert Ready
  - ISED Canada's guide to creating an emergency telecommunications plan
  - Get Cyber Safe guidance on reporting spam texts to 7726
  - Vendor help pages for device-specific steps: Google Maps and Apple Maps offline maps, Microsoft BitLocker, and Mac drive encryption
- **Points to know:**
  - The checklist recommends a password manager. The Cyber Centre's password-manager guidance (ITSAP.30.025) adds that passwords for the most sensitive accounts, such as **banking and email**, should not be stored in one. The app shows this under that item.
  - The emergency-kit sub-items (for example, about 4 litres of water per person per day, and enough for at least 72 hours) come from Canada.ca's emergency kit guidance, not the checklist. The app labels them that way.
  - The checklist says to review "regularly" without setting an interval, so the review interval is your choice. ISED Canada recommends testing your plan and equipment at least once a year, and Canada.ca advises replacing kit items that can expire at least once a year.
  - Offline maps differ by app. Google Maps offline areas expire and, offline, give driving directions only. Apple Maps (iOS 17 or later) updates offline maps automatically and supports driving, walking, cycling and transit directions offline.
  - BitLocker isn't available on Windows Home. Encrypting a drive in the Mac Finder converts it to APFS.
  - A few details are still general knowledge and have no cited source: the Windows, macOS, iPhone and Android update menu paths (these vary by version), and the advice about authenticator apps working without a cell signal.
- **Testing:** in headless Chrome, all features were exercised: checking items, sub-item syncing, notes, search, hide-completed, the plan form, the review tracker, the disruption log, wallet cards, saving across a reload, loading data saved by the first version, and every print option. There were no script errors and no outbound requests. User input is always inserted as text, never as HTML.

## Change log

**25 December 2026**
- Re-checked every source. The checklist (PDF and web) and ITSAP.10.009 haven't changed since they were last modified on 15 December 2026. Contact numbers and Anti-Fraud Centre hours are unchanged.
- **Corrected** the offline-map steps for Google Maps and Apple Maps, with the differences between them. Replaced the encryption examples with Microsoft's and Apple's documented steps.
- **Expanded** guidance from Canada.ca's *Make an emergency plan* and *Power outages* pages and ISED's emergency telecommunications guide. This covers texting instead of calling, virtual meeting places, child pick-up, people living alone, medical alert programs, generator and carbon monoxide safety, chargers that don't need an outlet, corded and cordless phones, testing the plan at least once a year, utility shut-offs and pets.
- **Added:** the Disruption log tab, printable wallet cards, the "If the power is out too" panel, new My plan fields, and links to the web and French versions of the checklist.
- **Fixed:** with two tabs open, closing one could overwrite changes saved in the other. Each tab now saves only its own unsaved changes and picks up changes from other tabs.
- Data saved by the 18 December version loads without changes.

**18 December 2026**
- First release.

## Keeping it current

Phone numbers, hours and web addresses can change. Before you rely on a contact, confirm it on the official site linked in the app. To update the content, edit the `SOURCES`, `SECTIONS`, `DURING`, `DURING_POWER` and `CONTACTS` constants in the first `<script>` block of the HTML file. The app code in the second `<script>` block reads those constants and needs no changes.

## Source document

*Digital Disruption Checklist*, Government of Canada / Canadian Centre for Cyber Security, December 2026 (last modified 15 December 2026):
- PDF: https://www.cyber.gc.ca/sites/default/files/digital-disruption-checklist.pdf
- Web: https://www.cyber.gc.ca/en/guidance/digital-disruption-checklist
- French: https://www.cyber.gc.ca/fr/orientation/liste-verification-cas-perturbation-numerique

> Simple actions taken today can help your household remain safe, informed and resilient during a digital disruption.
