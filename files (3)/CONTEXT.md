# B2 ILP Guide — Project Context
> Hand this file to Claude Code along with the `ilp-guide/` folder to pick up exactly where we left off.
> **Status: COMPLETE — all phases built. Ready for maintenance, content updates, and future enhancements.**

---

## What This Project Is

A self-contained interactive best-practices guide for the B2 Internal Leads Program (ILP). Two-role platform (Advisor + Admin). Delivered as a single standalone HTML file with all CSS, JS, and content embedded. No build step, no backend, no login required.

**Current version:** v2.0.0  
**Live hosting:** Netlify (drag-and-drop `ilp-guide-standalone.html` renamed to `index.html`)

---

## Architecture

Single-page application using hash-based routing. All content is plain JS objects on `window.B2Guide`. The renderer (`js/render.js`) converts content blocks to HTML. `js/app.js` handles routing, nav, and page rendering. `js/search.js` handles client-side full-text search.

---

## File Structure

```
ilp-guide/
├── index.html                    ← dev shell
├── README.md
├── CONTEXT.md                    ← this file
├── css/styles.css                ← full design system
├── css/print.css                 ← print overrides
├── js/app.js                     ← router, nav, all page renderers
├── js/render.js                  ← block → HTML (paragraph, script, objection, doDont, callout, list, checklist, timeline)
├── js/search.js                  ← client-side search engine (role-aware, no backend)
├── js/placeholders.js            ← [Your Name]/[Firm Name] fill system
├── js/clipboard.js               ← copy-to-clipboard
├── js/progress.js                ← mark-as-reviewed + progress bar
├── content/sections.js           ← advisor + admin section definitions
└── content/pages/
    ├── overview.js               ← Advisor: Get Oriented 1/2
    ├── principles.js             ← Advisor: Get Oriented 2/2
    ├── find-leads.js             ← Advisor: Find & Prep 1/3
    ├── prep-for-call.js          ← Advisor: Find & Prep 2/3
    ├── outreach-cadence.js       ← Advisor: Find & Prep 3/3 (TIMELINE block)
    ├── opening.js                ← Advisor: Make the Call 1/6
    ├── position-value.js         ← Advisor: Make the Call 2/6
    ├── full-script.js            ← Advisor: Make the Call 3/6
    ├── haven-script.js           ← Advisor: Make the Call 4/6 (Haven pilot, ref MM202905-316005)
    ├── voicemail.js              ← Advisor: Make the Call 5/6
    ├── email.js                  ← Advisor: Make the Call 6/6
    ├── objections.js             ← Advisor: Handle Objections (5 cards)
    ├── using-b2-tools.js         ← Advisor: Run the Review
    ├── logging-activity.js       ← Advisor: Log & Follow Up 1/4
    ├── status-updates.js         ← Advisor: Log & Follow Up 2/4
    ├── dashboards.js             ← Advisor: Log & Follow Up 3/4
    ├── leaderboards.js           ← Advisor: Log & Follow Up 4/4
    ├── admin-intro.js            ← Admin: Getting Started 1/2
    ├── admin-homepage.js         ← Admin: Getting Started 2/2
    ├── admin-programs-overview.js← Admin: Programs 1/2
    ├── admin-create-program.js   ← Admin: Programs 2/2
    ├── admin-filter-leads.js     ← Admin: Lead Management 1/2
    ├── admin-manager-tools.js    ← Admin: Lead Management 2/2
    ├── admin-leaderboard.js      ← Admin: Team Oversight 1/3
    ├── admin-weekly-emails.js    ← Admin: Team Oversight 2/3
    └── admin-logging-oversight.js← Admin: Team Oversight 3/3
```

---

## Brand System

| Token | Hex | Role |
|---|---|---|
| `--b2-navy` | `#002C3D` | Primary |
| `--b2-teal` | `#057E8A` | Secondary — CTAs |
| `--b2-seafoam` | `#51B1A9` | Accent — script block left border (signature motif) |
| `--b2-mint` | `#9BCDCA` | Tint |
| `--b2-charcoal` | `#54585A` | Body text |

Font: `"Neue Haas Grotesk Display Pro", "Helvetica Neue", "Inter", system-ui, sans-serif`

