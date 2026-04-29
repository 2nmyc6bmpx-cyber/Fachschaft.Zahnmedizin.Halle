<!DOCTYPE html>

<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fachschaft Zahnmedizin</title>

  <!-- Google Fonts: Playfair Display (Überschriften) + DM Sans (Fließtext) -->

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <style>
    /* =====================================================
       CSS VARIABLEN – Zentrale Farb- und Schrift-Definitionen
       ===================================================== */
    :root {
      --blue-900: #0a1f44;   /* Dunkelblau: Hauptfarbe */
      --blue-700: #1a3a6b;   /* Mittelblau: Akzente */
      --blue-400: #4a80c4;   /* Hellblau: Hover, Icons */
      --blue-100: #ddeaf7;   /* Sehr helles Blau: Hintergründe */
      --cream:    #f7f9fc;   /* Off-White: Seitenhintergrund */
      --white:    #ffffff;
      --gray-300: #c8d0dc;
      --gray-600: #5a6478;
      --gray-800: #2e3a4e;

      --font-display: 'Playfair Display', Georgia, serif;
      --font-body:    'DM Sans', sans-serif;

      --radius-sm: 6px;
      --radius-md: 14px;
      --radius-lg: 24px;

      --shadow-card: 0 4px 24px rgba(10, 31, 68, 0.08);
      --shadow-hover: 0 8px 36px rgba(10, 31, 68, 0.15);

      --transition: 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    }

    /* =====================================================
       RESET & BASE
       ===================================================== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; }

    body {
      font-family: var(--font-body);
      background: var(--cream);
      color: var(--gray-800);
      line-height: 1.65;
      font-size: 16px;
    }

    /* Verhindert, dass Anker hinter der Navbar verschwinden */
    section[id] { scroll-margin-top: 72px; }

    a { color: inherit; text-decoration: none; }
    ul { list-style: none; }
    img { display: block; max-width: 100%; }

    /* =====================================================
       NAVBAR
       ===================================================== */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: var(--white);
      border-bottom: 1px solid var(--blue-100);
      box-shadow: 0 1px 12px rgba(10,31,68,0.06);
    }

    .nav-inner {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 24px;
      height: 68px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    /* Logo / Markenname */
    .nav-logo {
      font-family: var(--font-display);
      font-size: 1.15rem;
      color: var(--blue-900);
      font-weight: 700;
      letter-spacing: -0.01em;
      white-space: nowrap;
    }

    .nav-logo span {
      color: var(--blue-400);
    }

    /* Desktop-Navigation Links */
    .nav-links {
      display: flex;
      gap: 8px;
    }

    .nav-links a {
      padding: 6px 14px;
      border-radius: var(--radius-sm);
      font-size: 0.92rem;
      font-weight: 500;
      color: var(--gray-600);
      transition: background var(--transition), color var(--transition);
    }

    .nav-links a:hover,
    .nav-links a.active {
      background: var(--blue-100);
      color: var(--blue-700);
    }

    /* Hamburger-Button (nur mobil sichtbar) */
    .nav-toggle {
      display: none;
      flex-direction: column;
      gap: 5px;
      cursor: pointer;
      padding: 6px;
      border: none;
      background: none;
    }

    .nav-toggle span {
      display: block;
      width: 24px;
      height: 2px;
      background: var(--blue-900);
      border-radius: 2px;
      transition: transform var(--transition), opacity var(--transition);
    }

    /* Hamburger → X Animation */
    .nav-toggle.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .nav-toggle.open span:nth-child(2) { opacity: 0; }
    .nav-toggle.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

    /* Mobile Menü (ausgeklappt) */
    .nav-mobile {
      display: none;
      flex-direction: column;
      padding: 12px 24px 20px;
      gap: 4px;
      border-top: 1px solid var(--blue-100);
      background: var(--white);
    }

    .nav-mobile a {
      padding: 10px 14px;
      border-radius: var(--radius-sm);
      font-weight: 500;
      color: var(--gray-600);
      transition: background var(--transition), color var(--transition);
    }

    .nav-mobile a:hover { background: var(--blue-100); color: var(--blue-700); }
    .nav-mobile.open { display: flex; }

    /* =====================================================
       HERO – Startseite
       ===================================================== */
    .hero {
      position: relative;
      background: var(--blue-900);
      color: var(--white);
      overflow: hidden;
      padding: 96px 24px 80px;
      text-align: center;
    }

    /* Dekoratives Hintergrundelement */
    .hero::before {
      content: '';
      position: absolute;
      top: -60px;
      right: -80px;
      width: 420px;
      height: 420px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(74,128,196,0.25) 0%, transparent 70%);
      pointer-events: none;
    }

    .hero::after {
      content: '';
      position: absolute;
      bottom: -80px;
      left: -60px;
      width: 340px;
      height: 340px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(74,128,196,0.15) 0%, transparent 70%);
      pointer-events: none;
    }

    .hero-badge {
      display: inline-block;
      background: rgba(74,128,196,0.2);
      border: 1px solid rgba(74,128,196,0.4);
      color: #a8c8f0;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 5px 14px;
      border-radius: 99px;
      margin-bottom: 24px;
    }

    .hero h1 {
      font-family: var(--font-display);
      font-size: clamp(2.2rem, 5vw, 3.6rem);
      font-weight: 700;
      line-height: 1.15;
      letter-spacing: -0.02em;
      margin-bottom: 20px;
    }

    .hero h1 em {
      font-style: normal;
      color: #7eb8f5;
    }

    .hero p {
      font-size: 1.1rem;
      font-weight: 300;
      color: #b8cce4;
      max-width: 560px;
      margin: 0 auto 36px;
    }

    /* CTA Buttons */
    .hero-actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 26px;
      border-radius: var(--radius-sm);
      font-family: var(--font-body);
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      border: none;
      transition: transform var(--transition), box-shadow var(--transition), background var(--transition);
    }

    .btn:hover { transform: translateY(-2px); }

    /* Primär-Button (hellblau gefüllt) */
    .btn-primary {
      background: var(--blue-400);
      color: var(--white);
      box-shadow: 0 4px 16px rgba(74,128,196,0.4);
    }

    .btn-primary:hover {
      background: #3a6db0;
      box-shadow: 0 6px 22px rgba(74,128,196,0.5);
    }

    /* Sekundär-Button (Outline) */
    .btn-outline {
      background: transparent;
      color: var(--white);
      border: 1.5px solid rgba(255,255,255,0.4);
    }

    .btn-outline:hover {
      background: rgba(255,255,255,0.08);
      border-color: rgba(255,255,255,0.7);
    }

    /* Blauer Primär-Button auf weißem Hintergrund */
    .btn-blue {
      background: var(--blue-700);
      color: var(--white);
      box-shadow: 0 4px 16px rgba(26,58,107,0.25);
    }

    .btn-blue:hover {
      background: var(--blue-900);
      box-shadow: 0 6px 22px rgba(26,58,107,0.35);
    }

    /* =====================================================
       SECTION WRAPPER – Allgemeiner Sektions-Container
       ===================================================== */
    .section {
      padding: 80px 24px;
    }

    /* Alternativ: helles Blau als Hintergrundfarbe */
    .section--light { background: var(--blue-100); }
    .section--white { background: var(--white); }

    .section-inner {
      max-width: 1100px;
      margin: 0 auto;
    }

    /* Abschnittsüberschrift-Gruppe */
    .section-header {
      margin-bottom: 52px;
    }

    .section-header--center { text-align: center; }

    .section-label {
      display: inline-block;
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--blue-400);
      margin-bottom: 12px;
    }

    .section-title {
      font-family: var(--font-display);
      font-size: clamp(1.6rem, 3vw, 2.4rem);
      color: var(--blue-900);
      line-height: 1.2;
      letter-spacing: -0.02em;
      margin-bottom: 14px;
    }

    .section-sub {
      color: var(--gray-600);
      font-size: 1rem;
      max-width: 540px;
    }

    .section-header--center .section-sub { margin: 0 auto; }

    /* =====================================================
       AKTUELLE INFOS – Karten (Startseite)
       ===================================================== */
    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }

    .info-card {
      background: var(--white);
      border-radius: var(--radius-md);
      padding: 32px;
      box-shadow: var(--shadow-card);
      border: 1px solid var(--blue-100);
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .info-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-hover);
    }

    /* Icon-Kreis vor dem Kartentitel */
    .card-icon {
      width: 48px;
      height: 48px;
      border-radius: 12px;
      background: var(--blue-100);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      margin-bottom: 20px;
    }

    .info-card h3 {
      font-family: var(--font-display);
      font-size: 1.15rem;
      color: var(--blue-900);
      margin-bottom: 10px;
    }

    .info-card p {
      color: var(--gray-600);
      font-size: 0.93rem;
    }

    /* =====================================================
       TERMINE – Karten
       ===================================================== */
    .termine-list {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .termin-card {
      background: var(--white);
      border-radius: var(--radius-md);
      padding: 24px 28px;
      display: flex;
      align-items: flex-start;
      gap: 24px;
      box-shadow: var(--shadow-card);
      border: 1px solid var(--blue-100);
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .termin-card:hover {
      transform: translateX(6px);
      box-shadow: var(--shadow-hover);
    }

    /* Datum-Badge links */
    .termin-datum {
      min-width: 64px;
      text-align: center;
      background: var(--blue-900);
      color: var(--white);
      border-radius: var(--radius-sm);
      padding: 10px 8px;
      line-height: 1.2;
      flex-shrink: 0;
    }

    .termin-datum .day {
      font-size: 1.6rem;
      font-weight: 700;
      font-family: var(--font-display);
    }

    .termin-datum .month {
      font-size: 0.72rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #a8c8f0;
    }

    /* Termin-Inhalt rechts */
    .termin-info h3 {
      font-family: var(--font-display);
      font-size: 1.1rem;
      color: var(--blue-900);
      margin-bottom: 6px;
    }

    .termin-info p {
      color: var(--gray-600);
      font-size: 0.92rem;
    }

    /* Kategorie-Tag */
    .termin-tag {
      display: inline-block;
      margin-top: 10px;
      padding: 3px 10px;
      background: var(--blue-100);
      color: var(--blue-700);
      border-radius: 99px;
      font-size: 0.75rem;
      font-weight: 600;
    }

    /* =====================================================
       ÜBER UNS – Zweispaltiges Layout
       ===================================================== */
    .ueber-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 64px;
      align-items: start;
    }

    .ueber-text p {
      color: var(--gray-600);
      margin-bottom: 18px;
      font-size: 0.97rem;
    }

    .ueber-text p:last-child { margin-bottom: 0; }

    /* Team-Platzhalter-Karten */
    .team-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
    }

    .team-card {
      background: var(--white);
      border-radius: var(--radius-md);
      padding: 22px;
      text-align: center;
      box-shadow: var(--shadow-card);
      border: 1px solid var(--blue-100);
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .team-card:hover {
      transform: translateY(-3px);
      box-shadow: var(--shadow-hover);
    }

    /* Avatar-Platzhalter */
    .team-avatar {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--blue-400), var(--blue-700));
      margin: 0 auto 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.4rem;
      color: var(--white);
      font-weight: 700;
      font-family: var(--font-display);
    }

    .team-card h4 {
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--blue-900);
      margin-bottom: 4px;
    }

    .team-card span {
      font-size: 0.78rem;
      color: var(--gray-600);
    }

    /* =====================================================
       KONTAKT
       ===================================================== */
    .kontakt-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 24px;
    }

    .kontakt-card {
      background: var(--white);
      border-radius: var(--radius-md);
      padding: 36px 28px;
      text-align: center;
      box-shadow: var(--shadow-card);
      border: 1px solid var(--blue-100);
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .kontakt-card:hover {
      transform: translateY(-5px);
      box-shadow: var(--shadow-hover);
    }

    .kontakt-icon {
      font-size: 2rem;
      margin-bottom: 16px;
    }

    .kontakt-card h3 {
      font-family: var(--font-display);
      font-size: 1.1rem;
      color: var(--blue-900);
      margin-bottom: 10px;
    }

    .kontakt-card p {
      color: var(--gray-600);
      font-size: 0.9rem;
      margin-bottom: 20px;
    }

    .kontakt-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      color: var(--blue-400);
      font-weight: 600;
      font-size: 0.9rem;
      border-bottom: 1px solid transparent;
      transition: color var(--transition), border-color var(--transition);
    }

    .kontakt-link:hover {
      color: var(--blue-700);
      border-color: var(--blue-700);
    }

    /* =====================================================
       FOOTER
       ===================================================== */
    footer {
      background: var(--blue-900);
      color: #8aadd0;
      padding: 40px 24px;
      text-align: center;
    }

    footer .footer-inner {
      max-width: 1100px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
      align-items: center;
    }

    footer .footer-logo {
      font-family: var(--font-display);
      font-size: 1rem;
      color: var(--white);
    }

    footer p {
      font-size: 0.82rem;
    }

    footer a {
      color: var(--blue-400);
      transition: color var(--transition);
    }

    footer a:hover { color: var(--white); }

    /* =====================================================
       DIVIDER-LINIE
       ===================================================== */
    .divider {
      height: 1px;
      background: var(--blue-100);
      margin: 0;
    }

    /* =====================================================
       RESPONSIVES DESIGN – Mobile-Anpassungen
       ===================================================== */
    @media (max-width: 768px) {
      /* Navbar: Links ausblenden, Hamburger anzeigen */
      .nav-links { display: none; }
      .nav-toggle { display: flex; }

      /* Hero verkleinern */
      .hero { padding: 72px 20px 60px; }

      /* Info-Karten: eine Spalte */
      .info-grid { grid-template-columns: 1fr; }

      /* Über uns: Stacked Layout */
      .ueber-grid {
        grid-template-columns: 1fr;
        gap: 40px;
      }

      /* Termin-Karten: kompakter */
      .termin-card {
        flex-direction: column;
        gap: 14px;
      }

      .termin-datum { align-self: flex-start; }

      /* Team: eine Spalte */
      .team-grid { grid-template-columns: 1fr 1fr; }

      /* Sektion-Padding reduzieren */
      .section { padding: 56px 20px; }
    }

    @media (max-width: 480px) {
      .team-grid { grid-template-columns: 1fr; }
      .hero-actions { flex-direction: column; align-items: center; }
      .btn { width: 100%; justify-content: center; }
    }

    /* =====================================================
       FADE-IN ANIMATION beim Scrollen
       ===================================================== */
    .fade-in {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.55s ease, transform 0.55s ease;
    }

    .fade-in.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>

