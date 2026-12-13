# Heli & Kiran Wedding Website — Build Instructions

> **Purpose:** Single-file, mobile-first HTML wedding website accessed via QR code on a printed welcome poster.
> **Wedding Date:** January 18, 2027
> **Venue:** Villa Siena, Gilbert, AZ — Ceremony starts at 3:00 PM

---

## 1. Architecture

- **Single self-contained HTML file** — all CSS, JS, and images inline (no external dependencies except Google Fonts)
- **SPA-style navigation** — one `#home-page` div and multiple `.section-page` divs toggled via JS functions `showSection(id)` and `goHome()`
- **Mobile-first** — designed for phone screens (QR code access), responsive up to desktop
- **Current file size:** ~1,288 KB (mostly due to base64-embedded hero image)

---

## 2. Design System

### Colors (CSS Variables)
```css
:root {
  --cream: #faf6f1;      /* background */
  --maroon: #8b2e3b;      /* primary accent */
  --gold: #d4a574;         /* secondary accent */
  --brown: #5e3a2e;        /* body text */
  --muted-brown: #8b6f5e;  /* subtle text */
  --light-gold: #e8d5b8;   /* borders, light accents */
}
```

### Typography (Google Fonts)
- **Headings:** Cormorant Garamond (weights: 300–700, italic)
- **Body:** Lora (weights: 400–600, italic)
- Font import: `https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400&family=Lora:ital,wght@0,400;0,500;0,600;1,400&display=swap`

### General Styling
- Background: `var(--cream)` everywhere
- Cards: `.content-card` — white background, gold border-left, subtle shadow, rounded corners
- Buttons: `.nav-btn` — cream with gold border, maroon text, hover → maroon bg with cream text
- Back button: `.back-btn` — top-left of each section, `← Back`, calls `goHome()`
- Section titles: `.section-title` — Cormorant Garamond, maroon, centered, with gold decorative line below

---

## 3. Hero / Home Page (`#home-page`)

### Background Image
- Floral garland artwork (`Copy of Wedding invite.png`) embedded as **base64 PNG**
- Applied as `background-image` on the hero container
- CSS gradient overlay fades the artwork into cream at the bottom:
  ```css
  background: linear-gradient(to bottom, transparent 50%, var(--cream) 95%), url(data:image/png;base64,...);
  background-size: cover;
  background-position: top center;
  ```

### Content (top to bottom)
1. **Couple photo placeholder** — circular frame, centered (couple to provide photo later)
2. **Names:** "Heli & Kiran" — large Cormorant Garamond heading
3. **Date:** "January 18, 2027"
4. **Welcome message:**
   > "We're getting married! It is with great excitement that we invite you to share in an unforgettable celebration with the people we love most. This site is your guide to everything you need to know. See you at the party!"
5. **Navigation buttons** — 7 buttons in a grid:
   - Ceremony → `showSection('ceremony')`
   - Itinerary → `showSection('itinerary')`
   - Seating Chart → `showSection('seating')`
   - Menu → `showSection('menu')`
   - Livestream → `showSection('livestream')`
   - Photos → `showSection('photos')`
   - Registry → `showSection('registry')`

---

## 4. Ceremony Section (`#ceremony`)

16 Hindu wedding events in a vertical timeline layout. Each event has a title and description paragraph.

| # | Event | Description |
|---|-------|-------------|
| 1 | **Baraat** | The groom's grand entrance — Kiran arrives with family and friends in a joyful, music-filled procession. |
| 2 | **Ponkvu** | A warm welcoming ritual where the bride's family greets the groom and his family. |
| 3 | **Ganesh Pooja** | The ceremony begins with prayers to Lord Ganesh, the remover of obstacles, seeking blessings for a smooth journey ahead. |
| 4 | **Var Pooja** | The bride's parents honor the groom by washing his feet and offering prayers, welcoming him into the family. |
| 5 | **Kanya Aagman** | The bride's grand entrance — Heli arrives escorted by her maternal uncles. |
| 6 | **Jai Mala** | The exchange of garlands — Heli and Kiran place floral garlands around each other, symbolizing mutual acceptance and respect. |
| 7 | **Kanyadan & Hasta Melap** | The giving away of the bride and the joining of hands — the couple's hands are tied together with a sacred thread. |
| 8 | **Gath Bandhan** | The tying of the knot — the couple's garments are knotted together, symbolizing their eternal bond. |
| 9 | **Agni Pooja** | Prayers around the sacred fire, which serves as the divine witness to the marriage. |
| 10 | **Mangal Phera** | The couple takes four rounds around the sacred fire, each representing a life goal: Dharma, Artha, Kama, Moksha. |
| 11 | **Saptapadi** | The seven sacred steps taken together — each step is a vow for their life together. |
| 12 | **Mangal Sutra, Sindoor & Ring Exchange** | Kiran places the mangal sutra and sindoor, followed by the exchange of rings — symbols of love and commitment. |
| 13 | **Akhand Saubhagyavati** | Married women bless the bride with wishes for eternal marital bliss. |
| 14 | **Kansar** | The couple's first meal together — feeding each other a sweet dish to start their journey with sweetness. |
| 15 | **Aashirvaad** | Family and friends come forward to bless the newlywed couple. |
| 16 | **Vidaai** | The emotional farewell — the bride says goodbye to her family as she begins her new life. |

