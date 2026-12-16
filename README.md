# The Three Healthies

A gamified family healthy-eating PWA for Dad, Mom, and Son. Log food, earn XP, unlock badges, and compete on the leaderboard — all from a single HTML file.

---

## Live App

- **New UI:** `index.html`
- **Classic UI:** `index-v1.html` (same data, older layout — accessible via "Switch to Classic UI" link)

Both UIs share the same Firebase Firestore document (`t3h/gaurvaidya_fam_2026`).

---

## Tech Stack

| Layer | Choice |
|---|---|
| App | Single-file vanilla HTML/CSS/JS (no framework) |
| Storage | Firebase Firestore (compat SDK v10.7.1) + localStorage |
| Cache key | `t3h_v1` in localStorage |
| Hosting | Static file (GitHub Pages / any static host) |
| PWA | Manifest + service worker ready |

---

## Game Mechanics

### Food Categories (8 total)
Fruits, Green Vegetables, Other Vegetables, Protein, Grains & Carbs, Dairy, Nuts & Seeds, Water

Each category logs +XP when ticked. Superfoods within a category give a bonus.

### Bonus Missions (8 total)
No Junk Food, No Sugary Drinks, Exercise, Mindful Eating, Water (extra), Egg / Egg Prep, + custom

Each mission gives +10 XP when ticked.

### Virat Mode 🏏
Triggered when all of these are logged in a single day:
- Fruits ✅ Green Veg ✅ Protein ✅ Nuts & Seeds ✅ Water ✅
- No Junk Food ✅ No Sugary Drinks ✅

**Reward:** +50 XP + India cricket jersey SVG celebration overlay

### Messi Mode ⚽
Triggered when all of these are logged in a single day:
- Fruits ✅ Green Veg ✅ Water ✅
- Egg / Egg Prep ✅ No Junk Food ✅ No Sugary Drinks ✅

**Reward:** +50 XP + Argentina jersey SVG celebration overlay

Both modes can trigger on the same day.

### Levels (10 total)
Seedling → Sprout → Sapling → Grower → Bloomer → Nourisher → Vitalist → Champion → Master → Legend

### Badges (22 total)
Grouped by: consistency streaks, category streaks, category totals, variety, missions, Virat count, XP milestones.

---

## UI Structure (New UI)

| Tab | Description |
|---|---|
| **Home** | Family hero cards with circular XP progress rings. Tap a card → inline category quick-log. Tap "⭐ Bonus Missions" → bottom sheet to tick missions. |
| **Log** | Full log view: member tabs, 2-col category tiles, XP level progress bar, expandable missions section. |
| **Board** | Leaderboard with weekly/monthly/all-time toggle. Shows streak 🔥, 🏏 Virat count, ⚽ Messi count per member. |
| **Profile** | Member selector + two sub-tabs: Badges (with progress bars) and History (calendar heatmap with day-erase). |

---

## Data Erase

Profile → History → tap any day with XP → red outline appears → confirmation panel → **Erase**. Erases that member's data for that day and recalculates all stats from remaining history.

---

## Firebase Integration

### Firestore (primary store)
- Document: `t3h/gaurvaidya_fam_2026`
- Realtime listener (`onSnapshot`) keeps all tabs live

### Mission Clock RTDB (secondary push)
When Virat or Messi mode fires, the app writes achievement flags to the **mission-clock** Firebase Realtime Database:

```
/health/YYYY-MM-DD/Dad   → { virat: true, messi: false }
/health/YYYY-MM-DD/Mom   → { virat: true, messi: true }
/health/YYYY-MM-DD/Son   → { virat: false, messi: false }
```

The wall clock (ProjectMingle) reads this each morning and displays yesterday's champions.

RTDB URL constant in `index.html`:
```javascript
const MC_RTDB = 'https://mission-clock-default-rtdb.asia-southeast1.firebasedatabase.app';
```

---

## Project Structure

```
HealthCompetition/
├── index.html          New UI (production)
├── index-v1.html       Classic UI fallback
└── three-healthies/    Unused Next.js scaffold (ignore)
```

---

## Switching Between UIs

- New UI footer → "Switch to Classic UI" → opens `index-v1.html`
- Classic UI → "Switch to New UI" → opens `index.html`
- Data is identical — both read/write the same Firestore document