</head>

<body>

  <!-- =====================================================
       NAVBAR
       ===================================================== -->

  <nav class="navbar" role="navigation" aria-label="Hauptnavigation">
    <div class="nav-inner">
      <!-- Logo -->
      <a href="#home" class="nav-logo">FS <span>Zahnmedizin</span></a>

```
  <!-- Desktop-Links -->
  <ul class="nav-links" role="list">
    <li><a href="#home" class="active">Startseite</a></li>
    <li><a href="#termine">Termine</a></li>
    <li><a href="#ueber-uns">Über uns</a></li>
    <li><a href="#kontakt">Kontakt</a></li>
  </ul>

  <!-- Hamburger-Button (mobil) -->
  <button class="nav-toggle" aria-label="Menü öffnen" aria-expanded="false">
    <span></span>
    <span></span>
    <span></span>
  </button>
</div>

<!-- Mobile Menü (klappt sich aus) -->
<ul class="nav-mobile" id="mobileMenu" role="list">
  <li><a href="#home">Startseite</a></li>
  <li><a href="#termine">Termine</a></li>
  <li><a href="#ueber-uns">Über uns</a></li>
  <li><a href="#kontakt">Kontakt</a></li>
</ul>
```

  </nav>

  <!-- =====================================================
       HERO – STARTSEITE
       ===================================================== -->

  <section id="home" class="hero">
    <div class="hero-badge">Fachschaft · Universität · Zahnmedizin</div>

