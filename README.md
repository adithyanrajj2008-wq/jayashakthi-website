# Jayashakthi Tours and Travels - Official Website

A modern, professional, fully responsive tourism website created for **Jayashakthi Tours and Travels**, a trusted tour operator based in Tamil Nadu.

> **Tagline:** “Discover Tamil Nadu. Experience India.”  
> **Brand Colors:** Heritage Temple Indigo (`#0e2744`), Saffron Amber / Temple Gold (`#d97706`), Plantation Emerald (`#047857`), and Ivory Sand canvas (`#faf9f6`).  
> **Design Requirement:** Strict zero-emoji policy in user interface (modern, crisp SVG icons used exclusively).

---

## Key Features & Highlights

- **Multi-Page Architecture:** 8 full pages designed with responsive grid, flexible layouts, and accessible semantic HTML5.
  1. **Home (`index.html`)** - Hero banner, quick package search tool, trust statistics, featured Indian destinations, popular tour packages, "Why Choose Us" cards, customer testimonials, quick lead inquiry form, and footer.
  2. **Tamil Nadu Tour Packages (`tamil-nadu-packages.html`)** - Complete catalog of Tamil Nadu routes with instant keyword search, duration filter (Short, Medium, Long), subcategory pills (Pilgrimage, Heritage, Hill Stations, Customized), and live sorting.
  3. **India Tour Packages (`india-packages.html`)** - Pan-India holiday circuits (Kerala, Goa, Rajasthan, Golden Triangle, Kashmir, Himachal, Northeast, Holy Tirthas, etc.) with dynamic filtering and sorting.
  4. **Package Details Page (`package-detail.html`)** - Loads all package data dynamically via `?id=...` parameter with cover banner, trip summary, bulleted highlights, day-by-day expandable itinerary accordion, side-by-side Inclusions & Exclusions, high-res photo gallery with click-to-lightbox, print/save itinerary trigger, and sticky booking inquiry card.
  5. **About Us (`about.html`)** - Company story, 12+ years heritage, mission & values, fleet safety standards, driver credentials, and senior-citizen care.
  6. **Services & Fleet (`services.html`)** - All 11 tour operator services detailed with feature checklists + full vehicle fleet showcase (Swift Dzire/Etios sedans, Toyota Innova, Innova Crysta luxury, 12-20 seater pushback Tempo Travellers).
  7. **Contact Us (`contact.html`)** - Comprehensive inquiry form with client-side validation (10-digit mobile check), direct WhatsApp chat generator, click-to-call links, Google Maps embed for Madurai Head Office, and branch office addresses (Chennai, Coimbatore, Trichy).
  8. **Custom Itinerary Planner (`custom-itinerary.html`)** - Interactive multi-step "Plan Your Trip" builder allowing guests to customize destinations, duration, traveler types, vehicle choice, hotel tier, and generate an instant structured quote request sent to WhatsApp.

---

## Tour Packages Included

### Tamil Nadu Packages:
1. `tn-chennai-mahabs-pondy` - Chennai, Mahabalipuram and Pondicherry Coastal Heritage Tour (4 Days / 3 Nights)
2. `tn-madurai-rameswaram-kanyakumari` - Madurai, Rameswaram and Kanyakumari Sacred South Tour (5 Days / 4 Nights)
3. `tn-ooty-coonoor-kodaikanal` - Ooty, Coonoor and Kodaikanal Hill Station Paradise (6 Days / 5 Nights)
4. `tn-thanjavur-trichy-chidambaram` - Thanjavur, Trichy and Chidambaram Chola Dynasty Heritage (4 Days / 3 Nights)
5. `tn-grand-temple-tour` - Tamil Nadu Grand Temple Tour (Navagraha & Divya Desam Circuit) (7 Days / 6 Nights)
6. `tn-heritage-culture-tour` - Tamil Nadu Heritage and Culture Tour (Chettinad, Thanjavur & Madurai) (6 Days / 5 Nights)
7. `tn-hill-station-tour` - Tamil Nadu Hill Station Grand Tour (Ooty, Kodaikanal & Yercaud) (5 Days / 4 Nights)
8. `tn-customized` - Customized Tamil Nadu Tailor-Made Tour (Flexible 3 to 15 Days)

### India Tour Packages:
9. `in-kerala-gods-own-country` - Kerala: God's Own Country (Munnar, Thekkady and Alleppey Houseboat) (5 Days / 4 Nights)
10. `in-karnataka-coorg` - Karnataka and Coorg (Mysore Royal Palace & Coffee Hills) (5 Days / 4 Nights)
11. `in-goa-beach-paradise` - Goa Beach Holiday and Portuguese Heritage (4 Days / 3 Nights)
12. `in-rajasthan-royal-heritage` - Royal Rajasthan (Jaipur, Jodhpur and Udaipur) (7 Days / 6 Nights)
13. `in-delhi-agra-jaipur-golden-triangle` - Golden Triangle Tour (Delhi, Agra and Jaipur) (5 Days / 4 Nights)
14. `in-himachal-shimla-manali` - Himachal Pradesh: Shimla, Kullu and Manali Snow Valley (6 Days / 5 Nights)
15. `in-kashmir-paradise-on-earth` - Kashmir: Paradise on Earth (Srinagar, Gulmarg and Pahalgam) (6 Days / 5 Nights)
16. `in-northeast-wonders` - Northeast India (Assam, Shillong and Cherrapunji) (6 Days / 5 Nights)
17. `in-north-india-pilgrimage` - North India Pilgrimage (Varanasi, Ayodhya and Prayagraj) (5 Days / 4 Nights)
18. `in-south-india-temple-circuit` - South India Grand Temple Circuit (Tamil Nadu, Kerala & Tirupati) (8 Days / 7 Nights)
19. `in-pan-india-customized` - Pan-India Tailor-Made & Custom Holiday Packages (Flexible)

---

## How to Edit Contact Info & Pricing

All company details, phone numbers, WhatsApp numbers, email addresses, office locations, and package details are centralized in:

📂 `js/data.js`

### 1. Change Phone & WhatsApp Numbers:
Edit the `SITE_CONFIG` object at the top of `js/data.js`:
```javascript
const SITE_CONFIG = {
  companyName: "Jayashakthi Tours and Travels",
  phonePrimary: "+91 98406 36072",
  phoneSecondary: "+91 98421 56340",
  phoneRaw: "+919840636072",
  whatsappNumber: "919840636072", // Enter without '+' sign for WhatsApp links
  email: "adithyanraj208@gmail.com",
  ...
}
```

### 2. Change Package Prices or Itineraries:
Locate the relevant package in `TOUR_PACKAGES` inside `js/data.js` and modify `startingPrice`, `priceDisplay`, `highlights`, or `itinerary`. Any changes will automatically update across cards, filters, and detail pages.

---

## How to Run & Preview Locally

1. **Option A (Direct in Browser):**
   Simply double-click on `index.html` to open it in any web browser (Chrome, Safari, Edge, Firefox).

2. **Option B (Local Web Server using Python):**
   In this directory, run:
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000` in your web browser.

---

## Deployment Options

This website is built with clean, standards-compliant static HTML5, CSS3, and modern Vanilla ES6+ JavaScript with zero build steps and zero dependencies. You can host it on:
- **Netlify / Vercel:** Drag and drop the folder or connect your Git repository.
- **GitHub Pages:** Push to repository and enable GitHub Pages on the root directory.
- **Firebase Hosting:** Run `firebase init hosting` and deploy.
- **Any cPanel / Apache / Nginx Web Server:** Upload all files directly to `public_html`.
