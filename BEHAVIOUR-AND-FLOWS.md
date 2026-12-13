# Sewadar Attendance – Behaviour and Flows

This document describes how every option in the Sewadar Attendance prototype (Mumbai Centre) behaves: what each screen shows, what each control does, and where each path leads.

It matches the prototype in `index.html` and the design canvas. Names, numbers and IDs shown are placeholder data.

---

## 1. Overview

The app has one home screen with one main section, **Mark Attendance**, which has two tabs:

| Tab | Used for | Options inside |
| --- | --- | --- |
| **Regular Sewadar** (default) | Registered regular sewadars | Search, then mark IN or OUT |
| **Open Sewadar** | Volunteers who are not regular sewadars | **Individual**: search, mark IN or OUT, or enroll someone new<br>**Jatha**: find a jatha and mark many members IN at once |

The **Enroll Open Sewadar** flow (3 steps) can be started from:

1. Open Sewadar → Individual → **Start Registration**
2. Open Sewadar → Individual → **No Sewadar found → Enroll Open Sewadar** (prefilled)
3. The **☰ menu → Enroll Open Sewadar**

```mermaid
flowchart TD
    H[Home: Mark Attendance] --> R[Regular Sewadar tab]
    H --> O[Open Sewadar tab]
    R --> RS[Search by name or GR number] --> RR[Result card] --> RM[Mark IN / OUT<br>+ Watch and Ward Sewa]
    O --> I[Individual]
    O --> J[Jatha]
    I --> IS[Search: name, mobile or Aadhaar]
    IS -->|match| IR[Result card] --> IM[Mark IN / OUT]
    IS -->|no match| NF[No Sewadar found] -->|Enroll, prefilled| E1
    I -->|no search typed| SR[Enroll Open Sewadar: Start Registration] --> E1
    J --> JS[Search: jatha name, area or Jathedar] --> JR[Jatha result] --> JL[Member list] --> JM[Select some or all → Mark IN]
    M[☰ Menu: Enroll Open Sewadar] --> E1
    E1[Step 1: Details] --> E2[Step 2: Photo & Aadhaar] --> E3[Step 3: Review] --> OK[Enrolled]
    OK -->|Mark IN for today| IR
```

---

## 2. App header (all home and form screens)

- **Sewadar Attendance** title, with **Mumbai Centre** under it. Tapping the title returns to Home from anywhere, including mid-enrollment.
- A green pill shows today's attendance count and date (e.g. **1025 · 28 Nov 2026**).
- **☰** opens the menu (section 7).

The header is not shown on the camera screen or the Enrolled screen.

---

## 3. Mark Attendance – Regular Sewadar tab

This is the tab that's open when the app starts.

### Search fields
- **First name or GR number** (this is the field that searches)
- **Middle name (optional)**
- **Last name (optional)**

### Behaviour
- Results appear as soon as something is typed in the first field; there's no search button.
- While nothing is typed, a blank gap sits below the section.
- The Enroll Open Sewadar section is **not** shown on this tab.
- A bar above the results reads e.g. **2 results for "Anil"**.

### Result card (collapsed)
- Left: the sewadar's full name, with the GR number below (e.g. `GR: G10344`).
- Right: a status tag (e.g. **TEMP**, amber), with the department under it, aligned to the tag's right edge.
- A chevron. Tapping the card expands it; tapping again collapses it. Only one card is open at a time.

### Result card (expanded)
- Photo, **Sub Department** and its value, and a **REGULAR** status pill.
- **Watch and Ward Sewa** checkbox (regular sewadars only).
- **IN** (green) and **OUT** (orange) buttons.
- After a tap, a line confirms it, e.g. **Marked IN at 9:05 AM** or **Marked OUT at 5:30 PM**. Tapping the other button changes the mark.

> Prototype note: the Regular tab always returns the same two sample people for any search.

---

## 4. Mark Attendance – Open Sewadar tab → Individual

**Individual** is selected by default when the Open Sewadar tab is opened. An **Individual / Jatha** switch sits at the top of the tab.

### Search field
One field: **Name, mobile or Aadhaar number**.

How the search is read:

| What is typed | Searched against | Example |
| --- | --- | --- |
| Only digits (spaces and dashes allowed) | Mobile number **or** Aadhaar number (part of the number is enough) | `98670` → Sunita Rao (mobile)<br>`4826 1590 3174` → Suresh Kumar Patil (Aadhaar) |
| Anything with letters | Name (part of the name is enough, case doesn't matter) | `Su` → Suresh Kumar Patil, Sunita Rao |

### Before a search is typed
The **Enroll Open Sewadar** section is shown below the search, with a **Start Registration** button that opens Step 1 with an empty form.

### While a search is typed
- The Enroll Open Sewadar section is hidden and the results take its place.
- A bar reads e.g. **1 result for "98670"**.

### Result card
Same as the Regular card, except:
- The line under the name is the mobile number (e.g. `+91 98670 10344`).
- The tag reads **OPEN** (blue), with the jatha satsang center under it (e.g. **Pimpri**).
- Expanded, it shows **Jatha Satsang Center** and an **OPEN SEWADAR** status pill.
- There is **no Watch and Ward Sewa** checkbox.
- **IN** and **OUT** work the same way as for regular sewadars.

### No match: "No Sewadar found"
When nothing matches, the results area shows:
- **No Sewadar found**
- "No open sewadar matches "…". Check the name or number, or enroll them as a new Open Sewadar."
- An **Enroll Open Sewadar** button.

The button opens Step 1 with what was searched already filled in:

| Search typed | Prefilled in Step 1 |
| --- | --- |
| A 12-digit number | Aadhaar number (shown as `XXXX XXXX XXXX`) |
| Any other number | Mobile number (first 10 digits) |
| Text | First name (first word) and Last name (the rest) |

### Someone enrolled in this session
After a person is registered, they can be found here by name, mobile or Aadhaar, and appear at the top of the results.

---

## 5. Mark Attendance – Open Sewadar tab → Jatha

Used to mark attendance for a whole group (jatha) at once. **Only IN is marked here**; there is no OUT.

### 5.1 Finding a jatha
One search field: **Jatha name, area or Jathedar**.

- Matches any part of the **jatha name**, the **area** or the **jathedar's name** (case doesn't matter).
- The **jatha name** follows the pattern **Jathedar-Area-Year**, e.g. **Raje-Pimpri-2026**.
- A bar reads e.g. **3 jathas for "ra"**.
- If nothing matches: **No jatha found for "…"**.
- With nothing typed, a blank gap is shown.

Each result card shows:
1. **Jatha name** (main, bold), e.g. **Raje-Pimpri-2026**
2. **Jathedar:** Rajendra Pawar
3. 📍 Area, e.g. Pimpri
4. A pill on the right with the number of sewadars (e.g. **25 sewadars**), and a chevron

Sample jathas:

| Jatha name | Jathedar | Area | Sewadars |
| --- | --- | --- | --- |
| Raje-Pimpri-2026 | Rajendra Pawar | Pimpri | 25 |
| Vinod-PuneCamp-2026 | Vinod Deshmukh | Pune Camp | 18 |
| Prakash-Nagpur-2026 | Prakash Wankhede | Nagpur | 22 |
| Ramesh-Ahmedabad-2026 | Ramesh Patel | Ahmedabad | 30 |
| Sanjay-Nashik-2026 | Sanjay Kale | Nashik | 16 |

### 5.2 Selected jatha
Tapping a result replaces the search field with a details box:
- **JATHA** label and the jatha name (e.g. **Raje-Pimpri-2026**)
- **Jathedar:** name
- Jathedar's mobile, e.g. +91 98220 45110
- 📍 Area · number of sewadars
- **Change**: goes back to the jatha search and clears any ticks

### 5.3 Member list
- Heading: **Jatha members (25)**.
- Names only (no photos), in **alphabetical order (A–Z)**.
- The jathedar appears in their alphabetical place, marked with a **JATHEDAR** tag.
- Each row has a checkbox. Tapping a row ticks or unticks it.
- The first row is **Select all (25)**: it ticks everyone; tapped again when all are ticked, it unticks everyone. If some are ticked by hand until everyone is, Select all shows as ticked too.
- **The list never shows who is already IN.** Every member can always be ticked.

### 5.4 Sticky bar and Mark IN
A bar is pinned to the bottom of the screen while a jatha is selected:
- Left: **N selected** and **of 25 sewadars**.
- Right: **Mark IN** button. Grey and disabled when nothing is ticked; green when 1 or more are ticked.

Tapping **Mark IN**:
- Marks every ticked member IN.
- A member who is **already IN is skipped**; nothing changes for them, and no error is shown.
- A green banner appears above the list: **N sewadars marked IN at 9:05 AM** (N = how many were ticked, including any skipped).
- All ticks are cleared, so the next group can be selected. The list looks the same as before.

---

## 6. Enroll Open Sewadar (3 steps)

A sticky bar under the app header shows **Enroll Open Sewadar**, the step (e.g. **Step 1 of 3 · Details**), a 3-segment progress bar, and a **←** back button:

| Screen | ← goes to |
| --- | --- |
| Step 1 | Home |
| Step 2 | Step 1 |
| Step 3 | Step 2 |

What has been typed is kept when moving back and forth between steps.

### 6.1 Step 1 – Details
**Personal details**
| Field | Notes |
| --- | --- |
| First name * | |
| Last name * | |
| Gender * | Male / Female buttons |
| Date of birth * | Date picker; **Age** is calculated next to it as soon as a date is chosen |
| Mobile number * | `+91` prefix, digits only, 10 digits |
| Aadhaar number * | Placeholder `XXXX XXXX XXXX`, up to 12 digits with spaces |

**Address**
| Field | Notes |
| --- | --- |
| Flat / house no., building * | |
| Street, area / locality * | |
| City * | Prefilled **Mumbai** |
| PIN code * | Digits, 6 |
| State * | Prefilled **Maharashtra** |

**Reference**
| Field | Notes |
| --- | --- |
| Reference name * | Full name |
| Reference mobile number * | `+91` prefix, 10 digits |
| Jatha Satsang Center * | Satsang center name |

Button: **Next: Photo & Aadhaar** → Step 2.

### 6.2 Step 2 – Photo & Aadhaar card
**Person's photo \***
- **Take photo now** opens the camera. The gallery is **not** allowed for this photo.
- Camera screen: a face guide circle, the hint "Face inside the circle, both ears should be visible. Remove cap or sunglasses.", a shutter button, a switch-camera button and **✕** to close without taking a photo.
- After capture: the photo, **Photo captured**, and a **Retake** button.

**Aadhaar card**
- Two tiles: **Add front** and **Add back**.
- Each tile opens a sheet: **Scan with camera**, **Upload from gallery / PDF**, or **Cancel**.
- Once added, a tile shows a thumbnail and **Front added · Replace** (tap to replace).

**Consent checkbox:** "The sewadar agrees to share their personal details with RSSB for storage and processing related to sewa."

Button: **Next: Review and Register** → Step 3.

### 6.3 Step 3 – Review
- Profile card: photo (tap **Retake** on it to open the camera; it returns to Review), full name, age and gender, mobile, and an **OPEN SEWADAR** badge.
- **Details** card with an **Edit** link (→ Step 1): name, mobile, date of birth, Aadhaar number masked as `XXXX XXXX 9012`, address, reference name and mobile, jatha satsang center.
- **Aadhaar card** card with an **Edit** link (→ Step 2): front and back thumbnails.

Button: **Register Open Sewadar** → Enrolled.

### 6.4 Enrolled
- Green tick, **Open Sewadar enrolled**, and the **Open Sewadar ID** (format `O` + number).
- **Mark IN for today** → Home, Open Sewadar tab, Individual, with the new person's name already searched so their card is ready to mark IN.
- **Enroll another** → Step 1 with an empty form (photo, Aadhaar and consent also cleared).
- **Back to attendance** → Home.

---

## 7. Menu (☰)

Opens a side panel over the screen. Tapping outside it closes it.

- **Logged in as** [Username], app version.
- **Attendance Date**, **Attendance Time**, **Dashboard**.
- **Day Summary Report**, **HOD Report**.
- **Enroll Open Sewadar** button → Step 1 with an empty form.
- **Logout**.

> Prototype note: only **Enroll Open Sewadar** works; the other menu items are placeholders.

---

## 8. Rules summary

| Rule | Where |
| --- | --- |
| Watch and Ward Sewa is offered only to regular sewadars | Regular result card |
| Individual search uses one field; digits search mobile or Aadhaar, text searches the name | Open → Individual |
| Search results replace the Enroll section while searching | Open → Individual |
| A failed search offers enrollment, prefilled with what was searched | Open → Individual |
| Jathas are found by jatha name, area or jathedar name | Open → Jatha |
| Jatha name = Jathedar-Area-Year | Open → Jatha |
| Member names are A–Z; the jathedar is tagged in place | Jatha member list |
| Only IN can be marked for a jatha | Jatha sticky bar |
| Who is already IN is not shown; anyone can be selected; re-marking an IN person does nothing | Jatha member list |
| The photo must be taken live; Aadhaar images may be scanned or uploaded | Enroll Step 2 |

---

## 9. Not built yet (prototype only)

- Field validation and error messages (required fields, 10-digit mobile, 12-digit Aadhaar, 6-digit PIN), and blocking **Next** until a step is complete.
- Real search, real jathas and members, and a real Open Sewadar ID.
- Real camera, file upload and saving to a server.
- Fixed times in confirmations (9:05 AM, 5:30 PM) stand in for the actual time.
- The other menu items (date, time, dashboard, reports, logout).