```
<h1>
  Willkommen bei der<br />
  <em>Fachschaft Zahnmedizin</em>
</h1>

<p>
  Wir vertreten die Studierenden der Zahnmedizin, organisieren Veranstaltungen
  und sind deine erste Anlaufstelle rund ums Studium.
</p>

<div class="hero-actions">
  <a href="#termine" class="btn btn-primary">📅 Aktuelle Termine</a>
  <a href="#kontakt" class="btn btn-outline">Kontakt aufnehmen</a>
</div>
```

  </section>

  <!-- =====================================================
       AKTUELLE INFOS – Startseite (Karten)
       ===================================================== -->

  <section class="section section--white">
    <div class="section-inner">

```
  <div class="section-header">
    <span class="section-label">Aktuelles</span>
    <h2 class="section-title">Was gibt es Neues?</h2>
    <p class="section-sub">Hier findest du aktuelle Infos rund um das Zahnmedizinstudium.</p>
  </div>

  <!-- 3 Info-Karten -->
  <div class="info-grid">

    <div class="info-card fade-in">
      <div class="card-icon">📋</div>
      <h3>Prüfungsanmeldung</h3>
      <p>Die Anmeldefristen für das kommende Semester sind veröffentlicht.
         Bitte rechtzeitig im Campus-Portal anmelden!</p>
    </div>

    <div class="info-card fade-in">
      <div class="card-icon">🎓</div>
      <h3>Ersti-Infos</h3>
      <p>Neu im Studium? Wir haben alle wichtigen Infos für den Studienstart
         zusammengestellt – von Stundenplan bis Lerngruppen.</p>
    </div>

    <div class="info-card fade-in">
      <div class="card-icon">📣</div>
      <h3>Fachschaftsrat</h3>
      <p>Unsere nächste offene Sitzung findet bald statt. Alle Studierenden
         sind herzlich eingeladen mitzumachen!</p>
    </div>

  </div>
</div>
```

  </section>

  <!-- =====================================================
       TERMINE
       ===================================================== -->

  <section id="termine" class="section section--light">
    <div class="section-inner">

