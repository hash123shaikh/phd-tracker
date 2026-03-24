# PhD Hunt Tracker 🎓

A beautiful, zero-dependency, single-file web app for tracking PhD applications and professor outreach — built to run directly on GitHub Pages.

**Live demo:** `https://hash123shaikh.github.io/phd-tracker/`

---

## What it tracks

### Professor Outreach *(Target: 50 professors over 5 weeks)*
| Field | Description |
|---|---|
| Professor Name | Full name and title |
| University | Institution name |
| Department | e.g. Radiation Oncology, Computer Science |
| Country | Location of the institution |
| Research Focus | Brief notes on their work |
| Email Address | Contact email |
| Profile / Scholar Link | Google Scholar, lab page, or university profile |
| Date Email Sent | When the initial outreach was sent |
| Follow-up 1 Due | Planned date for first follow-up |
| Follow-up 1 Sent | Actual date first follow-up was sent |
| Follow-up 2 Due | Planned date for second follow-up |
| Follow-up 2 Sent | Actual date second follow-up was sent |
| Response Date | When a reply was received |
| Status | Pending → Contacted → Follow-up 1 → Follow-up 2 → Replied → Interview → Rejected |

### PhD Applications *(Target: 15 positions over 5 weeks)*
| Field | Description |
|---|---|
| Position Name / University | Full title of the position |
| Deadline | Application deadline date |
| Contact Info | Supervisor email or application portal URL |
| Status | Pending → Applied → Interview → Offer → Rejected |

---

## Features

- **Follow-up alerts** — cards automatically flag overdue follow-ups in red, upcoming ones in amber
- **5-week plan** — Mar 24 to Apr 28, current week highlighted automatically
- **Progress bars** — per-week progress toward weekly targets (10 outreach / 3 applications)
- **Status dashboard** — live counts of total outreach, applications, active follow-ups due, and interviews
- **Drawer editor** — click any entry to open a full slide-in panel with all fields
- **Export / Import JSON** — back up your data and sync across devices
- **localStorage persistence** — data saves in the browser automatically
- **Fully responsive** — works on mobile and desktop
- **Zero dependencies** — single HTML file, no build step, no frameworks

---

## Getting started

### Deploy to GitHub Pages (recommended)

```bash
# 1. Create a new repo on GitHub named "phd-tracker"

# 2. Clone it
git clone https://github.com/hash123shaikh/phd-tracker.git
cd phd-tracker

# 3. Add the file
cp /path/to/index.html .

# 4. Push
git add index.html
git commit -m "Initial commit: PhD Hunt Tracker"
git push origin main
```

Then go to your repo on GitHub:
**Settings → Pages → Source → Deploy from branch → main → / (root) → Save**

Your tracker will be live at:
```
https://hash123shaikh.github.io/phd-tracker/
```

---

### Run locally

Just open `index.html` in any browser — no server needed.

```bash
open index.html       # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

---

## Syncing between devices

Since data lives in `localStorage`, it is per-browser. To sync between your phone and laptop:

1. Click **↓ Export** on one device — downloads a `phd_hunt_backup_YYYY-MM-DD.json` file
2. Open the tracker on the other device
3. Click **↑ Import** and select the JSON file

---

## Weekly plan

| Week | Dates | Outreach Target | Applications Target |
|---|---|---|---|
| Week 1 | Mar 24 – Mar 30 | 10 professors | 3 positions |
| Week 2 | Mar 31 – Apr 6 | 10 professors | 3 positions |
| Week 3 | Apr 7 – Apr 13 | 10 professors | 3 positions |
| Week 4 | Apr 14 – Apr 20 | 10 professors | 3 positions |
| Week 5 | Apr 21 – Apr 28 | 10 professors | 3 positions |
| **Total** | **5 weeks** | **50 professors** | **15 positions** |

---

## Status guide

### Outreach statuses
| Status | Meaning |
|---|---|
| Pending | Added but email not yet sent |
| Contacted | Initial email sent |
| Follow-up 1 | First follow-up sent |
| Follow-up 2 | Second follow-up sent |
| Replied | Professor responded |
| Interview | Interview scheduled or completed |
| Rejected | No opportunity at this time |

### Application statuses
| Status | Meaning |
|---|---|
| Pending | Not yet submitted |
| Applied | Application submitted |
| Interview | Interview stage |
| Offer | Offer received |
| Rejected | Application unsuccessful |

---

## Tech stack

- **HTML / CSS / Vanilla JS** — no frameworks, no build tools
- **Google Fonts** — Cormorant Garamond + Outfit
- **localStorage** — for persistent data storage
- **GitHub Pages** — for hosting

---

*Built for the 5-week PhD hunt sprint: 24 March – 28 April 2025*  
*Hasan Shaikh · QIRAIL, Department of Radiation Oncology, Christian Medical College Vellore*  
*[github.com/hash123shaikh](https://github.com/hash123shaikh)*
