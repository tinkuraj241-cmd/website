# Ex.05 Restaurant Website
# Date: 16-11-2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Yaazhi Heritage | யாழ் பாரம்பரிய உணவகம் — Luxury Tamil Fine Dining</title>
  <style>
    /* ==========================================================================
       LUXURY TAMIL COLOR SCHEME (Include in Lab Report):
       - Royal Temple Maroon (Primary): #4A0E17
       - Deep Velvet Burgundy (Dark Accent): #2C060C
       - Antique Temple Gold (Luxury Accent): #D4AF37
       - Champagne Gold (Soft Highlight): #F3E5AB
       - Warm Ivory Silk (Background): #FAF6F0
       - Banana Leaf Emerald (Heritage Accent): #1B4332
       - Charcoal Ink (Body Text): #1C1917
       ========================================================================== */

    :root {
      --maroon: #4A0E17;
      --burgundy: #2C060C;
      --gold: #D4AF37;
      --champagne: #F3E5AB;
      --ivory: #FAF6F0;
      --cream: #F2EBE0;
      --emerald: #1B4332;
      --ink: #1C1917;
      --muted: #57534E;
      --white: #FFFFFF;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Georgia, "Times New Roman", serif;
      background-color: var(--ivory);
      color: var(--ink);
      line-height: 1.65;
    }

    /* ================= NAVIGATION BAR (4 MENUS) ================= */
    header {
      background-color: var(--burgundy);
      border-bottom: 2px solid var(--gold);
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
    }

    .nav-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 16px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .brand {
      display: flex;
      flex-direction: column;
    }

    .brand-title {
      color: var(--gold);
      font-size: 1.55rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      font-weight: bold;
    }

    .brand-tamil {
      color: var(--champagne);
      font-size: 0.85rem;
      letter-spacing: 1px;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 28px;
      flex-wrap: wrap;
    }

    nav a {
      color: var(--ivory);
      text-decoration: none;
      font-size: 0.95rem;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      padding-bottom: 4px;
      border-bottom: 2px solid transparent;
      transition: color 0.3s ease, border-color 0.3s ease;
    }

    nav a:hover {
      color: var(--gold);
      border-bottom-color: var(--gold);
    }

    /* ================= HOME / HERO SECTION ================= */
    .hero {
      min-height: 88vh;
      background:
        linear-gradient(rgba(44, 6, 12, 0.72), rgba(28, 25, 23, 0.82)),
        url("https://images.unsplash.com/photo-1585937421612-70a008356fbe?auto=format&fit=crop&w=1800&q=80") center/cover no-repeat;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 60px 24px;
      border-bottom: 4px solid var(--gold);
    }

    .hero-box {
      max-width: 850px;
      padding: 48px 36px;
      border: 1px solid rgba(212, 175, 55, 0.55);
      background-color: rgba(44, 6, 12, 0.55);
      backdrop-filter: blur(4px);
    }

    .hero-kicker {
      color: var(--gold);
      letter-spacing: 3px;
      text-transform: uppercase;
      font-size: 0.9rem;
      margin-bottom: 12px;
    }

    .hero h1 {
      color: var(--white);
      font-size: 3.1rem;
      line-height: 1.2;
      margin-bottom: 10px;
      letter-spacing: 1px;
    }

    .hero-tamil-heading {
      color: var(--champagne);
      font-size: 1.4rem;
      margin-bottom: 20px;
    }

    .hero p {
      color: var(--ivory);
      font-size: 1.1rem;
      max-width: 680px;
      margin: 0 auto 30px;
    }

    .hero-buttons {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .btn-gold {
      background-color: var(--gold);
      color: var(--burgundy);
      padding: 13px 28px;
      text-decoration: none;
      font-weight: bold;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      font-size: 0.88rem;
      border: 1px solid var(--gold);
      transition: all 0.3s ease;
    }

    .btn-gold:hover {
      background-color: transparent;
      color: var(--gold);
    }

    .btn-outline {
      background-color: transparent;
      color: var(--ivory);
      padding: 13px 28px;
      text-decoration: none;
      font-weight: bold;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      font-size: 0.88rem;
      border: 1px solid var(--ivory);
      transition: all 0.3s ease;
    }

    .btn-outline:hover {
      border-color: var(--gold);
      color: var(--gold);
    }

    /* ================= SHARED SECTION STYLING ================= */
    section {
      padding: 80px 24px;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
    }

    .section-header {
      text-align: center;
      margin-bottom: 50px;
    }

    .section-tag {
      color: var(--emerald);
      text-transform: uppercase;
      letter-spacing: 2.5px;
      font-size: 0.85rem;
      font-weight: bold;
    }

    .section-header h2 {
      color: var(--maroon);
      font-size: 2.4rem;
      margin: 8px 0;
    }

    .gold-divider {
      width: 90px;
      height: 3px;
      background-color: var(--gold);
      margin: 14px auto 0;
    }

    /* ================= HERITAGE HIGHLIGHTS (PART OF HOME) ================= */
    .heritage-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 28px;
      margin-top: 20px;
    }

    .heritage-card {
      background-color: var(--white);
      border: 1px solid #E5DCCB;
      border-top: 4px solid var(--maroon);
      padding: 32px 26px;
      text-align: center;
      box-shadow: 0 6px 20px rgba(28, 25, 23, 0.06);
    }

    .heritage-card h3 {
      color: var(--maroon);
      margin-bottom: 10px;
      font-size: 1.3rem;
    }

    .heritage-card p {
      color: var(--muted);
      font-size: 0.96rem;
    }

    /* ================= MENU PAGE SECTION (14 ITEMS) ================= */
    #menu {
      background-color: var(--cream);
      border-top: 1px solid #E2D5BE;
      border-bottom: 1px solid #E2D5BE;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 28px;
    }

    .menu-card {
      background-color: var(--white);
      border: 1px solid #DFD3BC;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 8px 22px rgba(44, 6, 12, 0.08);
      transition: transform 0.25s ease;
    }

    .menu-card:hover {
      transform: translateY(-5px);
      border-color: var(--gold);
    }

    .menu-img-wrap {
      position: relative;
      height: 205px;
      overflow: hidden;
      background-color: var(--burgundy);
    }

    .menu-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .region-badge {
      position: absolute;
      top: 12px;
      left: 12px;
      background-color: var(--burgundy);
      color: var(--gold);
      border: 1px solid var(--gold);
      padding: 4px 10px;
      font-size: 0.72rem;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .menu-body {
      padding: 20px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .menu-title-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 10px;
      margin-bottom: 4px;
    }

    .menu-title-row h3 {
      color: var(--maroon);
      font-size: 1.15rem;
    }

    .price {
      color: var(--emerald);
      font-weight: bold;
      font-size: 1.05rem;
      white-space: nowrap;
    }

    .tamil-dish-name {
      color: #8C6D1F;
      font-size: 0.86rem;
      margin-bottom: 10px;
      font-style: italic;
    }

    .menu-body p {
      color: var(--muted);
      font-size: 0.9rem;
    }

    /* ================= ADMINISTRATION SECTION (6 PEOPLE) ================= */
    #administration {
      background-color: var(--ivory);
    }

    .admin-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 30px;
    }

    .admin-card {
      background-color: var(--white);
      border: 1px solid #E2D5BE;
      padding: 28px 22px;
      text-align: center;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
      border-bottom: 4px solid var(--gold);
    }

    .admin-photo {
      width: 125px;
      height: 125px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid var(--gold);
      padding: 3px;
      background-color: var(--maroon);
      margin-bottom: 16px;
    }

    .admin-card h3 {
      color: var(--maroon);
      font-size: 1.22rem;
      margin-bottom: 4px;
    }

    .designation {
      color: var(--emerald);
      font-weight: bold;
      text-transform: uppercase;
      font-size: 0.8rem;
      letter-spacing: 1.2px;
      margin-bottom: 12px;
    }

    .admin-card p {
      color: var(--muted);
      font-size: 0.9rem;
    }

    /* ================= CONTACT US SECTION ================= */
    #contact {
      background-color: var(--maroon);
      color: var(--ivory);
      border-top: 4px solid var(--gold);
    }

    #contact .section-tag {
      color: var(--champagne);
    }

    #contact .section-header h2 {
      color: var(--gold);
    }

    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 36px;
      align-items: start;
    }

    .contact-info-box {
      background-color: var(--burgundy);
      border: 1px solid rgba(212, 175, 55, 0.45);
      padding: 32px;
    }

    .contact-info-box h3 {
      color: var(--gold);
      margin-bottom: 18px;
      font-size: 1.4rem;
    }

    .contact-item {
      margin-bottom: 18px;
    }

    .contact-label {
      color: var(--champagne);
      text-transform: uppercase;
      font-size: 0.8rem;
      letter-spacing: 1.5px;
      display: block;
      margin-bottom: 4px;
    }

    .contact-value {
      color: var(--white);
      font-size: 1rem;
    }

    .reservation-form {
      background-color: var(--burgundy);
      border: 1px solid rgba(212, 175, 55, 0.45);
      padding: 32px;
    }

    .reservation-form h3 {
      color: var(--gold);
      margin-bottom: 18px;
      font-size: 1.4rem;
    }

    .form-group {
      margin-bottom: 16px;
    }

    .form-group label {
      display: block;
      color: var(--champagne);
      font-size: 0.85rem;
      margin-bottom: 6px;
      letter-spacing: 1px;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 11px 14px;
      background-color: var(--ivory);
      border: 1px solid var(--gold);
      color: var(--ink);
      font-family: Georgia, serif;
      font-size: 0.95rem;
    }

    .submit-btn {
      background-color: var(--gold);
      color: var(--burgundy);
      border: none;
      padding: 13px 28px;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      cursor: pointer;
      width: 100%;
      font-family: Georgia, serif;
    }

    .submit-btn:hover {
      background-color: var(--champagne);
    }

    /* ================= FOOTER ================= */
    footer {
      background-color: #190306;
      color: var(--champagne);
      text-align: center;
      padding: 28px 20px;
      border-top: 2px solid var(--gold);
      font-size: 0.92rem;
    }

    .student-credit {
      color: var(--gold);
      font-weight: bold;
      margin-top: 8px;
      font-size: 1rem;
      letter-spacing: 0.5px;
    }

    .palette-note {
      color: #B8A99A;
      font-size: 0.8rem;
      margin-top: 8px;
    }

    @media (max-width: 768px) {
      .hero h1 {
        font-size: 2.2rem;
      }
      .nav-container {
        justify-content: center;
        text-align: center;
      }
    }
  </style>