```
  <div class="section-header">
    <span class="section-label">Kalender</span>
    <h2 class="section-title">Kommende Termine</h2>
    <p class="section-sub">Alle wichtigen Veranstaltungen der Fachschaft auf einen Blick.</p>
  </div>

  <!-- Terminkarten – einfach weitere hinzufügen! -->
  <div class="termine-list">

    <div class="termin-card fade-in">
      <div class="termin-datum">
        <div class="day">12</div>
        <div class="month">Mai</div>
      </div>
      <div class="termin-info">
        <h3>Ersti-Begrüßungsabend</h3>
        <p>Lern deine Kommilitonen kennen! Entspannter Abend für alle
           Erstsemester mit Infos rund um das Studium.</p>
        <span class="termin-tag">🎉 Social</span>
      </div>
    </div>

    <div class="termin-card fade-in">
      <div class="termin-datum">
        <div class="day">19</div>
        <div class="month">Mai</div>
      </div>
      <div class="termin-info">
        <h3>Offene Fachschaftssitzung</h3>
        <p>Wir besprechen aktuelle Themen, planen Veranstaltungen
           und freuen uns über neue Gesichter. Alle sind willkommen!</p>
        <span class="termin-tag">📌 Sitzung</span>
      </div>
    </div>

    <div class="termin-card fade-in">
      <div class="termin-datum">
        <div class="day">03</div>
        <div class="month">Jun</div>
      </div>
      <div class="termin-info">
        <h3>Prüfungsvorbereitungs-Workshop</h3>
        <p>Gemeinsam lernen für die Vorklinik-Klausuren. Skripte,
           Lernstrategien und Q&A mit erfahrenen Studierenden.</p>
        <span class="termin-tag">📚 Lernen</span>
      </div>
    </div>

    <div class="termin-card fade-in">
      <div class="termin-datum">
        <div class="day">21</div>
        <div class="month">Jun</div>
      </div>
      <div class="termin-info">
        <h3>Sommerfest der Fachschaft</h3>
        <p>Das große Sommerfest mit Grill, Musik und gemeinsamem Abend
           im Unigelände. Eintritt frei für alle Zahnmedizin-Studis!</p>
        <span class="termin-tag">🌞 Fest</span>
      </div>
    </div>

    <div class="termin-card fade-in">
      <div class="termin-datum">
        <div class="day">08</div>
        <div class="month">Jul</div>
      </div>
      <div class="termin-info">
        <h3>Exkursion Zahnklinik München</h3>
        <p>Besichtigung einer modernen Universitätszahnklinik.
           Anmeldung über das Fachschaftsbüro erforderlich.</p>
        <span class="termin-tag">🏥 Exkursion</span>
      </div>
    </div>

  </div>
</div>
```

  </section>

  <!-- =====================================================
       ÜBER UNS
       ===================================================== -->

  <section id="ueber-uns" class="section section--white">
    <div class="section-inner">

