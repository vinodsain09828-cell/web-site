# Shree Shiv Shakti Enterprises — Official Multi-Page Website

A high-performance, modern, multi-page solar energy website for **Shree Shiv Shakti Enterprises**, Jaipur, Rajasthan.

## Business Information (Google Listing)
- **Business Name:** Shree Shiv Shakti Enterprises (एस के सोलर / Shree Shiv Shakti Enterprises Company)
- **Address:** Shop No. 4, Govind Plaza, Near Viverio School, Tirupati Town, Jhotwara, Jaipur, Rajasthan 302012, India
- **Landmark:** Near Viverio School
- **Phone / Mobile:** `+91 96802 84001`
- **WhatsApp Direct:** `https://wa.me/919680284001`
- **Rating:** 4.9 / 5.0
- **Google Reviews:** 41
- **Google Status:** Open
- **Closing Time:** 10 PM

---

## Theme Colors & Fonts (कलर व फॉन्ट)

To customize the website theme, edit the CSS variables inside `:root` in [assets/styles.css](assets/styles.css):

```css
:root {
  --primary: #064e3b;          /* Main brand color */
  --primary-dark: #022c22;     /* Dark shade for header/footer */
  --accent: #10b981;           /* Buttons & high-visibility highlights */
  --accent-hover: #059669;     /* Button hover state */
  --bg-page: #f4f8f6;          /* Page background */
  --font-heading: 'Outfit', sans-serif;
  --font-body: 'DM Sans', sans-serif;
  --radius-card: 18px;         /* Corner roundness */
}
```

---

## Pages Included
- **Home (`index.html`):** Hero section with PM Surya Ghar preview, stats counter, core services, why choose Shree Shiv Shakti Enterprises, Google verified reviews, interactive FAQ, and CTA.
- **About Us (`about.html`):** Company background in Jaipur, technical standards, component quality, and values.
- **Services (`services.html`):** 5 detailed service cards with direct WhatsApp enquiry buttons.
- **Projects (`projects.html`):** Installation gallery with interactive filter tabs (All, Residential, Commercial, Agricultural) and lightbox modal.
- **Solar Calculator (`calculator.html`):** Illustrative solar estimate, subsidy eligibility fields, and direct WhatsApp enquiry generator. Actual subsidy and savings must be confirmed separately.
- **Contact Us (`contact.html`):** Complete address, phone, directions guide, and WhatsApp enquiry form.
- **404 Page (`404.html`):** Clean page-not-found layout.

---

## Run Locally

```powershell
# In PowerShell:
python -m http.server 8000
# or
npx serve .
```
Then open `http://localhost:8000` in your web browser.
