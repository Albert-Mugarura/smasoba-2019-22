# SMART FC — SMASOBA 2019/22 December Fund

A single-page site for **SMART FC**, the team of the **SMS Alumni Class of 2019/22**
at St. Mary's Seminary Virika. It presents the **5,000 UGX per month** contribution
plan to fund the December 2027 SMASOBA League, with a live calculator, a shareable
pledge message, and a transparent contributions tracker.

**Live site:** https://albert-mugarura.github.io/smasoba-2019-22/

Colours: white, black, dark blue.

---

## What's on the page

1. **The pitch** — why 5,000 UGX/month instead of a last-minute collection.
2. **The plan** — pledge tonight (Dec 2026), save Jan–Nov 2027, play SMASOBA in Dec 2027.
3. **Interactive calculator** — move the sliders or tap a class-size shortcut to show
   the projected fund during the meeting (e.g. 25 members × 5,000 × 12 = 1,500,000 UGX).
4. **Live SMART FC Fund Tracker** — total collected, member progress, payment ledger,
   month-by-month grid, and individual member cards. Calculated automatically from
   two CSV tables.
5. **"I'm In" pledge modal** — drafts a ready-to-paste WhatsApp/class-group message
   with the person's name and phone number.

---

## Quick edits (before or after the meeting)

Open `index.html` and edit the `CONFIG` block near the top of the `<script>`:

```js
const CONFIG = {
    groupName: "SMART FC — SMASOBA 2019/22",
    teamName: "SMART FC",
    school: "St. Mary's Seminary Virika",
    className: "SMS Alumni Class of 2019/22",
    monthly: 5000,
    currency: "UGX",
    groupStart: "2027-01",
    editionMonth: "2027-12",
    asOf: null,              // null = current month; or set "2027-03"
    membersUrl: "",          // optional published Google Sheet CSV
    paymentsUrl: "",         // optional published Google Sheet CSV
    whatsappNumber: ""       // optional treasurer number, e.g. "256772000000"
};
```

- Set `whatsappNumber` to the treasurer's number so "Send on WhatsApp" opens a chat
  directly with them. Leave blank to share to any WhatsApp chat/group.
- Change `monthly`, `groupStart` or `editionMonth` and the whole site recalculates.

Then commit and push:

```bash
git add index.html
git commit -m "Update SMART FC fund settings"
git push
```

GitHub Pages republishes within a minute.

---

## Updating the live tracker (Google Sheet, no coding each month)

The tracker reads two CSV tables: `Members` and `Payments`. By default it uses the
local files in `data/`. To let anyone on the committee add payments from their phone:

1. Create a Google Sheet named **SMART FC 2019/22 Fund**.
2. Tab 1: **Members**, header `Name | Role | Photo | Joined | Status | Monthly`
   - `Name` — required, must match the name used in Payments
   - `Role` — optional (Chairperson, Treasurer, Member…)
   - `Photo` — optional, currently unused but reserved for member photos
   - `Joined` — optional, `YYYY-MM` (defaults to `groupStart`)
   - `Status` — `Active` or `Future` (Future members are excluded from totals)
   - `Monthly` — optional override (defaults to 5,000)
3. Tab 2: **Payments**, header `Date | Member | Month | Amount`
   - Add one row per payment: `2027-01-05 | Albert Mugarura | 2027-01 | 5000`
   - You don't add rows for people who haven't paid — they show as not yet paid automatically.
   - Less than 5,000 shows as a part payment; paying more in one month also works.
4. Publish each tab as CSV: **File → Share → Publish to web** → select the tab →
   **Comma-separated values (.csv)** → **Publish** → copy the link. Do both tabs.
5. Paste the two links into `CONFIG.membersUrl` and `CONFIG.paymentsUrl` in `index.html`,
   commit and push.
6. Every month, just add rows to the **Payments** tab on your phone. The public page
   updates on its own.

Only people you share the sheet with can edit it. Publishing to web is read-only,
but anyone with the published link (or the website link) can see the figures — so
only publish information the class is happy to have visible to everyone.

If a live sheet fails to load, the page falls back to the last copy saved in the
visitor's browser and shows a notice instead of going blank.

---

## Files

```
index.html          entire site (HTML + CSS + JavaScript)
data/members.csv    class roster (header only until members are added)
data/payments.csv   contribution ledger (header only until payments start)
README.md           this guide
```

---

## Sharing it at the 10pm meeting

Send the link straight to the class group:

https://albert-mugarura.github.io/smasoba-2019-22/

During the meeting, open **See the Numbers** and tap `10 / 20 / 25 / 35 / 50 members`
to show what the December fund grows to at different turnouts, then tap **Count Me In**
to draft the pledge message live.