---

## Content Model

```js
window.B2Guide.pages['page-id'] = {
  id, section, order, title, intro, blocks, complianceNote, relatedPages, lastReviewed
};
```

**Block types:** `paragraph` `script` `objection` `doDont` `callout` `list` `checklist` `timeline`  
**Callout variants:** `info` `warning` `compliance`  
**Placeholders:** `[Your Name]` `[Firm Name]` `[Title]` `[Phone Number]` `[Client First Name]`

**Timeline block structure:**
```js
{ type: 'timeline', phases: [{ label, window, description, days: [{ day, actions:[{type,label}], note, tip }] }] }
```
Action types: `call` `voicemail` `email` `log`

---

## Routing

| Hash | Renders |
|---|---|
| `#splash` / no hash + no role | Splash chooser |
| `#home` / `#advisor` | Advisor home |
| `#admin` | Admin home |
| `#section/[id]` | Advisor section hub |
| `#admin-section/[id]` | Admin section hub |
| `#page/[id]` | Advisor content page |
| `#admin-page/[id]` | Admin content page |
| `#quick-reference` | Auto-generates from all script blocks |
| `#coaching-checklist` | Printable manager checklist |
| `#about` | About page |

Role stored in `localStorage` as `b2guide_role` → `'advisor'` or `'admin'`

---

## Key Systems

**Render cache:** Home pages cached in memory after first render. Cleared on role switch. Prevents slow re-renders on return navigation.

**Loading state:** Spinner shown one frame before uncached heavy renders.

**Search (js/search.js):** Client-side only. Builds index from `B2Guide.pages` at first open. Role-aware — advisor searches advisor pages, admin searches admin pages. Triggered by Search button in nav. Panel slides in from right.

**Placeholders (js/placeholders.js):** `[Your Name]` etc auto-fills in script blocks. Saved to localStorage. Settings via "My Details" panel in nav (advisor mode only).

**Progress (js/progress.js):** Mark-as-reviewed per page. localStorage persistence. Progress bar on advisor home.

---

## How to Build the Standalone

Run from the `ilp-guide/` root:

```python
import base64, os, re

def read(path):
    with open(path) as f: return f.read()

sections_js = read('content/sections.js')

# Advisor pages
tour_order = []
for m in re.findall(r"pages:\s*\[(.*?)\]", sections_js, re.DOTALL):
    ids = re.findall(r"'([a-z][a-z0-9-]+)'", m)
    tour_order.extend([i for i in ids if not i.startswith('admin')])

# Admin pages
admin_order = []
for m in re.findall(r"pages:\s*\[(.*?)\]", sections_js, re.DOTALL):
    ids = re.findall(r"'([a-z][a-z0-9-]+)'", m)
    admin_order.extend([i for i in ids if i.startswith('admin')])

# Load logo
with open('assets/logos/b2-logo.png','rb') as f:
    logo = 'data:image/png;base64,' + base64.b64encode(f.read()).decode()

# Patch logo references in app.js
app_js = read('js/app.js')
app_p = app_js.replace("'src', 'assets/logos/b2-logo.png'", f"'src', '{logo}'")\
              .replace('src="assets/logos/b2-logo.png"', f'src="{logo}"')

# Assemble and write to ilp-guide-standalone.html
```

Script load order in HTML: sections.js → all page files → clipboard.js → placeholders.js → progress.js → render.js → search.js → app.js

---

## Compliance Rules

- Every script-containing page: `callout--compliance` block + `complianceNote` in footer
- Objection page: elevated compliance callout at top
- No client-specific data, policy values, or advisor performance data in content
- Global footer: "For internal use only · Not investment, tax, or legal advice · Content owner: B2"
- Report-an-issue mailto: `support@getB2.com`
- Haven script ref: MM202905-316005

---

## Possible Future Enhancements (not built)

- Dark mode toggle
- Practice/drill mode for objection cards (flashcard style)
- Multi-language scaffolding
- Analytics on page views (anonymous)
- B2 platform embed via iframe or postMessage API
- SSO if guide goes behind B2 auth

---

## Support

Content owner: B2 | support@getB2.com | Review cadence: Quarterly | v2.0.0