```
  <div class="section-header">
    <span class="section-label">Wir stellen uns vor</span>
    <h2 class="section-title">Über die Fachschaft</h2>
  </div>

  <!-- Zweispaltiges Layout: Text links, Team rechts -->
  <div class="ueber-grid">

    <!-- Linke Spalte: Beschreibungstext -->
    <div class="ueber-text fade-in">
      <p>
        Die <strong>Fachschaft Zahnmedizin</strong> ist die gewählte Interessenvertretung
        aller Studierenden der Zahnmedizin an unserer Universität. Wir setzen uns
        für eure Belange gegenüber der Fakultät ein und sind deine direkte
        Anlaufstelle bei Fragen rund ums Studium.
      </p>
      <p>
        Wir organisieren Lerngruppen, Partys, Exkursionen und Informationsveranstaltungen –
        vom Ersti-Begrüßungsabend bis hin zum Sommerfest. Uns liegt es am Herzen,
        das Studium nicht nur fachlich, sondern auch sozial zu bereichern.
      </p>
      <p>
        Hast du Lust mitzumachen? Komm einfach zu einer unserer offenen Sitzungen
        oder schreib uns eine E-Mail. Jede helfende Hand ist willkommen!
      </p>
      <br />
      <a href="#kontakt" class="btn btn-blue">Jetzt mitmachen →</a>
    </div>

    <!-- Rechte Spalte: Team-Platzhalter -->
    <div class="fade-in">
      <p style="color: var(--gray-600); font-size: 0.85rem; margin-bottom: 16px; font-weight: 500; letter-spacing: 0.05em; text-transform: uppercase;">Unser Team</p>
      <div class="team-grid">

        <!-- Team-Mitglied 1 -->
        <div class="team-card">
          <div class="team-avatar">A</div>
          <h4>Anna M.</h4>
          <span>Vorsitzende</span>
        </div>

        <!-- Team-Mitglied 2 -->
        <div class="team-card">
          <div class="team-avatar">B</div>
          <h4>Ben K.</h4>
          <span>Stellvertretung</span>
        </div>

        <!-- Team-Mitglied 3 -->
        <div class="team-card">
          <div class="team-avatar">C</div>
          <h4>Clara S.</h4>
          <span>Finanzen</span>
        </div>

        <!-- Team-Mitglied 4 -->
        <div class="team-card">
          <div class="team-avatar">D</div>
          <h4>David R.</h4>
          <span>Veranstaltungen</span>
        </div>

      </div>
    </div>

  </div>
</div>
```

  </section>

  <!-- =====================================================
       KONTAKT
       ===================================================== -->

  <section id="kontakt" class="section section--light">
    <div class="section-inner">

