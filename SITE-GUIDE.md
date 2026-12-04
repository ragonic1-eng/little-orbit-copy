# Little Orbit: a guide to every part of the site

This guide explains what each part of the Little Orbit screen is for, what it does, and which piece of code runs it. Use the names in **bold** and the `id` / `.class` names when you ask for a change. For example: "On the activity card (`.activity`), move the **Details** button to the top."

It was written by reading the code. Where the older docs (README, DEPLOY) disagree with the code, the code wins, and the difference is noted.

How to read references: `app.js:210` means file `app.js`, line 210. Most code files keep a whole function on one long line, so a single line number often covers a whole feature. `index.html` has only 7 lines: line 2 is the header, line 3 is the trip caption, line 4 is the sharing bar and day tabs, line 5 is the idea library, line 6 is the planner and map, and line 7 holds every dialog, the toast, the phone toolbar and the script list.

> **Note on storage names.** This copy of the app saves under names that start with `little-orbit-copy-…` and `orbit-copy-pending-…` (commit "Make an independent copy of Little Orbit"). The original site used the same names without `copy-`, for example `little-orbit-v1`. That is why this copy doesn't share saved plans or remembered shared trips with the original on the same browser.

---

## Contents

1. [Page layout, top to bottom](#1-page-layout-top-to-bottom)
2. [Dialogs and pop-up panels](#2-dialogs-and-pop-up-panels)
3. [What's on an activity card](#3-whats-on-an-activity-card)
4. [Data: the trip file and what the browser stores](#4-data-the-trip-file-and-what-the-browser-stores)
5. [Online features and what each one needs](#5-online-features-and-what-each-one-needs)
6. [Driver view and privacy.html](#6-driver-view-driverhtml-and-privacyhtml)
7. [Phone vs desktop](#7-phone-vs-desktop)
8. [Every outside website the app contacts](#8-every-outside-website-the-app-contacts)
9. [Things noticed while reading the code](#9-things-noticed-while-reading-the-code)

---

## 1. Page layout, top to bottom

On a wide screen (1200 px or more) the page has three columns under the header: the **idea library** on the left, the **planner** in the middle and the **map** on the right. Narrower screens drop the map column. Phones stack everything in one column. See section 7.

### 1.1 Header (`<header>`, index.html:2)

| Element | What you see | What it does | Code |
|---|---|---|---|
| `.brand` link | "✧ little orbit" | Reloads the home page (`./`). | index.html:2 |
| `.brand-caption`, `.avatar` | "BIG MEMORIES. LITTLE MOMENTS.", an "A ♥" bubble | **Hidden** by CSS. They are in the page but never show. | style.css:2 |
| `details.trip-options` | **Trip options** (a drop-down) | Opens a small menu with the items below. It closes when you click elsewhere or press Esc. | app.js:459-460 |
| `#saveStatus` | "● Saved on this device", "Syncing…", "● Shared · saved", "Saved locally · sync pending", "Changes need review", "Not saved — export your trip", "Shared trip not loaded" | Shows whether your latest change is saved, and where. | app.js:19, collaboration.js:30-49 |
| `#share` | **♡ Share trip** (purple) | Opens the **Share dialog** (2.6). It waits until the trip has loaded. | collaboration.js:44 |
| `#export` | **↗ Export trip** | Downloads the whole plan as `taiwan-together.json`. | app.js:227 |
| `#import` + hidden `#file` | **Import** | Lets you pick a Little Orbit JSON file (2 MB at most). It checks the file, then replaces the whole plan. **Undo** brings the old plan back. | app.js:228 |
| `#soundToggle` | **🔊 Sounds on** / **🔈 Sounds off** | Turns the small sound effects on or off on this device. | sounds.js:43-44, 59 |
| `#dayBudget` (phones only) | **Day timing & budget** | On phones (740 px or narrower) this section is moved into Trip options. On wider screens it sits in the planner (1.7). | app.js:451-452 |

### 1.2 Trip caption row (`.trip-caption-row`, index.html:3)

| Element | What you see | What it does | Code |
|---|---|---|---|
| `.trip-caption` | "Taiwan · 7–13 December 2026" | Fixed text. | index.html:3 |
| `#driverView` | **Driver view · 司機** | Opens `driver.html` in a new tab. It adds the private shared-trip part of the address (`#room=…&key=…`), so the driver sees the live shared trip. See section 6. | app.js:474 |

The hero block (`.intro`: "Taiwan, *together.*", the moon art and trip tags) and the how-to strip (`.how-to`, with its **Browse ideas ↓** button `#jumpLibrary`) are in the page but **hidden** by CSS (style.css:2). The button's code still exists (app.js:205).

### 1.3 Shared-trip status bar (`#collaborationPanel`, index.html:4)

Hidden until a shared trip is opened. After that it shows one line of status in `#collaborationStatus`, such as "Opening your shared trip…", "Saving your changes to the shared trip…", "● Shared trip · up to date", or an error. It turns orange (`data-state=error`) on problems. Code: collaboration.js:4.

When your partner saved a different change at the same time, the bar says so and shows two buttons (`#conflictActions`):

- **Export my unsynced edits** (`#backupDraft`): downloads your version, the same as Export trip. Code: collaboration.js:48.
- **Load latest shared plan** (`#loadLatest`): first saves your version on this device as a recovery copy (`little-orbit-copy-unsynced-backup`), then loads your partner's version. Code: collaboration.js:49.

### 1.4 Day tabs (`#days`, index.html:4)

Seven buttons (`.day-tab`), one per day: "DAY 1 · MON", the date, the region, and "N activities · total time". Breathing-room cards are not counted. Clicking a tab shows that day, and the choice is remembered on the device. Built in app.js:69; click handler app.js:207.

While you drag a card, the tabs become drop targets: let go over a tab to move the card to the end of that day (app.js:392-394). On phones the region and count lines are hidden and the tabs scroll sideways (style.css:17).

### 1.5 Idea library: "Browse activity ideas" (`<aside>` → `details#ideaCollection`, index.html:5)

A fold-out list of ready-made activities you can copy into any day. It starts open on computers and closed on phones (app.js:377).

| Element | What you see | What it does | Code |
|---|---|---|---|
| summary | **Browse activity ideas** | Opens or closes the library. | index.html:5 |
| `.aside-heading` | "Your little collection ✧" | Title (hidden on phones). | |
| `#search` | "Find an activity…" | Filters ideas by words in the title or notes as you type. | app.js:108-109, 208 |
| `#filters` | Chips: **✧ Everything**, **♧ Kids & play**, **♨ Food & treats**, **☾ Stay & unwind**, **➤ Getting around**, **♧ Shopping**, **☁ Breathing room** | Shows only one type. The **Breathing room** chip always shows "No matching ideas", because breaks are never in the library. | app.js:108, 208 |
| `#libraryCount` | "37 IDEAS" | How many ideas match. | app.js:109 |
| `#library` → `.idea` | A coloured row with icon, title, type and length, plus a **＋** button | **＋** adds a copy at the end of the selected day. On a computer you can also drag the row onto the timeline. The confirmation offers **View activity** and **Undo**. | app.js:206, 209, 212-213 |
| `.tip` | "☽ A little breathing room…" | Fixed advice text. | |

**Where ideas come from.** The library always lists the activities in the bundled **`trip.json`**, not your current plan (app.js:109 reads `original`). Deleting a card from your plan does not remove it from the library.

### 1.6 Day header (`.day-heading`, index.html:6)

| Element | What you see | What it does | Code |
|---|---|---|---|
| `#dayDate` | "DAY 2 · TUESDAY, 8 DECEMBER" | Date line (hidden on phones). | app.js:72 |
| `#dayTitle` | e.g. "Strawberries, swans & the mountains" | The day's `name`. | app.js:72 |
| `#dayRegion` | "⌖ Taoyuan → Dahu → Puli → Cingjing" | The day's `region`. | app.js:72 |
| `#dayDriving` | "🚗 About 2 h 10 min of driving between mapped stops · 1 drive doesn't fit **Fix it**" | Total drive time between stops that have a map point. **Fix it** / **Fix all** adds or lengthens drive time where the gap is too short (drive + 10 min, rounded up to 5), as one undoable change. Hidden when no two stops are mapped. | map.js:134-138, 142-158 |
| `#dayGuides` | **✦ Get Orbit's guides for N places today** | Asks Orbit to write a family guide for every place on this day that doesn't have one yet. Needs a trusted shared trip (section 5). | places.js:458-481 |
| `#new` | **＋ Add activity** | Opens the empty **activity editor** (2.1). Hidden on phones, which use the bottom toolbar instead. | app.js:214 |

### 1.7 "Day timing & budget" (`details#dayBudget`, index.html:6)

Closed by default (app.js:375). The summary line (`#budgetSummary`) shows "08:30–22:00 · 9h 15m planned".

| Element | What it does | Code |
|---|---|---|
| `#remaining` | "Xh of breathing room", or a red "Xh over your day". | app.js:73 |
| `#budgetBar` | A bar split into colours by activity type. Hover over a colour to see its total. | app.js:74 |
| `#start` **Day starts** / `#end` **Wrap up by** | Change the day's start and wrap-up times. If wrap-up is not after the start, an error offers **Fix wrap-up**. Changing **Day starts** moves every card, because card times are counted forward from the day start (see 4.2). | app.js:224 |
| `#planned` | "Xh planned" | app.js:73 |
| `#fit` **Make it fit ✧** | If the day runs past wrap-up, shortens every card that is **not** travel or hotel, breathing room included, 5 minutes at a time and never below 15 minutes. Undoable. If there isn't enough slack, it says so and offers **Adjust wrap-up**. | app.js:225 |
| "All activity times: UTC+8 · 24-hour clock" | Fixed text. | |
| `#fadePast` **Fade cards after their finish time** | When ticked, cards whose finish time has passed turn grey. Remembered on the device. | app.js:326-329 |

### 1.8 Now / Up next panel (`#livePlan`, index.html:6)

Shown only while something on the selected day is happening now, or when the selected day is today in Taiwan time. It shows the Taiwan clock (`#tripClock`), then one of:

- "Now · *activity*" with time left
- "Up next · *activity*" with "starts in…"
- "On the way · 🚗 to *place*" with arrival time, while a drive is under way
- "This day's scheduled activities have ended"

The **Show activity ↓** button (`#jumpCurrent`) scrolls to that card. The panel refreshes every 15 seconds and whenever you come back to the tab. Code: app.js:295-325, 330-331.

### 1.9 Banners above the timeline

| Banner | When it appears | Buttons | Code |
|---|---|---|---|
| **Schedule update** `#scheduleUpdate` | When `trip.json` has a `scheduleUpdate` whose `version` is newer than your plan's `scheduleVersion`. Today `trip.json` offers version 2 for "8–12 Dec". | **Apply new schedule** replaces only the listed days with the new versions from `trip.json` (other days stay as they are), syncs to the shared trip and can be undone. **Not now** hides it for this browser session. | app.js:237-249 |
| **Travel tidy-up** `#travelTidy` | When your plan's `travelTidy` is below 1 and there is something to tidy. Examples: split "Leave home → Changi" into Home → drive → drop-off → walk; show the EVA flight as a ✈️ travel row; add evening Taoyuan drives; fix 13 Dec card types; rename "From x to x" drives. | A **Review the changes** list with tick boxes. **Apply selected** tries the changes on a copy first, then applies them as one undoable change for everyone on the shared trip. **Not now** hides it for this session. | tidy.js:17-79 |
| **Conflict** | Shown in the shared-trip status bar (1.3), not here. | | collaboration.js:32 |

`seed-trip.json` already has `scheduleVersion: 2` and `travelTidy: 1`, so a device that starts from the seed sees neither banner.

### 1.10 Tip line (`#dragGuide`)

"Tip: drag ⠿ to reorder · tap ⌄ to see details and actions", with a **✕**. Pressing ✕ hides it for good on this device. Code: app.js:477-478.

### 1.11 Timeline (`#timeline`)

The selected day's cards, in order. Built by `render()` (app.js:75) and `compactCard()` (app.js:107). Card anatomy is in section 3.

| Element | What it does | Code |
|---|---|---|
| `.add-earlier` **＋ Add an earlier activity** (top) | Opens the editor with a start time one hour before the day starts. Hidden on phones. | app.js:76 |
| `.insert-here` **＋ Add here · HH:MM** (under a card) | Opens the editor with the start time set to straight after that card. It only shows while that card's **Details** is open. | app.js:107, 210; style.css:7 |
| `#addBottom` **＋ A little more adventure? Add a card** | Opens an empty editor. Hidden on phones. | app.js:214 |
| `.day-footer` with `#undo` **↶ Undo** | Undoes the last change. Up to 40 steps are kept, but only until the page reloads. Hidden on phones; the bottom toolbar has its own Undo. | app.js:53, 226 |
| Empty day | "Add your first activity to start the day." | app.js:75 |

**Travel rows between cards.** Plain drives and walks are not shown as cards. They become a small line inside the card **before** them, for example "🚗 **45m** to Changi Airport T3 · leave 12:40" (`.travel-line`, app.js:100-106). On the day's first card, any travel before it appears as "to get here". Clicking the line opens the editor titled **Edit travel time**, with a **🗑 Remove travel time** button (app.js:119, 210). Flights still show as their own slim card with a ✈️ (style.css:273-290).

The map code adds route-check text under these lines: "Route check: 45 min drive · 31 km **Route ↗**". If no travel time is planned between two mapped stops, it adds a "🚗 … to *place*" line instead. If the gap is too short, it says "Needs ~X with parking and the kids; only Y planned" and offers **＋ Add X drive** or **Make it X**. Code: map.js:115-133. **Route ↗** opens Google Maps driving directions.

### 1.12 Map (`#mapPanel` and the `#mapToggle` button, index.html:6)

On screens 1200 px or wider the map is always visible as a sticky right-hand column. On narrower screens a floating **🗺 Map** button (`#mapToggle`) opens it full screen, and **✕** (`#mapClose`) or Esc closes it. Code: map.js:265-268; style.css:143-171.

| Element | What it does | Code |
|---|---|---|
| `#mapTitle` | "Day N · day name". | map.js:199 |
| `#mapAdd` **⌕ Add a place to this day…** | Closes the map sheet and opens the activity editor with the place search focused. | map.js:269 |
| `#mapOptimise` **✦ Optimise route · save ~X** | Shown only when a shorter order exists. It only reorders runs of play and shopping stops; meals, hotels, drives and the day's first stop stay put. It opens `#mapSuggestion` with the new order, **Use this order** (one undoable change) and **Keep mine**. | map.js:162-180, 270-274 |
| `#map` (Leaflet) | Numbered pins in visit order, coloured by activity type, joined by the driving route (solid; dashed when only estimated). Flights are drawn as a pink dotted arc with a ✈️ marker and airport codes (SIN, TPE). Tapping a pin shows the time, place, description, opening hours, **Show in plan** and **Google Maps ↗**. | map.js:187-223 |
| `#mapEmpty` | "No stops on the map for this day yet…" | map.js:220 |
| `#mapUnpinned` | "Not on the map yet (N)", with a **⌖ title** button per card. Each button opens the editor's place search, pre-filled from the card. | map.js:200-201, 282; places.js:483-487 |

Other map behaviour:

- Clicking the body of a card (not its buttons) flies the map to that stop (map.js:246-249).
- On narrower screens, cards that are on the map get a **📍 Map** button inside **Details**, which opens the map sheet at that stop (map.js:251-261). It is hidden on wide screens (style.css:327).
- A card without a place gets a "guessed" pin if its title looks like a real place name. The guess is dropped if it is more than 80 km from the day's confirmed stops (map.js:48-65, 84-85).

### 1.13 "Ask me!" Orbit chat (`#orbitPal` and `#orbitChat`, added by orbit-chat.js:19-22)

| Element | What it does | Code |
|---|---|---|
| `#orbitPal` | A floating grey donkey button, bottom right. On the first visit an **Ask me!** bubble (`#orbitPalHint`) shows for 9 seconds. Clicking plays a "hee-haw" and opens the chat. It moves up out of the way of messages, and hides while the map sheet is open. | orbit-chat.js:24-35; style.css:182, 225 |
| `#orbitChat` header | "Orbit · Your trip helper · always asks before changes", **↺** new chat (`#orbitChatClear`), **✕** close. | orbit-chat.js:36-38 |
| Intro message | A greeting, three starter buttons ("Show all our hotels on a map", "What's fun near our next stop?", "Any rainy-day ideas for today?") and a **What I remember ↗** link to `orbit-knowledge.md` on GitHub. | orbit-chat.js:7-8, 98 |
| `#orbitChatInput` + **➤** | Sends your question. Enter sends; Shift+Enter makes a new line. | orbit-chat.js:39-41, 53-75 |
| Replies | Text; an optional mini-map with numbered pins (★ for suggestions); a list of suggested places, each with **Map ↗** and **Add** (Add asks Orbit to add that place); memory notes ("🐾 Remembered: …" with **Undo**); and suggested plan changes with **Apply changes** / **Not now**. After applying, an **Undo** shows while that change is still the latest one. | orbit-chat.js:97-140, 162-173 |
| Errors | A "what happened / why / try" block with **Try again**. | problems.js:27-37 |

The chat keeps the last 30 messages for this browser tab only (sessionStorage, orbit-chat.js:10-11). Nothing Orbit suggests changes the plan until you tap **Apply changes**, and all the changes go in as one undoable step. They are tried on a copy first (orbit-chat.js:162-173).

### 1.14 Toasts (`#toast`, index.html:7)

The pop-up message in the bottom-right corner, or above the toolbar on phones. Green "✓" messages disappear after 6.5 seconds; red "!" error messages stay until you close them. Messages can carry buttons such as **Undo**, **View activity**, **View day** and **Export backup**. Hovering or focusing the message pauses the timer. Code: app.js:9-18, 338-340.

Messages also appear when you go offline or come back online (app.js:480-481).

### 1.15 Phone toolbar (`nav.mobile-actions`, index.html:7; only at 740 px or narrower)

The save status line (`#mobileSaveStatus`, a copy of `#saveStatus`) and three buttons:

- **◷ Now / next** (`#mobileNow`): jumps to the current or next card.
- **＋ Add activity** (`#mobileAdd`): opens the editor.
- **↶ Undo** (`#mobileUndo`): undoes the last change.

Code: app.js:368-370, 454-458.

### 1.16 Footer

"Made for your family's own little orbit." plus `#storageMode`. That reads "Saved on this device · Share trip to plan together", or "Private shared trip · changes sync between your devices" once a shared trip is open (collaboration.js:30).

---

## 2. Dialogs and pop-up panels

All dialogs are in index.html line 7.

### 2.1 Activity editor (`dialog#editor`)

Opens from **Add activity**, **Edit**, the underlined start time on a card, **Add here**, a travel line, **Add your notes**, **Add a place / Change place**, or the map's **Add a place**. It opens via `openEditor()` (app.js:117-133) and `orbitPlaces.open()` (places.js:422-427). The title is "Add an activity", "Edit activity" or "Edit travel time". **✕** (`#cancel`) closes it.

`#activityError` at the top shows form errors, and sometimes a **Show suggested times** button (app.js:54-63).

**Step 1 · Where to?** (`#placeFields`)

| Field / button | Purpose | Code |
|---|---|---|
| `#placeCountry` (Taiwan / Singapore / Anywhere) | Limits place search to that area. It is set to Singapore automatically when the card title mentions Changi or Singapore. | places.js:5, 426, 440 |
| `#orbitStatus` "✦ Orbit is off here…" + **Turn on Orbit** (`#orbitTurnOn`) | Shown when the page wasn't opened from a shared-trip link. The button closes the editor and opens the Share dialog. | places.js:407, 424 |
| `#placeQuery` | Search box ("e.g. Taipei Zoo or 飛牛牧場"). Suggestions appear after 3 characters and a 0.35 s pause. Arrow keys and Enter work. | places.js:205-218, 430-437 |
| `#placeResults` | Suggestions from the bundled catalogue (`places.json`), then Google Maps (trusted shared trip) or Photon/OpenStreetMap (otherwise), then loose guesses under "Not an exact match — check before choosing". The last two options are always **Find "…" with Orbit** and **Enter the details yourself**. | places.js:168-191, 438 |
| `#placeMessage` | Status and problem messages, with a **Try again** button when it might help. | places.js:160-166 |
| `details#placeManual` "Can't find it? Enter the details yourself" | **Place name**, **Address**, **Short description**, **Booking or venue link (optional)**, then **Use this place**. | places.js:441-448 |
| Credit line | "Search by Google Maps · routes by OSRM · map © OpenStreetMap" | index.html:7 |
| `#placeSelected` | After choosing: a "Selected place" card (name, Chinese name, photo, rating, description, Orbit's guide, address, phone, opening hours, tickets & booking, **Open in Google Maps**, booking or website links, **Sources & more**). Buttons: **Change**, **Remove**, **Edit details**, **✦ Research with Orbit**. | places.js:411-419; place-core.js:21-26 |
| `#orbitLoading` overlay | "Getting *place* ready…" with ticking steps: pin on map / Google details → travel times → Orbit research → family guide → plan check. **Skip — I'll fill it in myself** stops waiting and keeps whatever is already filled in. | places.js:147-153, 251-287 |

**Step 2 · What & when**

| Field | Purpose | Code |
|---|---|---|
| `#orbitFilled` | "✦ Filled in for you: Chinese name for the driver, activity type, visit length… **Review**". Orbit only fills fields you haven't touched. **Review** opens "Your notes & more". | places.js:221-248 |
| `#title` **Activity name** | Required, up to 150 characters. Filled from the place name if empty. | app.js:58-59; places.js:254 |
| `#activityDay` **Which day?** | Changing it moves the start time to the first free gap on that day. | app.js:197 |
| `#activityStart` **Starts at** + `#inputTimePreview` | The start time, with an "8:30 AM · local time (UTC+8)" read-back. | app.js:203, 468 |
| **How long?** `#durationLess` **−15**, `#duration` (minutes), `#durationMore` **+15** | The length, from 1 to 1440 minutes. | app.js:470-472 |
| `#durationPresets` **15 min / 30 min / 40 min / 1 hour / 1½ hours** | Quick choices. | app.js:471 |
| `#durationWords` | "1 hour 30 minutes · finishes 10:00 AM". | app.js:463-469 |

**Step 3 · Does it fit your day?**

| Element | Purpose | Code |
|---|---|---|
| `#scheduleHint` | "8 Dec · 10:00–11:30. There's room for this in your day." It warns if the card runs past wrap-up or overlaps another card. | app.js:159-196 |
| `#scheduleActions` | After an overlap: **Start after this activity · HH:MM** and **Insert before it · HH:MM**. | app.js:186-193 |
| `#journey` | "From *previous stop*… / ● this place / Then to *next stop*…", with distance, drive time, free time and a fit badge (✓ / ! / ✕) plus a **Route ↗** link. If the drive doesn't fit, a drive card is added automatically ("🚗 X drive before this stop ✕"). **＋ Add a X drive** adds one by hand; **✕** removes it. | places.js:313-379 |
| `#orbitAdvice` | **✦ Ask Orbit if this fits**, then Orbit's verdict: "Looks good", "Tight but doable" or "Not recommended", with reasons and one suggestion. If you change the time or place afterwards it is marked out of date, with **Re-check with Orbit**. | places.js:382-408 |
| `#nextActivity` | "After *X* / Up next · *Y* / 11:30 · straight after this activity". | app.js:176-181 |

**Your notes & more** (`details#activityExtras`, marked Optional)

| Field | Purpose |
|---|---|
| `#notes` **Your notes** | Free text for the family. Orbit never writes here; its research goes in the place guide. |
| `#driverTitle` **Chinese name for driver** | Shown in Driver view instead of the English title. |
| `#driverNotes` **Chinese driver notes** | Shown in Driver view instead of your notes. |
| `#category` **Activity type** | One of the six types (3.3). |
| `#placeBefore` **Place before another activity** | Pick a card; the start time becomes that card's start, and that card moves later (app.js:198-202). |
| `#optional` **Optional / backup idea** | Marks the card optional (3.4). |

**Footer**

- **🗑 Delete** (`#activityDelete`, edit mode only): closes the editor and opens the Delete dialog (app.js:505).
- **Cancel** (`#activityCancel`).
- **Add activity ✦** / **Save changes ✦** (`#saveActivity`): checks the form, places the card at the chosen time, adds any drive cards, and saves as one undoable change (app.js:214-223).

How placing a card at a time works (app.js:134-158):

- Starting exactly at an existing card's start puts the new card in front of it, and later cards shift.
- Starting inside a breathing-room gap splits the gap.
- Starting inside a real activity is refused, with a suggestion.
- Starting before the day's start moves the day's start earlier.
- When you edit a card, its old slot first becomes breathing room. That way changing only the notes doesn't move later cards.

### 2.2 Reminder ("branch") editor (`dialog#branchEditor`)

Opens from **＋ Reminder** in a card's Details, or **Edit** on an existing reminder. Code: app.js:266-290.

| Field | Purpose |
|---|---|
| `#branchParent` | "Attached to *card title*". |
| `#branchType` | **Booking / reservation**, **Things to bring**, **Things to prepare** or **Special note**. |
| `#branchTitle` | Required, up to 150 characters. |
| `#branchNotes` **Details** | Free text. |
| `#branchUrl` **Link (optional)** | Must start with http:// or https://. |
| `#branchDone` | The tick-box label depends on the type: **Booked / confirmed**, **Packed / ready**, **Prepared** or **Reviewed**. |
| **Cancel** / ✕ / **Save branch ✦** | Saving is undoable. There is a limit of 100 reminders per card. |

A booking reminder is only a note. It does not book anything.

### 2.3 Delete dialog (`dialog#deleteDialog`)

Title: "Delete "*title*"?". It shows the time slot, including any drive to the card. Under **What should happen to its time?** you choose one of:

- **☁️ Leave it as free time** (default): later cards keep their times.
- **⬆ Give it to "*card before*"**: the card before gets longer.
- **⬇ Give it to "*card after*"**: the card after starts earlier.
- **⏩ Move everything after it earlier**.

Then **Keep it** or **🗑 Delete**. The drive leading to the stop is deleted with it. Undoable. Code: app.js:487-514.

### 2.4 Move dialog (`dialog#moveEditor`)

Opens from **↗ Move**, or by tapping (not dragging) the **⠿ Drag** handle. Code: app.js:343-366.

| Field | Purpose |
|---|---|
| `#moveCardName` | The card being moved. |
| `#moveDay` **Which day?** | The destination day. |
| `#movePosition` **Where in the day?** | "Before *X*", or "At the end of the day". |
| `#movePreview` | "Day 3 · 10:00–11:30 · 1h 30m. Up next: …" It warns if the move pushes the day past wrap-up. |
| **Cancel** / ✕ / **Move activity** | The card keeps its notes, reminders and the drive leading to it. Undoable. |

### 2.5 Card-level shortcuts that act like small dialogs

- **Move to day…** drop-down (`.move-select`, desktop only): sends the card to the end of another day, with a **View day** link in the confirmation (app.js:211).
- The day-level **Fix it** and **Optimise route** panels, described in 1.6 and 1.12.

### 2.6 Share dialog (`dialog#shareEditor`)

Opens from **♡ Share trip**. Code: collaboration.js:44-49, 66.

| Element | Purpose |
|---|---|
| Heading "Plan together, wherever you are" | Plus an explanation of the link and syncing. |
| `#shareStatus` | "Create a shared copy of the plan currently on this device." or "Your private editing link is ready." |
| **Create shared trip** (`#createShare`) | Uploads the current plan to Supabase and gets back a trip id and a 64-character key. It puts them in the address (`#room=…&key=…`) and remembers them on this device. While working it reads "Creating shared trip…"; after a failure, "Try creating shared trip". |
| `#shareLink` **Private edit link** | Read-only text box with the full link. |
| **Copy link for your wife** (`#copyShare`) | Copies the link. If copying is blocked, it asks you to select and copy by hand. |
| **Stop opening it automatically on this device** (`#forgetShare`) | Forgets the remembered trip and reloads with `#local`, showing this device's own plan. |
| **✕** (`#shareClose`) | Closes the dialog. |

**Anyone with the link can view and edit the trip.** A new shared trip can't use Orbit or Google Maps until the owner marks it trusted (section 5).

### 2.7 Orbit chat panel

Described in 1.13.

---

## 3. What's on an activity card

Each card is a `.timeline-row` holding an `article.activity`, built in `compactCard()` (app.js:107). The card's colour comes from its type: the left border is the type's colour and the background is a pale "paper" version.

### 3.1 Always visible

| Part | What it is | What it does |
|---|---|---|
| **Start** (`.card-start`) | Big start time, underlined. Shows "Next day" if it is after midnight. | Opens the editor (`data-action="edit"`). |
| **Finish** | Big finish time. | — |
| **Duration** (`.timing-duration`) | e.g. "1h 30m". | — |
| Title (`h3`) | The activity name. | Clicking the card body shows it on the map. |
| **⠿ Drag** handle (`.drag-handle`) | Top right. | Drag with a finger, pen or mouse to reorder; a line shows where it will land, and dropping on a day tab moves it to that day. A plain tap opens the Move dialog. Esc or letting go outside cancels. (app.js:380-449) |
| Status (`.activity-status`) | "Now · 20m remaining" or "Up next". Only shown on the current and next card. | app.js:295-325 |
| Travel lines | "🚗 45m to Changi · leave 12:40" (see 1.11). | Opens **Edit travel time**. |

Card states (CSS classes):

- `happening-now`: green outline.
- `up-next`: purple label.
- `time-passed`: greyed out when **Fade cards** is on.
- `just-updated`: a short highlight after a change.
- `is-map-selected`: the card currently selected on the map.
- `is-leg`: a slim dashed travel card, used for flights.

### 3.2 Inside **Details** (`details.activity-more`)

1. **Type and status:** the type label, plus an **Optional idea** badge if the card is optional.
2. **Place block** (`.place-on-card`, places.js:482): the place card (as in 2.1), **✦ Get Orbit's guide**, and **Change place** / **⌖ Add a place** / "⌖ N place suggestions".
3. **Action bar** (`.card-primary`): **📍 Map** (narrower screens only), **✎ Edit**, **＋ Reminder**, **🗑 Delete**.
4. **✎ Your notes:** your notes text, with an **Add your notes** / **Edit your notes** button (this opens the editor with notes focused).
5. **Move, reorder or change length** (`details.card-more`):
   - **↑ Earlier** / **↓ Later**: swap with the neighbouring card, taking its drive along.
   - **↗ Move**: opens the Move dialog.
   - **−** / **＋**: change the length by 15 minutes. Later cards shift.
   - **Move to day…**: desktop only.
6. **Activity branches** (the reminder tree): "Activity branches 2/3 ready". Each reminder has a tick box, an icon and label (**⌑ Booking**, **♧ Bring**, **☑ Prepare**, **✎ Note**) with "Ready" or "To do", its title, notes, an **Open booking link ↗** / **Open saved link ↗** link, **Edit** and **×** (remove). Code: app.js:261-279.
7. **Up next link:** "Up next · 14:30 · *title* ↓" scrolls to the next real stop, or "☾ Last activity of the day". Code: app.js:110.
8. **＋ Add here · HH:MM** (below the card): see 1.11.

### 3.3 Activity types (app.js:1)

| Key | Label | Icon | Colour (border / background) |
|---|---|---|---|
| `kids` | Kids & play | ♧ | `#ad6e99` / `#fbddee` (pink-mauve) |
| `food` | Food & treats | ♨ | `#b57294` / `#ffe6f2` (rose) |
| `hotel` | Stay & unwind | ☾ | `#9674b7` / `#eee2fb` (lavender) |
| `travel` | Getting around | ➤ | `#648eb8` / `#dff1ff` (blue) |
| `shopping` | Shopping | ♧ | `#ac739f` / `#f7ddf5` (pink) |
| `break` | Breathing room | ☁ | `#7f87b2` / `#e8eaff` (periwinkle) |

Kids and Shopping use the same ♧ icon and nearly the same colour. The Driver view uses the same colours with Chinese labels (driver.js:4).

**When a travel card is a "travel row" and not a card.** A travel card without a place becomes a small travel line when its title reads like a drive ("Drive …", "→", "to …") and is not about airports, flights, transfers, drivers or check-in. A saved `leg: true/false` overrides the title check (app.js:81-85). `mode` sets the icon: `drive` 🚗, `walk` 🚶, `flight` ✈️. Flights stay as slim cards.

### 3.4 Optional flag

`optional: true` adds the **Optional idea** badge in Details, and "· 備選行程" in Driver view. Nothing else treats it differently: it still takes up time in the day.

### 3.5 "A little breathing room" cards (type `break`)

These are normal cards that hold free time. They are created:

- from gaps in the original spreadsheet times, when `trip.json` is loaded (app.js:233);
- when you place an activity later than the end of the day, or earlier than its start (app.js:141, 156);
- when you edit a card and its old slot is freed (app.js:135);
- by Delete → **Leave it as free time** (app.js:513);
- by Orbit chat remove or move changes (orbit-chat.js:149-158).

They are not counted in "N activities", are not in the library, and are not mapped. A new activity started inside one splits it (app.js:147-152). **Make it fit** can shrink them.

---

## 4. Data: the trip file and what the browser stores

### 4.1 Shape of a trip (the same in `trip.json`, `seed-trip.json`, exports and the shared database)

```text
{
  days: [ 7 days, exactly ],
  scheduleVersion: 2,            // which bundled schedule this plan has applied
  scheduleUpdate: {...},         // trip.json only: {version, dates[], label} offered by the update banner
  airportMorningAdded: true,     // the Day 1 "leave home + airport playtime" upgrade has been considered
  travelTidy: 1                  // the travel tidy-up has been applied (seed-trip.json)
}
day = { name, region, date: "2026-12-07", start: 750, end: 1425, cards: [...] }
      // start and end are minutes after midnight (750 = 12:30)
card = {
  id, title, notes, category, duration,   // required; duration 1–1440 minutes
  optional,                               // true = backup idea
  originalStart,                          // trip.json: original spreadsheet start (minutes)
  estimated,                              // in the data only; no code reads it
  leg, mode,                              // travel row override and drive / walk / flight
  driverTitle, driverNotes,               // Chinese text for Driver view
  place: {...},                           // see below
  branches: [ {id, type, title, notes, url, done} ]   // reminders; up to 100
}
```

### 4.2 Cards have no stored start time

A card has no saved start time. Every time on screen is worked out by starting at the day's `start` and adding each card's `duration` in order (`slotTime`, app.js:111). This is why:

- making a card longer pushes every later card back;
- deleting a card without leaving free time pulls later cards forward;
- changing **Day starts** moves the whole day;
- gaps exist only as breathing-room cards.

### 4.3 Place fields

Checked by `PlaceCore.valid`, place-core.js:4 and :14.

- **Required:** `name`.
- **Optional text:** `nameZh`, `address`, `addressZh`, `description`, `descriptionZh`, `openingHours`, `openingHoursZh`, `bookingNote`, `bookingNoteZh`, `bookingUrl`, `bookingLabel`, `source`, `checked` (date), `research`, `status` (`temporarily_closed` / `permanently_closed`), `approx` (the pin is approximate).
- **Google fields:** `googleId`, `googleUrl`, `website`, `phone`, `photo`, `photoCredit`, `rating`, `ratingCount`.
- **Map point:** `lat`, `lon`.
- **Other:** `sources[]`, `verified`.
- **`guide`:** Orbit's family guide, with up to 6 short points in each of `kids`, `adults`, `costs`, `watchOut` and `timing`, plus `sources`, `checked` and `verified`.

### 4.4 Rules a plan must pass

The same rules are checked in the browser (`validate`, app.js:229) and in the database (`orbit_valid_trip`, supabase/setup.sql:34-69):

- exactly 7 days;
- dates must be in December 2026;
- `start` and `end` are whole minutes from 0 to 1440, with end after start;
- at most 200 cards per day, and card ids unique across the whole trip;
- category must be one of the six types;
- reminders must use the four types, with http(s) links only;
- the database also refuses plans over 2 MB.

### 4.5 `trip.json` vs `seed-trip.json` (both sit next to `index.html`)

| | `trip.json` | `seed-trip.json` |
|---|---|---|
| What it is | The bundled original itinerary (from the spreadsheet), with `originalStart` times and `scheduleUpdate` version 2 for 8–12 Dec. | A snapshot of the owner's live shared trip. It includes travel rows (`leg` / `mode`), Google places with photos, `travelTidy: 1` and `scheduleVersion: 2`. |
| Used for | (1) the idea library; (2) the source for **Apply new schedule**; (3) the plan when nothing is saved and the seed can't load; (4) Driver view's local preview, only if the device has no saved plan and `seed-trip.json` can't load. | The starting plan on a device with **no saved local plan** (app.js:233). It is only used if it passes `validate()`. |
| When loaded | Always, first (app.js:233). | Only if `little-orbit-copy-v1` is missing. It is not saved to the device until the first edit, and it is not uploaded until someone presses Create shared trip. |

The start-up order (app.js:233, then collaboration.js:55-62) is:

1. Load `trip.json` and insert breathing-room gaps.
2. Use the saved local plan if there is one. Otherwise use `seed-trip.json`. Otherwise use `trip.json`.
3. If the address has `#room=&key=`, or the device remembers a shared trip, load the shared trip from Supabase. This replaces the local plan, unless unsynced local edits are waiting, in which case they are kept and may trigger the conflict bar.

A small one-off upgrade, `addAirportMorning` (app.js:250-259), adds "Leave home → Changi Airport" and "Airport check-in & playtime" to Day 1 of an **old local** plan. It only does this when that day still starts at 15:45 with its original first card, and only when no shared link is open.

### 4.6 What the browser stores on the device

**localStorage** (kept until cleared):

| Key | Holds | Code |
|---|---|---|
| `little-orbit-copy-v1` | The whole plan (the same shape as an export). Written on every change. | app.js:19, 233; driver.js:26 |
| `little-orbit-copy-day` | The selected day (0–6). | app.js:67, 233 |
| `little-orbit-copy-fade` | `on` / `off` for fading past cards. | app.js:326-329 |
| `little-orbit-copy-tip-drag` | `1` once the drag tip is closed. | app.js:477-478 |
| `little-orbit-copy-sound` | `on` / `off` for sounds. | sounds.js:5 |
| `little-orbit-copy-shared-trip` | `{id, key}` of the last shared trip opened, so the plain address reopens it. **This is the edit key.** | collaboration.js:51-54 |
| `orbit-copy-pending-<trip id>` | `{revision, trip}`: edits not yet confirmed by the server. | collaboration.js:36-38, 59 |
| `little-orbit-copy-unsynced-backup` | Your version, saved just before **Load latest shared plan**. | collaboration.js:49 |
| `little-orbit-copy-geo` | Map points found for places and titles (up to 300). | map.js:5; orbit-chat.js:45 |
| `little-orbit-copy-routes` | OSRM driving routes per day (up to 40). | map.js:5 |
| `little-orbit-copy-chat-hint` | `1` once the chat has been opened (stops the "Ask me!" bubble). | orbit-chat.js:5, 24-25 |

**sessionStorage** (this tab only):

- `little-orbit-copy-update-dismissed`: the schedule-update version you dismissed (app.js:239, 248).
- `little-orbit-copy-tidy-dismissed`: the travel tidy-up was dismissed (tidy.js:6, 64, 78).
- `little-orbit-copy-chat`: the last 30 chat messages (orbit-chat.js:5, 10-11).

**In memory only, lost on reload:**

- Undo history: 40 steps (app.js:40). It is also cleared whenever a partner's update arrives (collaboration.js:30).
- Search and route caches (places.js:7).

---

## 5. Online features and what each one needs

`config.json` points sharing at Supabase project `iqpljuxtjngcisvokjkm` with a **public** publishable key. That is fine to publish. `places-config.json` lists the outside services: Photon, OSRM, the OSM tile server and the three edge-function addresses.

### 5.1 Summary

| Feature | Where it runs | Needs a shared link? | Needs a **trusted** trip? | Works from any website address? |
|---|---|---|---|---|
| Editing, saving on the device, export / import | Browser | No | No | Yes (needs storage and HTTPS; see 5.6) |
| **Shared trip**: create, load, save, sync | Supabase database functions `orbit_create_trip` / `orbit_load_trip` / `orbit_save_trip` | Create: no. Load / save: yes | No | **Yes**: nothing in this repo restricts which site may call them |
| **Driver view**, live | Same `orbit_load_trip` | Yes | No | Yes |
| **Place search**: Google suggestions, details, pin lookup | Edge function `google-places` → Google Places API | Yes | **Yes** | **No**: only the allowed origin |
| Place search fallback: Photon / OpenStreetMap | Browser → photon.komoot.io | No | No | Yes |
| **Drive times and route lines** | Browser → router.project-osrm.org; falls back to a straight-line estimate | No | No | Yes |
| **Map tiles** | Browser → tile.openstreetmap.org | No | No | Yes (but see 5.6) |
| **Orbit research** ("Find with Orbit", "Research with Orbit") | Edge function `research-place` | Yes | **Yes** | **No** |
| **Orbit family guides** ("Get Orbit's guide(s)") | `research-place` (`action: guide`) | Yes | **Yes** | **No** |
| **Orbit plan check** ("Ask Orbit if this fits") | `research-place` (`action: evaluate`) | Yes | **Yes** | **No** |
| **Orbit chat** (the "Ask me!" donkey), including its Google search and memory | Edge function `orbit-chat` | Yes | **Yes** | **No** |

### 5.2 Shared trips (collaboration.js; supabase/setup.sql)

- **Create:** `POST https://iqpljuxtjngcisvokjkm.supabase.co/rest/v1/rpc/orbit_create_trip` with the whole plan. It returns an id, a random 64-character key and revision 1. The database stores only a hash of the key. There is a limit of 10 new trips per hour and 30 per day across the whole project (setup.sql:79-81).
- **Load / save:** `orbit_load_trip(id, key)` and `orbit_save_trip(id, key, revision, trip)` (collaboration.js:14-16).
  - A save only succeeds if your `revision` matches the server's. Otherwise the server returns `conflict` and the app shows the conflict bar instead of overwriting (setup.sql:97-109; collaboration.js:24, 32).
- **Timing:**
  - Edits are sent 0.35 s after a change (collaboration.js:38) and retried every 3 s while they fail (collaboration.js:36).
  - Every 3 s the page checks for a newer revision (collaboration.js:61). It skips the check while the tab is hidden, while you drag, or while the activity, reminder or move editor is open (collaboration.js:40).
  - Requests time out after 12 s (collaboration.js:22).
  - Closing the tab with unsent edits asks you to confirm (collaboration.js:67).
- **Locked while opening:** the timeline, day tabs, library and add buttons are disabled until the shared trip has loaded (collaboration.js:65).
- **Local server option:** with `"provider": "server"` in `config.json`, the same actions go to `server.py` (`/api/rooms`, SQLite) instead of Supabase (collaboration.js:17-21).

### 5.3 "Trusted" trips

A trip is trusted when its `orbit_trips.trusted` column is true. All the paid features check this on the server:

- `orbit_trusted_trip` (setup.sql:26-32)
- `orbit_claim_research` (research.sql:28)
- `orbit_claim_chat` and `orbit_claim_memory` (chat.sql:10, 33)
- the `google-places` function directly (google.mjs:98-99)

New shared trips are **not** trusted. The owner switches one on in the Supabase SQL Editor:
`update public.orbit_trips set trusted=true where id='<id after room= in the link>';`

When an untrusted trip uses Orbit, the server answers 403: "Orbit is only switched on for the family's own trip link…". When it uses Google, the page quietly switches to the free Photon search for the rest of the visit (places.js:47-48).

In the browser, the Orbit features also need `#room=…&key=…` in the address (places.js:17-18, 117-118; orbit-chat.js:55-57). The site adds this automatically on devices that remember a shared trip (collaboration.js:57).

### 5.4 Orbit's AI, edge functions and limits

All three functions run on Supabase with JWT checking switched off (supabase/config.toml), because the private trip key is used instead. Their secrets live only in Supabase.

- **`research-place`** (research.mjs:144-260) handles research, guides and plan checks.
  - It uses `DASHSCOPE_API_KEY` or `QWEN_API_KEY`, and the model `QWEN_MODEL` (default `qwen-plus`).
  - Endpoint: if `QWEN_BASE_URL` is unset or a DashScope address, it calls Qwen on `https://dashscope-intl.aliyuncs.com` with web search (research.mjs:3, 200-204).
  - If `QWEN_BASE_URL` is any other https address, it is treated as a "relay" (the error text mentions infistar). Research and guides then first try Claude web search on that relay (model `claude-opus-5-5`, research.mjs:70, 182, 194), and fall back to an answer from the model's own knowledge labelled "not checked online".
  - **Limits** (research.sql:39): 80 uncached requests per trip per UTC day, and 150 per project. DEPLOY.md still says 30 / 60. Results are cached for 24 h.
- **`google-places`** (google.mjs) handles autocomplete, details (English and Chinese, plus one photo) and locate.
  - It needs `GOOGLE_MAPS_API_KEY`.
  - **Daily caps for the whole project:** autocomplete 300, details 30, locate 150. The chat's place search has its own cap of 30 (google.mjs:5; chat.mjs:163).
  - Cache: details 7 days, other results 30 days.
- **`orbit-chat`** (chat.mjs) answers chat questions.
  - It calls an Anthropic-style `/v1/messages` endpoint on the **relay** set in `QWEN_BASE_URL`, using model `claude-opus-5-5` (chat.mjs:3, 179). Despite the "Qwen" naming, the chat needs a non-DashScope relay and answers "Orbit chat isn't set up yet" without one (chat.mjs:255).
  - It reads `orbit-knowledge.md` from raw.githubusercontent.com (chat.mjs:6, 234).
  - With `ORBIT_GITHUB_TOKEN` set, it writes "remembered" notes back to that file on GitHub (chat.mjs:210-230).
  - **Limits:** 40 questions per trip per day and 120 per project; memory edits 20 per trip and 60 per project (chat.sql).
- **What is sent:**
  - Research sends the place name and address, plus the key for checking.
  - A plan check sends the chosen place, its times and its neighbouring stops.
  - The **chat sends a summary of the whole trip**: every card's title, times, notes and place (orbit-chat.js:44-50). It never sends the trip key inside that summary, though the key goes alongside for the permission check.

### 5.5 Address (origin) lock: what breaks on a different web address

All three edge functions contain the same check (research.mjs:146 and :155; google.mjs:43 and :85; chat.mjs:146 and :240):

```js
const origin = env('ALLOWED_ORIGIN') || 'https://ragonic1-eng.github.io';
const requestOrigin = req.headers.get('Origin');
if (requestOrigin && requestOrigin !== origin) return reply(403, {error: 'This origin is not allowed.'});
```

What this means exactly:

- It is an **exact text match** against **one** address: by default `https://ragonic1-eng.github.io`, unless the Supabase secret `ALLOWED_ORIGIN` is set. There are no wildcards and no list. `http://`, `www.`, a different port, `localhost:8000`, a custom domain, a fork, a preview host, `file://` or a sandboxed frame (which sends `Origin: null`) all fail.
- The check runs **before** the browser's permission pre-check (`OPTIONS`) is answered. Every response also says `Access-Control-Allow-Origin: https://ragonic1-eng.github.io`. From any other address the browser therefore blocks the call completely, and the page sees "Failed to fetch".
- Requests **without** an Origin header, such as scripts or curl, pass this check. That is why the trip key and the trusted flag are the real lock, as google.mjs:96-97 says.
- Changing `ALLOWED_ORIGIN` to a new address makes the old GitHub Pages address stop working. Only one can be allowed at a time.

> **This copy is not affected.** An origin is only the scheme and host, never the path. So `https://ragonic1-eng.github.io/little-orbit-copy/` sends `Origin: https://ragonic1-eng.github.io` and passes this check, just like the original. What still limits Orbit and Google in this copy is the **trusted** flag (5.6): a shared trip created from this copy starts untrusted. The list below applies only when the site runs on localhost or another domain.

**From any address other than the allowed one:**

- **Stops working:**
  - Orbit research, "Find with Orbit", family guides and plan checks. These show "Couldn't reach Orbit." with the misleading reason "usually a weak connection or a blocked network". They are retried once first (places.js:131; problems.js:7, 45-47).
  - Orbit chat, which shows the same network error with **Try again**.
  - Google place search, details, photos for new places, and Google pin lookup. These **silently fall back** to Photon / OpenStreetMap (places.js:53).
- **Keeps working:** editing, local saving, export / import, shared trips and sync, Driver view, Photon search, OSRM drive times, map tiles, and Google Maps links (these just open google.com).

### 5.6 Running inside a sandboxed page or a strict host

These are requirements found in the code:

- **Storage must work.** If `localStorage` is blocked (for example a sandboxed iframe without `allow-same-origin`):
  - the start-up code skips both the saved plan and **`seed-trip.json`** and shows "Saved trip could not be read. Original itinerary loaded.", so you get `trip.json`, not the seed (app.js:233);
  - every change then shows "This browser could not save your changes" (app.js:19).
- **A secure page (HTTPS or localhost) is needed.** New card ids come from `crypto.randomUUID()` (app.js:6), which browsers only offer on secure pages. On plain `http://` at another address, adding cards fails.
- **Files must be fetchable from the same folder:** `trip.json`, `seed-trip.json`, `config.json`, `places-config.json`, `places.json`, `driver-zh.json` and `vendor/leaflet/*`. Opening `index.html` straight from disk does not work.
- **Outside hosts a strict content policy must allow** (section 8):
  - `connect-src`: `iqpljuxtjngcisvokjkm.supabase.co`, `photon.komoot.io`, `router.project-osrm.org`.
  - `img-src`: `tile.openstreetmap.org` (map tiles) and `lh3.googleusercontent.com` (place photos).
  - Pop-ups / new tabs must be allowed for Driver view, Google Maps and booking links.
- **Map tiles** come straight from `tile.openstreetmap.org`. Its usage policy expects normal browser headers (including a Referer). A frame that strips them, or heavy use, can get the tiles blocked.
- Copy buttons use the clipboard; when that is blocked they fall back to "select and copy".

---

## 6. Driver view (`driver.html`) and `privacy.html`

### 6.1 Driver view

A read-only, Traditional Chinese page for the hired driver. It loads only `style.css`, `driver.css`, `place-core.js` and `driver.js`: no map, no editing.

| Element | Purpose | Code |
|---|---|---|
| Header "✧ 司機行程" + **重新整理** (`#refresh`) | Title and a button to reload the plan now. | driver.js:40 |
| Caption | "台灣親子行程 · 時間皆為 UTC+8（24 小時制）" | driver.html |
| `#sync` | "已同步共用行程 · 最後確認 HH:MM:SS" (synced, with the last check time). If loading fails, it explains that the last loaded plan is still shown. | driver.js:35-37 |
| **複製司機連結** (`#copy`) | Copies the page link to send to the driver. It is switched off when the page isn't opened from a shared link. | driver.js:36, 41 |
| `#linkHelp` | Help text: checks every 3 s; read only when parked. | driver.js:36 |
| `#driverDays` | Seven tabs, "第 N 天" plus the date. | driver.js:10-11, 39 |
| `#date` | The full date in Chinese. | driver.js:12 |
| `#driverCards` | One card per item, **including** drives and breathing room. Each shows 開始 / 結束 / 時長 (start, finish, length); the title; the type in Chinese (and 備選行程 if optional); the place in Chinese (address, hours, tickets, **開啟 Google 地圖**); and notes under **查看說明**. | driver.js:13 |

Where the Chinese text comes from (driver.js:8):

1. the card's **Chinese name / notes for driver**; otherwise
2. a translation from `driver-zh.json`, matched on the exact English text; otherwise
3. the English text, with "尚無中文翻譯，請與行程安排者確認原文" (no Chinese translation yet; check the original with the trip planner).

Where the plan comes from (driver.js:16-37):

- **With a shared link:** `orbit_load_trip` on Supabase, re-checked every 3 s while visible, plus whenever the page comes back into view or the device reconnects.
- **Without a link:** this device's saved plan (`little-orbit-copy-v1`), otherwise `seed-trip.json`, otherwise `trip.json` (driver.js:26-29). This matches what the planner shows on a new device.

**The driver link carries the full edit key.** The page itself can't edit, but anyone with the link could open the editor version.

### 6.2 `privacy.html`

This is **not** about Little Orbit. It is the privacy policy for "Bambi", a private Gmail assistant (read-only Gmail access, AI reply suggestions). It is kept so its public address keeps working (README line 3) and is not linked from the app.

---

## 7. Phone vs desktop

Breakpoints come from `style.css`. The phone layout fixes are described in `MOBILE-AUDIT.md`.

| Screen width | What changes |
|---|---|
| **1200 px and wider** | Three columns: library 240 px, planner, and a sticky map (style.css:163-169). The 🗺 Map button and the cards' 📍 Map buttons are hidden (style.css:327). Clicking a card flies the map to it. |
| **741–1199 px** | No map column. A floating **🗺 Map** button (centred at the bottom) opens a full-screen map (style.css:155-157, 170). |
| **1000 px and narrower** | Library column 210 px; day tabs scroll sideways (style.css:15). |
| **740 px and narrower (phones)** | See the list below (style.css:16-22). |
| **420 px and narrower** | Place facts become a single column (style.css:130). |
| **360 px and narrower** | Tighter cards and smaller times (style.css:23). |
| **Wider than 740 px** | The activity editor is 640 px wide (style.css:33). |

**What changes on phones (740 px and narrower):**

- The planner comes first and the library goes below it, starting closed (app.js:377).
- **Day timing & budget** moves into **Trip options** (app.js:451).
- Hidden: the **＋ Add activity** button in the day header, "Add an earlier activity", "A little more adventure? Add a card", the day footer with Undo, the date line, and the region and count on the day tabs.
- A fixed **bottom toolbar** appears with save status, **Now / next**, **Add activity** and **Undo**.
- Toasts, the Orbit donkey and the Map button sit above that toolbar (style.css:20, 171, 220).
- Dialogs become bottom sheets. They follow the on-screen keyboard (app.js:372-373; style.css:21), so Save and Cancel stay reachable.
- Inputs use 16 px text, so the phone doesn't zoom in.
- Card buttons are at least 44 px. **Edit** and **Move** are made larger, and the **Move to day…** drop-down is hidden in favour of the Move dialog.
- The chat panel fills almost the whole width and 78% of the height. The donkey hides while the chat is open.
- Thumb-bar taps are made reliable even right after a drag (app.js:454-458).

**Dragging:**

- The **⠿ Drag** handle works with touch, pen and mouse everywhere (app.js:380-449), including scrolling near the edges and dropping on day tabs.
- On computers with a mouse (`pointer: fine`) the whole card can also be dragged the classic way (app.js:107, 212-213).
- Swiping on the rest of a card just scrolls the page.

**Reduced motion:** with the system "reduce motion" setting, the animations are switched off (style.css:24, 189, 271, 324).

---

## 8. Every outside website the app contacts

### 8.1 Automatically, from the browser

| Host | Why | Code |
|---|---|---|
| *(same site)* | The page, scripts, `style.css`, `config.json`, `places-config.json`, `trip.json`, `seed-trip.json`, `places.json`, `driver-zh.json`, `vendor/leaflet/*` | app.js:233; places.js:16, 491; driver.js:19-28 |
| `iqpljuxtjngcisvokjkm.supabase.co` `/rest/v1/rpc/…` | Shared trips: create, load, save | collaboration.js:14; driver.js:22 |
| `iqpljuxtjngcisvokjkm.supabase.co` `/functions/v1/research-place` | Orbit research, guides, plan checks | places.js:125 |
| `iqpljuxtjngcisvokjkm.supabase.co` `/functions/v1/google-places` | Google place search, details, pins; plus an availability check on first search | places.js:45, 53 |
| `iqpljuxtjngcisvokjkm.supabase.co` `/functions/v1/orbit-chat` | Orbit chat and "forget" | orbit-chat.js:65, 121 |
| `photon.komoot.io` | Free place suggestions and address lookup | places.js:29-37, 91-96 |
| `router.project-osrm.org` | Driving times and route lines | places.js:101-114; map.js:66-79 |
| `tile.openstreetmap.org` | Map pictures (main map and chat mini-maps) | map.js:190; orbit-chat.js:133 |
| `lh3.googleusercontent.com` | Google place photos shown on place cards and in Driver view | place-core.js:21 (`<img>`) |

### 8.2 Only when a link is clicked

- `www.google.com/maps` and `maps.google.com` / `maps.app.goo.gl`: "Open in Google Maps", Route ↗ (place-core.js:17-18).
- `www.google.com/search`: "Search official ticket information".
- `www.openstreetmap.org` and `project-osrm.org`: credits and sources.
- `github.com/ragonic1-eng/ragonic1-eng.github.io`: "What I remember ↗".
- Venue websites, booking links, source links saved on places and reminders.
- `tel:` phone links.

### 8.3 From Supabase's servers (not the browser)

- `places.googleapis.com`: Google Places API.
- `dashscope-intl.aliyuncs.com`: Qwen, or whatever relay `QWEN_BASE_URL` names (infistar is mentioned).
- `raw.githubusercontent.com`: reading `orbit-knowledge.md`.
- `api.github.com`: saving Orbit's memory notes.
- The Supabase project itself, for the limit and cache tables.

---

## 9. Things noticed while reading the code

These are worth knowing before asking for changes. None were changed.

1. **The chat's "Turn on Orbit" button does nothing.** It is drawn with `data-orbit-share` (orbit-chat.js:57, 99), but no code listens for clicks on it. The editor's **Turn on Orbit** button (places.js:407) does work.
2. **Missing closing tag in the editor.** The "Chinese driver notes" `<label>` is never closed (index.html:7), so **Activity type**, **Place before another activity** and **Optional** end up inside it. Clicking those labels may focus the wrong field.
3. **The docs' Orbit limits are out of date.** DEPLOY.md says 30 per trip and 60 per project per day; the database allows 80 and 150 (research.sql:39). The README also describes the chat as Qwen, but the chat code calls a Claude model through the relay.
4. **Driver view and the planner differ in what they show.** Driver view lists every item, including drives and breathing room, as full cards, while the planner shows drives as small travel lines.
5. **Card `estimated` field** is in the data but no code reads it.
6. **Kids and Shopping** share the ♧ icon and very similar colours.
7. **The Orbit error message is misleading on the wrong address.** Blocked edge-function calls are described as a weak connection (section 5.5).
8. The hidden hero block, how-to strip and avatar (style.css:2) are leftover page parts that never display.