---

## 5. Itinerary Section (`#itinerary`)

Timeline layout with 5 events + a special henna note card:

| Time | Event |
|------|-------|
| 3:00 PM | Groom's Baraat Start |
| 3:15 PM | Groom Enters the Venue |
| 3:30 PM – 5:30 PM | Wedding Ceremony |
| 5:30 PM – 6:30 PM | Cocktail Hour |
| 6:30 PM – 10:00 PM | Dinner & Reception |

**Henna Artist note** (styled as a `.content-card` below the timeline):
> 🎨 **Henna Artist** available from 5:30 PM to 7:30 PM during cocktail hour and reception. In the lounge area next to ceremony hall.

---

## 6. Seating Chart Section (`#seating`)

### Guest Search
- Search bar at top with magnifying glass icon
- Placeholder text: "Find your table — type your name"
- Real-time filtering (2+ characters triggers search)
- Shows matching guest name + table assignment
- **Highlights the matching table on the floor plan** (turns maroon / gold ring for sweetheart)
- Tapping a search result also highlights that table AND shows the detail card

### Visual Floor Plan
- Container: 340px × 400px, cream gradient background, gold border, decorative corner accents
- **Dance floor:** centered with dotted circle border, labeled "DANCE FLOOR"
- **No venue labels** (no Bar, DJ, Buffet, Dessert labels — removed by request)
- **Symmetrical zigzag table layout** (matches venue PDF):

```
Row 1 (wide):    Table 7 (top:50px; left:45px)     Table 8 (top:50px; right:45px)
Row 2 (narrow):  Table 5 (top:135px; left:80px)     Table 6 (top:135px; right:80px)
Row 3 (wide):    Table 3 (top:230px; left:45px)     Table 4 (top:230px; right:45px)
Row 4 (narrow):  Table 1 (top:310px; left:80px)     Table 2 (top:310px; right:80px)
                        Sweetheart Table (bottom:14px, centered)
```

- Each table circle: 42×44px, gold border, white bg, Cormorant Garamond number
- Hover/active state: maroon bg, scale 1.15, cream text
- Sweetheart table: gradient maroon pill with "H ♥ K"
- Each table has an ID: `ft-1` through `ft-8`, `ft-sweetheart`
- Tapping a table circle shows a detail popup card with the guest list

### Guest Assignments

```javascript
var seatingData = {
  'sweetheart': { name: 'Sweetheart Table', guests: ['Heli Trivedi', 'Kiran Kumar'] },
  1: { name: 'Table 1', guests: ['Tushar Trivedi', 'Heena Trivedi', 'Dhruva Trivedi', 'Dhuraimani', 'Shobaamani', 'Sanjana', 'Raghuram Ramkrishnan', 'Indhu Raghuram', 'Sai Sasthik Raghuram'] },
  2: { name: 'Table 2', guests: ['Prakarsh Gurmule', 'Sofia Hidalgo', 'Omar Takadoum', "Omar's Girlfriend", 'Shahrukh Khan', 'Lauren Markham', 'Max Madden', 'David Akerman'] },
  3: { name: 'Table 3', guests: ['Sanjiv Suresh', 'Sai Karthik', 'Sumanth Kodandaram', 'Suganda Pitchiah', 'Sathya Ravichandran', 'Raavi Sathya', 'Santosh Guntakandla', 'Sandhya Gaddam'] },
  4: { name: 'Table 4', guests: ['Prathmesh Tare', 'Devansh Bhatia', 'Nitin Umredkar', 'Krishna Vishnumolakala', 'Abhilash Watpade', 'Mukul Shinde', 'Vitasta Pawar', 'Hridhay'] },
  5: { name: 'Table 5', guests: ['Kingsley Abhishek', 'Justin Dinius', 'Erica Dinius', 'Joanne Truong', 'Erica Pratt', 'Vamsi', 'Harshitha Koneru', "Matt O'Donnell"] },
  6: { name: 'Table 6', guests: ['Sarfraz Ahmad', 'Karen Ahmad', 'Kevin Cao', 'Editha Parcasio', 'Tanya Martinez', 'Felipe Martinez', 'Tuan Nguyen', "Tuan's Guest"] },
  7: { name: 'Table 7', guests: ['Leo Cota', 'Pilar Cota', 'Angel Soto', 'Maria Molleda', 'Laurent Dijon', 'Huguette Dijon', 'Marino', 'Yareli'] },
  8: { name: 'Table 8', guests: ['Andrew Lopez', 'Paula Henao', 'Ylian Cota', 'Giovanni Castanon'] }
};
```