```
  <div class="section-header section-header--center">
    <span class="section-label">Kontakt</span>
    <h2 class="section-title">Schreib uns!</h2>
    <p class="section-sub">
      Fragen, Ideen oder Feedback? Wir freuen uns von dir zu hören.
    </p>
  </div>

  <!-- Kontaktkarten -->
  <div class="kontakt-grid">

    <!-- E-Mail -->
    <div class="kontakt-card fade-in">
      <div class="kontakt-icon">✉️</div>
      <h3>E-Mail</h3>
      <p>Schreib uns bei Fragen, Anregungen oder wenn du mitmachen möchtest.</p>
      <a href="mailto:fachschaft.zahnmedizin@uni-beispiel.de" class="kontakt-link">
        fachschaft.zahnmedizin@<wbr/>uni-beispiel.de →
      </a>
    </div>

    <!-- Instagram -->
    <div class="kontakt-card fade-in">
      <div class="kontakt-icon">📸</div>
      <h3>Instagram</h3>
      <p>Folge uns für aktuelle Fotos, Stories und Ankündigungen unserer Veranstaltungen.</p>
      <a href="https://www.instagram.com/fs.zahnmedizin" target="_blank" rel="noopener" class="kontakt-link">
        @fs.zahnmedizin →
      </a>
    </div>

    <!-- Büro / Sprechstunde -->
    <div class="kontakt-card fade-in">
      <div class="kontakt-icon">🏛️</div>
      <h3>Fachschaftsbüro</h3>
      <p>Du findest uns im Gebäude der Zahnklinik, Raum 0.12 – während der Sprechzeiten.</p>
      <span class="kontakt-link" style="cursor: default; border: none;">
        Mo & Mi · 12–14 Uhr
      </span>
    </div>

  </div>
</div>
```

  </section>

  <!-- =====================================================
       FOOTER
       ===================================================== -->

  <footer>
    <div class="footer-inner">
      <div class="footer-logo">Fachschaft Zahnmedizin</div>
      <p>© 2025 Fachschaft Zahnmedizin · Alle Rechte vorbehalten</p>
      <p>
        <a href="mailto:fachschaft.zahnmedizin@uni-beispiel.de">Impressum & Kontakt</a>
      </p>
    </div>
  </footer>

  <!-- =====================================================
       JAVASCRIPT
       ===================================================== -->

  <script>
    // -------------------------------------------------------
    // 1) HAMBURGER-MENÜ: auf/zuklappen
    // -------------------------------------------------------
    const toggle = document.querySelector('.nav-toggle');
    const mobileMenu = document.getElementById('mobileMenu');

    toggle.addEventListener('click', () => {
      const isOpen = toggle.classList.toggle('open');
      mobileMenu.classList.toggle('open', isOpen);
      toggle.setAttribute('aria-expanded', isOpen);
    });

    // Beim Klick auf einen mobilen Link → Menü schließen
    mobileMenu.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', () => {
        toggle.classList.remove('open');
        mobileMenu.classList.remove('open');
        toggle.setAttribute('aria-expanded', false);
      });
    });


    // -------------------------------------------------------
    // 2) AKTIVER NAV-LINK beim Scrollen (Intersection Observer)
    // -------------------------------------------------------
    const sections = document.querySelectorAll('section[id]');
    const navLinks = document.querySelectorAll('.nav-links a');

    const sectionObserver = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const id = entry.target.id;
          navLinks.forEach(link => {
            link.classList.toggle('active', link.getAttribute('href') === `#${id}`);
          });
        }
      });
    }, { rootMargin: '-30% 0px -60% 0px' }); // Aktiviert wenn Sektion ~30% von oben sichtbar ist

    sections.forEach(s => sectionObserver.observe(s));


    // -------------------------------------------------------
    // 3) FADE-IN ANIMATION beim Scrollen
    // -------------------------------------------------------
    const fadeElements = document.querySelectorAll('.fade-in');

    const fadeObserver = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          fadeObserver.unobserve(entry.target); // Nur einmal animieren
        }
      });
    }, { threshold: 0.1 });

    fadeElements.forEach(el => fadeObserver.observe(el));
  </script>

</body>
</html>
