# Sewadar Attendance – Enroll Open Sewadar (prototype)

A clickable prototype of the **Enroll Open Sewadar** flow for the Sewadar Attendance app. It lets attendants register volunteers who join construction sewa without being registered sewadars.

It's a single HTML file with no build step and no backend. Data typed in stays in the browser's memory and is lost on reload.

## Run it

Open `index.html` in any browser. On a computer it shows inside a phone frame; on a phone it fills the screen.

### Jump to a screen

Add these to the URL:

| URL | Shows |
| --- | --- |
| `index.html` | Home screen |
| `index.html?tab=open` | Home with the Open Sewadar tab open |
| `index.html?tab=jatha` | Open Sewadar tab, Jatha attendance |
| `index.html?screen=menu` | Home with the menu open |
| `index.html?screen=step1&demo=1` | Step 1 – Details, filled with sample data |
| `index.html?screen=step2&demo=1` | Step 2 – Photo & Aadhaar card |
| `index.html?screen=review&demo=1` | Step 3 – Review |
| `index.html?screen=camera` | Photo capture |
| `index.html?screen=success&demo=1` | Enrolled |

## The flow

1. **Home – Mark Attendance**, with two tabs:
   - **Regular Sewadar** (open by default) searches by first name or GR number, plus optional middle and last name. Tap a result to mark **IN** or **OUT** (with the Watch and Ward Sewa option).
   - **Open Sewadar** has an *Individual / Jatha* switch:
     - **Individual** (default) searches a registered open sewadar in one field by name, mobile number or Aadhaar number. Tap a result to mark **IN** or **OUT** (open sewadars don't get the Watch and Ward Sewa option). If nobody matches, a **No Sewadar found** message offers **Enroll Open Sewadar**, with whatever was searched (name, mobile or Aadhaar) already filled in. Below the search sits **Enroll Open Sewadar → Start Registration** for someone new; search results take its place while a search is in progress.
     - **Jatha** marks a group. Search by **jatha name, area or Jathedar's name**; each result leads with the jatha name (Jathedar-Area-Year, e.g. Raje-Pimpri-2026), then the jathedar, the area and the number of sewadars. Pick one to see the jathedar's details and a list of member names. Tick members one by one, or **Select all**. A bar pinned to the bottom counts how many are selected, and **Mark IN** marks them. Only IN is marked here. The list does not show who is already IN; anyone can be selected, and marking someone who is already IN changes nothing.

   The ☰ menu also has an **Enroll Open Sewadar** button above Logout.
2. **Step 1 – Details.**
   - Personal details: first and last name, gender, date of birth (age is calculated), mobile, Aadhaar number.
   - Address: flat/building, area, city, PIN, state.
   - Reference: reference name and mobile number, and jatha satsang center.
3. **Step 2 – Photo & Aadhaar card.** The person's photo is taken on the spot with the camera (gallery isn't allowed). The Aadhaar card front and back can be scanned or uploaded. A consent checkbox follows.
4. **Step 3 – Review.** A summary with an Edit link for each section. Tap the photo to retake it.
5. **Enrolled.** Shows the Open Sewadar ID (format `O` + number), with options to mark IN, enroll another or go back.

The app header stays on every form step; tapping **Sewadar Attendance** returns home. A sticky bar under it shows the step title and progress.

## Not built yet (prototype only)

- Field validation and error messages (required fields, 10-digit mobile, 12-digit Aadhaar, 6-digit PIN)
- Real camera, file upload and saving to a server
- Real search results, jathas and member photos, and the Open Sewadar ID. The names, numbers, `[Username]` and `O[NUMBER]` are placeholders.

## Publish with GitHub Pages

1. In the repository, go to **Settings → Pages**.
2. Under *Build and deployment*, set **Source** to *Deploy from a branch*, then choose the `main` branch and the `/ (root)` folder, and click **Save**.
3. After a minute the prototype is live at `https://<your-username>.github.io/<repository-name>/`.