### JavaScript Functions
- `searchGuest(query)` — filters guests, shows matches, auto-highlights table on floor plan
- `clearHighlights()` — removes `.active` from all floor-tables, resets sweetheart shadow
- `highlightTable(tableId)` — adds `.active` to matching `ft-N` element (or gold box-shadow for sweetheart)
- `showTable(id)` — shows detail popup card with guest list (does NOT clear highlights)
- `hideTable()` — hides detail card, clears highlights
- `renderAllTables()` — builds full "All Tables" guest list below the map

### "All Tables" Section
- Full guest list organized by table, displayed below the floor plan
- Each table is a card with the table name and guest list

---

## 7. Placeholder Sections (Content Pending)

### Menu (`#menu`)
> "Menu details coming soon — stay tuned for the delicious lineup!"
- Waiting on caterer descriptions

### Livestream (`#livestream`)
> "Livestream link will be shared closer to the wedding date."
- Link to be provided later

### Photos (`#photos`)
> "A shared photo album link will be available here — upload your photos from the celebration!"
- Shared Google Photos album to be set up later

### Registry (`#registry`)
- Links to: `https://www.theknot.com/us/heli-trivedi-and-kiran-kumar-jan-2027/registry`
- Styled as a centered card with a gold-bordered button
- Message: "Your presence is the greatest gift..."

---

## 8. Key JavaScript (Navigation)

```javascript
function showSection(id) {
  document.getElementById('home-page').style.display = 'none';
  document.querySelectorAll('.section-page').forEach(function(el) {
    el.style.display = 'none';
  });
  document.getElementById(id).style.display = 'block';
  window.scrollTo(0, 0);
}

function goHome() {
  document.querySelectorAll('.section-page').forEach(function(el) {
    el.style.display = 'none';
  });
  document.getElementById('home-page').style.display = 'block';
  window.scrollTo(0, 0);
}
```

---

## 9. Important Build Notes

1. **Base64 image:** The hero background is a ~960KB base64-encoded PNG. The source file is `Copy of Wedding invite.png`. Embed it as `data:image/png;base64,{encoded_string}` in the hero's CSS background.

2. **File size considerations:** Due to the embedded image, the HTML file is ~1.3MB. All edits in prior sessions were done via Python string replacement because the file is too large for standard editor read/replace tools.

3. **Mobile responsiveness:** At `max-width: 480px`, floor-table circles shrink to 38px and font sizes reduce. Test on mobile.

4. **Floor plan symmetry:** The zigzag pattern must be perfectly symmetrical. Each row's left and right tables share the same `top` value, and wide rows use 45px offsets while narrow rows use 80px offsets.

5. **No external dependencies** besides Google Fonts. Everything else is inline.

---

## 10. Remaining Work

| Task | Status |
|------|--------|
| Couple photo | Placeholder — waiting on photo from couple |
| Menu section | Placeholder — waiting on caterer descriptions |
| Livestream section | Placeholder — link to be shared later |
| Photos section | Placeholder — Google Photos album to be set up |
| Welcome poster with QR code | Not started — build after website is hosted |
| Hosting setup | Not started — help user deploy the HTML file |

---

## 11. Source Files

| File | Description |
|------|-------------|
| `wedding-website.html` | The main deliverable — single self-contained HTML file |
| `Copy of Wedding invite.png` | Floral garland artwork used as hero background (embedded as base64) |
| `Reception_Venue_Seating.pdf` | Venue floor plan sketch — reference for table layout |