</head>
<body>

  <!-- ================= HEADER & 4 NAVIGATION MENUS ================= -->
  <header>
    <div class="nav-container">
      <div class="brand">
        <span class="brand-title">Yaazhi Heritage</span>
        <span class="brand-tamil">யாழ் பாரம்பரிய உணவகம் • Royal Tamil Cuisine</span>
      </div>
      <nav aria-label="Primary Navigation">
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#menu">Menu</a></li>
          <li><a href="#administration">Administration</a></li>
          <li><a href="#contact">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- ================= 1. HOME PAGE SECTION ================= -->
  <section id="home" class="hero">
    <div class="hero-box">
      <p class="hero-kicker">Est. 1998 • Chennai, Tamil Nadu</p>
      <h1>A Royal Symphony of Tamil Culinary Heritage</h1>
      <p class="hero-tamil-heading">அறுசுவை விருந்து • Virundhombal Redefined</p>
      <p>
        Experience centuries-old recipes from the royal kitchens of Chettinad, Madurai, Thanjavur, and Kongunadu—hand-ground on granite ammikkal stones and served with timeless Tamil hospitality.
      </p>
      <div class="hero-buttons">
        <a href="#menu" class="btn-gold">Explore Royal Menu</a>
        <a href="#contact" class="btn-outline">Reserve a Table</a>
      </div>
    </div>
  </section>

  <!-- HERITAGE PILLARS -->
  <section>
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Our Culinary Philosophy</span>
        <h2>The Six Tastes of Tamil Tradition (அறுசுவை)</h2>
        <div class="gold-divider"></div>
      </div>
      <div class="heritage-grid">
        <div class="heritage-card">
          <h3>Stone-Ground Masalas</h3>
          <p>Every spice blend is sun-dried and freshly ground on traditional black granite stones to preserve essential oils and deep aroma.</p>
        </div>
        <div class="heritage-card">
          <h3>Brass &amp; Clay Cookware</h3>
          <p>Slow-simmered in seasoned bronze urulis and earthenware pots for authentic depth, texture, and nutritional balance.</p>
        </div>
        <div class="heritage-card">
          <h3>Virundhombal Hospitality</h3>
          <p>Rooted in Sangam-era traditions where every guest is welcomed as royalty with fresh banana leaves and warm filter coffee.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= 2. MENU PAGE SECTION (14 TAMIL DISHES) ================= -->
  <section id="menu">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Royal Degustation &amp; À La Carte</span>
        <h2>Signature Tamil Cuisine Menu</h2>
        <div class="gold-divider"></div>
      </div>

      <div class="menu-grid">
        <!-- Item 1 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Thanjavur</span>
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=800&q=80" alt="Traditional Elai Sapadu Banana Leaf Feast">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Thanjavur Maharaja Elai Sapadu</h3>
                <span class="price">₹650</span>
              </div>
              <div class="tamil-dish-name">தஞ்சாவூர் வாழை இலை விருந்து</div>
              <p>21-item royal vegetarian feast served on tender banana leaf with paruppu, sambar, vatha kuzhambu, poriyal, appalam, and payasam.</p>
            </div>
          </div>
        </article>

        <!-- Item 2 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Chettinad</span>
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=800&q=80" alt="Chettinad Kozhi Varuval">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Chettinad Kozhi Varuval</h3>
                <span class="price">₹480</span>
              </div>
              <div class="tamil-dish-name">செட்டிநாடு கோழி வறுவல்</div>
              <p>Country chicken pan-roasted with Tellicherry black pepper, kalpasi (stone flower), star anise, shallots, and fresh curry leaves.</p>
            </div>
          </div>
        </article>

        <!-- Item 3 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Madurai</span>
            <img src="https://images.unsplash.com/photo-1668236543090-82eba5ee5976?auto=format&fit=crop&w=800&q=80" alt="Madurai Kari Dosa">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Madurai Malli Kari Dosa</h3>
                <span class="price">₹420</span>
              </div>
              <div class="tamil-dish-name">மதுரை கறி தோசை</div>
              <p>Three-layered thick rice-lentil griddle crepe topped with slow-braised spiced minced lamb and farm-fresh egg glaze.</p>
            </div>
          </div>
        </article>

        <!-- Item 4 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Dindigul</span>
            <img src="https://images.unsplash.com/photo-1563379091339-03b21ab4a4f8?auto=format&fit=crop&w=800&q=80" alt="Dindigul Seeraga Samba Mutton Biryani">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Dindigul Seeraga Samba Biryani</h3>
                <span class="price">₹560</span>
              </div>
              <div class="tamil-dish-name">திண்டுக்கல் சீரகச் சம்பா பிரியாணி</div>
              <p>Aromatic short-grain seeraga samba rice dum-cooked with tender goat cuts, curd, mint, and hand-pounded whole spices.</p>
            </div>
          </div>
        </article>

        <!-- Item 5 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Karaikudi</span>
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=800&q=80" alt="Karaikudi Nandu Masala">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Karaikudi Nandu Pepper Masala</h3>
                <span class="price">₹690</span>
              </div>
              <div class="tamil-dish-name">காரைக்குடி நண்டு மசாலா</div>
              <p>Fresh Coromandel blue swimmer crab simmered in roasted coconut, fennel, and crushed black pepper gravy.</p>
            </div>
          </div>
        </article>

        <!-- Item 6 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Nagapattinam</span>
            <img src="https://images.unsplash.com/photo-1626777552726-4a6b54c97e46?auto=format&fit=crop&w=800&q=80" alt="Nagapattinam Meen Kuzhambu">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Nagapattinam Vanjaram Meen Kuzhambu</h3>
                <span class="price">₹590</span>
              </div>
              <div class="tamil-dish-name">நாகப்பட்டினம் மீன் குழம்பு</div>
              <p>King seer fish steaks poached in an earthenware pot with aged tamarind, gingelly oil, fenugreek, and pearl onions.</p>
            </div>
          </div>
        </article>

        <!-- Item 7 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Chennai</span>
            <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?auto=format&fit=crop&w=800&q=80" alt="Ghee Roast Masala Dosa">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Golden Nei Roast Masala Dosa</h3>
                <span class="price">₹260</span>
              </div>
              <div class="tamil-dish-name">நெய் ரோஸ்ட் மசாலா தோசை</div>
              <p>Crisp golden crepe brushed with pure cow ghee, stuffed with turmeric-tempered potato masala, served with three chutneys.</p>
            </div>
          </div>
        </article>

        <!-- Item 8 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Kongunadu</span>
            <img src="https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=800&q=80" alt="Pallipalayam Chicken">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Kongu Pallipalayam Chicken</h3>
                <span class="price">₹450</span>
              </div>
              <div class="tamil-dish-name">பள்ளிபாளையம் சிக்கன்</div>
              <p>Erode specialty crafted with tender chicken, hand-sliced coconut bites, dry red chillies, shallots, and cold-pressed gingelly oil.</p>
            </div>
          </div>
        </article>

        <!-- Item 9 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Chettinad</span>
            <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?auto=format&fit=crop&w=800&q=80" alt="Kuzhi Paniyaram">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Kara Kuzhi Paniyaram Platter</h3>
                <span class="price">₹240</span>
              </div>
              <div class="tamil-dish-name">கார குழிப் பணியாரம்</div>
              <p>Crisp-edged, pillowy steamed dumplings tempered with mustard seeds, chana dal, green chillies, and kara chutney.</p>
            </div>
          </div>
        </article>

        <!-- Item 10 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Madurai</span>
            <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?auto=format&fit=crop&w=800&q=80" alt="Kothu Parotta">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Madurai Salna Kothu Parotta</h3>
                <span class="price">₹340</span>
              </div>
              <div class="tamil-dish-name">மதுரை கொத்து பரோட்டா</div>
              <p>Flaky Malabar-style layered parotta minced on an iron tawa with aromatic pepper salna, curry leaves, and caramelized onions.</p>
            </div>
          </div>
        </article>

        <!-- Item 11 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Kanchipuram</span>
            <img src="https://images.unsplash.com/photo-1630409346824-4f0e7b080087?auto=format&fit=crop&w=800&q=80" alt="Kanchipuram Idli and Medu Vada">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Kanchipuram Temple Idli &amp; Vada</h3>
                <span class="price">₹220</span>
              </div>
              <div class="tamil-dish-name">காஞ்சிபுரம் இட்லி &amp; மெது வடை</div>
              <p>Steamed cumin-pepper-ginger temple idlis paired with crispy urad dal medu vada and arachuvitta sambar.</p>
            </div>
          </div>
        </article>

        <!-- Item 12 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Tirunelveli</span>
            <img src="https://images.unsplash.com/photo-1605197161470-5d2a9af0ac7e?auto=format&fit=crop&w=800&q=80" alt="Tirunelveli Wheat Halwa">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Tirunelveli Iruttu Kadai Halwa</h3>
                <span class="price">₹280</span>
              </div>
              <div class="tamil-dish-name">திருநெல்வேலி கோதுமை அல்வா</div>
              <p>Glossy, slow-caramelized samba wheat milk halwa cooked in pure ghee and studded with golden-roasted cashews.</p>
            </div>
          </div>
        </article>

        <!-- Item 13 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Thanjavur</span>
            <img src="https://images.unsplash.com/photo-1571115177098-24ec42ed204d?auto=format&fit=crop&w=800&q=80" alt="Paruppu Payasam">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Paasi Paruppu Karupatti Payasam</h3>
                <span class="price">₹250</span>
              </div>
              <div class="tamil-dish-name">பாசிப்பருப்பு கருப்பட்டி பாயசம்</div>
              <p>Velvety roasted moong dal dessert sweetened with Udangudi palm jaggery, coconut milk, and green cardamom.</p>
            </div>
          </div>
        </article>

        <!-- Item 14 -->
        <article class="menu-card">
          <div class="menu-img-wrap">
            <span class="region-badge">Kumbakonam</span>
            <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&w=800&q=80" alt="Kumbakonam Degree Filter Coffee">
          </div>
          <div class="menu-body">
            <div>
              <div class="menu-title-row">
                <h3>Kumbakonam Degree Filter Kaapi</h3>
                <span class="price">₹160</span>
              </div>
              <div class="tamil-dish-name">கும்பகோணம் டிகிரி பில்டர் காபி</div>
              <p>First-press Chikmagalur peaberry decoction frothed with farm-fresh boiled milk in a traditional brass davara-tumbler.</p>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= 3. ADMINISTRATION PAGE SECTION (6 PEOPLE) ================= -->
  <section id="administration">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Custodians of Tradition</span>
        <h2>Executive Administration &amp; Culinary Leadership</h2>
        <div class="gold-divider"></div>
      </div>

      <div class="admin-grid">
        <!-- Person 1 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=400&q=80" alt="Sundaresan Natarajan">
          <h3>Sundaresan Natarajan</h3>
          <div class="designation">Founder &amp; Managing Director</div>
          <p>Preserves authentic Tamil culinary heritage for over 28 years, curating heirloom recipes from Thanjavur and Karaikudi.</p>
        </article>

        <!-- Person 2 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=400&q=80" alt="Chef Meenakshi Sundaram">
          <h3>Chef Meenakshi Sundaram</h3>
          <div class="designation">Executive Master Chef</div>
          <p>Renowned specialist in Chettinad spice alchemy and traditional slow-fire brass vessel cooking techniques.</p>
        </article>

        <!-- Person 3 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80" alt="Kavitha Rajagopalan">
          <h3>Kavitha Rajagopalan</h3>
          <div class="designation">General Manager — Operations</div>
          <p>Oversees fine-dining service excellence, private royal banquet curation, and guest experience across all dining halls.</p>
        </article>

        <!-- Person 4 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?auto=format&fit=crop&w=400&q=80" alt="Chef Aravindhan Selvam">
          <h3>Chef Aravindhan Selvam</h3>
          <div class="designation">Head of Traditional Sweets &amp; Filter Kaapi</div>
          <p>Master artisan behind our Tirunelveli halwa, palm-jaggery payasams, and signature Kumbakonam degree coffee bar.</p>
        </article>

        <!-- Person 5 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=400&q=80" alt="Ananya Subramanian">
          <h3>Ananya Subramanian</h3>
          <div class="designation">Director of Guest Relations &amp; Events</div>
          <p>Leads bespoke Virundhombal hospitality, cultural Carnatic evenings, and VIP diplomatic dining protocol.</p>
        </article>

        <!-- Person 6 -->
        <article class="admin-card">
          <img class="admin-photo" src="https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=400&q=80" alt="Karthikeyan Balasubramanian">
          <h3>Karthikeyan Balasubramanian</h3>
          <div class="designation">Head of Organic Sourcing &amp; Quality</div>
          <p>Partners directly with organic farmers in Pollachi, Erode, and Thanjavur for heirloom rice, spices, and cold-pressed oils.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= 4. CONTACT US PAGE SECTION ================= -->
  <section id="contact">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Visit Us in Chennai</span>
        <h2>Contact Us &amp; Table Reservations</h2>
        <div class="gold-divider"></div>
      </div>

      <div class="contact-grid">
        <div class="contact-info-box">
          <h3>Yaazhi Heritage Flagship</h3>

          <div class="contact-item">
            <span class="contact-label">Restaurant Address</span>
            <p class="contact-value">
              No. 42, Maharaja Palace Road, Poes Garden,<br>
              Teynampet, Chennai – 600086, Tamil Nadu, India
            </p>
          </div>

          <div class="contact-item">
            <span class="contact-label">Telephone &amp; Concierge</span>
            <p class="contact-value">+91 44 2432 8899 / +91 98401 77654</p>
          </div>

          <div class="contact-item">
            <span class="contact-label">Official E-Mail</span>
            <p class="contact-value">reservations@yaazhiheritage.in</p>
          </div>

          <div class="contact-item">
            <span class="contact-label">Dining Hours</span>
            <p class="contact-value">
              Lunch Virundhu: 12:00 PM – 3:30 PM<br>
              Royal Dinner: 7:00 PM – 11:00 PM (Open All Days)
            </p>
          </div>
        </div>

        <form class="reservation-form" action="#contact">
          <h3>Reserve Your Royal Table</h3>
          <div class="form-group">
            <label for="guest-name">Full Name</label>
            <input type="text" id="guest-name" name="guest-name" placeholder="Enter your name" required>
          </div>
          <div class="form-group">
            <label for="guest-phone">Phone Number</label>
            <input type="tel" id="guest-phone" name="guest-phone" placeholder="+91 98XXX XXXXX" required>
          </div>
          <div class="form-group">
            <label for="guest-date">Preferred Date &amp; Guests</label>
            <input type="text" id="guest-date" name="guest-date" placeholder="e.g., Saturday, 8:00 PM — 4 Guests" required>
          </div>
          <div class="form-group">
            <label for="guest-notes">Special Dietary or Banana Leaf Feast Request</label>
            <textarea id="guest-notes" name="guest-notes" rows="3" placeholder="Mention preferences if any..."></textarea>
          </div>
          <button type="submit" class="submit-btn">Confirm Reservation</button>
        </form>
      </div>
    </div>
  </section>

  <!-- ================= FOOTER WITH NAME ================= -->
  <footer>
    <p>&copy; 2026 Yaazhi Heritage (யாழ் பாரம்பரிய உணவகம்). All Rights Reserved.</p>
    <p class="student-credit">Designed &amp; Developed by: TINKURAJ M </p>
    <p class="palette-note">
      Color Scheme: Royal Temple Maroon (#4A0E17), Velvet Burgundy (#2C060C), Antique Temple Gold (#D4AF37), Warm Ivory Silk (#FAF6F0) &amp; Banana Leaf Emerald (#1B4332)
    </p>
  </footer>

</body>
</html>

```

# OUTPUT:
![alt text](<Screenshot 2026-12-10 103755.png>)
![alt text](<Screenshot 2026-12-10 103814.png>)
![alt text](<Screenshot 2026-12-10 103839.png>)
![alt text](<Screenshot 2026-12-10 103900.png>)
![alt text](<Screenshot 2026-12-10 104110.png>)
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
