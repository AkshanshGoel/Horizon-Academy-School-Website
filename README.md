# Horizon-Academy-School-Website
A fully responsive school website built with pure HTML, CSS &amp; JavaScript. Features navigation, courses, contact form validation, and interactive elements. Perfect for beginners! 🎓
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Horizon Academy – Where Knowledge Meets Excellence</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>

  <style>
    /* ===========================
       CSS VARIABLES & RESET
    =========================== */
    :root {
      --navy:   #0a1628;
      --blue:   #1a4fd6;
      --sky:    #3b82f6;
      --gold:   #f5c842;
      --cream:  #fdf8f0;
      --white:  #ffffff;
      --gray:   #6b7280;
      --light:  #f1f5fb;
      --shadow: 0 8px 40px rgba(10,22,40,0.12);
      --radius: 16px;
    }

    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--cream);
      color: var(--navy);
      overflow-x: hidden;
    }

    /* ===========================
       HEADER & NAVIGATION
    =========================== */
    header {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 1000;
      background: rgba(10, 22, 40, 0.96);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255,255,255,0.06);
      transition: box-shadow 0.3s;
    }

    /* Sticky shadow when scrolled — added via JS */
    header.scrolled { box-shadow: 0 4px 30px rgba(0,0,0,0.3); }

    nav {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
      height: 70px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    /* School logo / name */
    .logo {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
    }

    .logo-icon {
      width: 42px; height: 42px;
      background: var(--gold);
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 22px;
      font-weight: 900;
      color: var(--navy);
      font-family: 'Playfair Display', serif;
      flex-shrink: 0;
    }

    .logo-text {
      font-family: 'Playfair Display', serif;
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--white);
      line-height: 1.1;
    }

    .logo-sub {
      font-size: 0.65rem;
      font-weight: 400;
      color: var(--gold);
      letter-spacing: 2px;
      text-transform: uppercase;
      display: block;
    }

    /* Desktop nav links */
    .nav-links {
      list-style: none;
      display: flex;
      gap: 6px;
    }

    .nav-links a {
      text-decoration: none;
      color: rgba(255,255,255,0.75);
      font-size: 0.9rem;
      font-weight: 500;
      padding: 8px 18px;
      border-radius: 8px;
      transition: color 0.2s, background 0.2s;
      letter-spacing: 0.3px;
    }

    /* Hover on nav links */
    .nav-links a:hover {
      color: var(--white);
      background: rgba(255,255,255,0.1);
    }

    .nav-links a.active {
      color: var(--gold);
      background: rgba(245,200,66,0.12);
    }

    /* Hamburger menu (mobile) */
    .hamburger {
      display: none;
      flex-direction: column;
      gap: 5px;
      cursor: pointer;
      padding: 6px;
      border: none;
      background: none;
    }

    .hamburger span {
      display: block;
      width: 24px; height: 2px;
      background: var(--white);
      border-radius: 2px;
      transition: transform 0.3s, opacity 0.3s;
    }

    /* Hamburger animation when open */
    .hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .hamburger.open span:nth-child(2) { opacity: 0; }
    .hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

    /* Mobile nav drawer */
    .mobile-menu {
      display: none;
      flex-direction: column;
      background: rgba(10,22,40,0.98);
      padding: 16px 24px 24px;
      border-top: 1px solid rgba(255,255,255,0.07);
    }

    .mobile-menu a {
      text-decoration: none;
      color: rgba(255,255,255,0.8);
      font-size: 1.05rem;
      font-weight: 500;
      padding: 14px 0;
      border-bottom: 1px solid rgba(255,255,255,0.06);
      transition: color 0.2s;
    }

    .mobile-menu a:hover { color: var(--gold); }
    .mobile-menu.open { display: flex; }

    /* ===========================
       HERO / HOME SECTION
    =========================== */
    #home {
      min-height: 100vh;
      background: linear-gradient(135deg, var(--navy) 0%, #0e2055 60%, #1a3a8a 100%);
      position: relative;
      display: flex;
      align-items: center;
      overflow: hidden;
      padding-top: 70px;
    }

    /* Decorative geometric shapes in hero */
    #home::before {
      content: '';
      position: absolute;
      width: 600px; height: 600px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(26,79,214,0.35) 0%, transparent 70%);
      top: -100px; right: -100px;
      pointer-events: none;
    }

    #home::after {
      content: '';
      position: absolute;
      width: 400px; height: 400px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(245,200,66,0.12) 0%, transparent 70%);
      bottom: -80px; left: -80px;
      pointer-events: none;
    }

    /* Floating dots background */
    .dots {
      position: absolute;
      inset: 0;
      background-image: radial-gradient(rgba(255,255,255,0.06) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
    }

    .hero-content {
      max-width: 1200px;
      margin: 0 auto;
      padding: 80px 24px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 60px;
      align-items: center;
      position: relative;
      z-index: 1;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(245,200,66,0.15);
      border: 1px solid rgba(245,200,66,0.35);
      border-radius: 100px;
      padding: 6px 16px;
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--gold);
      letter-spacing: 1.5px;
      text-transform: uppercase;
      margin-bottom: 24px;
    }

    .hero-badge::before { content: '★'; font-size: 10px; }

    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.4rem, 5vw, 4rem);
      font-weight: 900;
      line-height: 1.1;
      color: var(--white);
      margin-bottom: 20px;
    }

    .hero-title span {
      color: var(--gold);
      display: block;
    }

    .hero-subtitle {
      font-size: 1.05rem;
      color: rgba(255,255,255,0.7);
      line-height: 1.7;
      margin-bottom: 36px;
      max-width: 480px;
    }

    .hero-buttons {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }

    /* Primary CTA button */
    .btn-primary {
      background: var(--gold);
      color: var(--navy);
      border: none;
      padding: 14px 32px;
      border-radius: 10px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      text-decoration: none;
      display: inline-block;
      font-family: 'DM Sans', sans-serif;
    }

    .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 30px rgba(245,200,66,0.45);
    }

    /* Secondary outline button */
    .btn-secondary {
      background: transparent;
      color: var(--white);
      border: 2px solid rgba(255,255,255,0.3);
      padding: 14px 32px;
      border-radius: 10px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: border-color 0.2s, background 0.2s, transform 0.2s;
      text-decoration: none;
      display: inline-block;
      font-family: 'DM Sans', sans-serif;
    }

    .btn-secondary:hover {
      border-color: var(--white);
      background: rgba(255,255,255,0.08);
      transform: translateY(-3px);
    }

    /* Stats row in hero */
    .hero-stats {
      display: flex;
      gap: 32px;
      margin-top: 48px;
      padding-top: 40px;
      border-top: 1px solid rgba(255,255,255,0.1);
    }

    .stat-item { text-align: left; }

    .stat-number {
      font-family: 'Playfair Display', serif;
      font-size: 2rem;
      font-weight: 900;
      color: var(--gold);
      display: block;
      line-height: 1;
    }

    .stat-label {
      font-size: 0.78rem;
      color: rgba(255,255,255,0.5);
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-top: 4px;
      display: block;
    }

    /* Hero right: illustration card */
    .hero-visual {
      position: relative;
    }

    .hero-card {
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 24px;
      padding: 40px;
      backdrop-filter: blur(10px);
      position: relative;
      overflow: hidden;
    }

    .hero-card::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(255,255,255,0.06) 0%, transparent 100%);
      pointer-events: none;
    }

    .hero-card-emoji {
      font-size: 5rem;
      display: block;
      text-align: center;
      margin-bottom: 24px;
      animation: float 4s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50%       { transform: translateY(-12px); }
    }

    .hero-card-items {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .hero-card-item {
      background: rgba(255,255,255,0.08);
      border-radius: 10px;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      gap: 12px;
      color: rgba(255,255,255,0.85);
      font-size: 0.88rem;
      font-weight: 500;
    }

    .hero-card-item-icon {
      font-size: 1.2rem;
      flex-shrink: 0;
    }

    /* Welcome pop-up button in hero */
    #welcomeBtn {
      margin-top: 20px;
      width: 100%;
      background: linear-gradient(135deg, var(--blue), var(--sky));
      color: white;
      border: none;
      padding: 14px;
      border-radius: 10px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      font-family: 'DM Sans', sans-serif;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    #welcomeBtn:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(59,130,246,0.45);
    }

    /* Welcome message display */
    #welcomeMsg {
      display: none;
      margin-top: 14px;
      background: rgba(245,200,66,0.15);
      border: 1px solid rgba(245,200,66,0.4);
      border-radius: 10px;
      padding: 14px;
      color: var(--gold);
      font-weight: 600;
      text-align: center;
      font-size: 0.92rem;
      animation: fadeIn 0.5s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ===========================
       SECTION WRAPPERS
    =========================== */
    section { padding: 100px 24px; }

    .section-inner {
      max-width: 1200px;
      margin: 0 auto;
    }

    .section-label {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--blue);
      background: rgba(26,79,214,0.08);
      padding: 5px 14px;
      border-radius: 100px;
      margin-bottom: 14px;
    }

    .section-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 900;
      line-height: 1.15;
      color: var(--navy);
      margin-bottom: 16px;
    }

    .section-desc {
      font-size: 1.05rem;
      color: var(--gray);
      line-height: 1.75;
      max-width: 560px;
    }

    /* ===========================
       ABOUT SECTION
    =========================== */
    #about { background: var(--white); }

    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 72px;
      align-items: center;
    }

    .about-visual {
      position: relative;
    }

    .about-img-block {
      background: linear-gradient(135deg, var(--navy) 0%, #1a4fd6 100%);
      border-radius: 24px;
      height: 420px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 7rem;
      position: relative;
      overflow: hidden;
    }

    .about-img-block::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(245,200,66,0.15) 0%, transparent 60%);
    }

    /* Floating badge on about image */
    .about-badge {
      position: absolute;
      bottom: -20px;
      right: -20px;
      background: var(--gold);
      border-radius: 16px;
      padding: 18px 24px;
      box-shadow: var(--shadow);
    }

    .about-badge-number {
      font-family: 'Playfair Display', serif;
      font-size: 2.2rem;
      font-weight: 900;
      color: var(--navy);
      display: block;
      line-height: 1;
    }

    .about-badge-text {
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--navy);
      opacity: 0.7;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .about-text { }

    .about-features {
      margin-top: 32px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .about-feature {
      display: flex;
      align-items: flex-start;
      gap: 16px;
    }

    .feature-icon {
      width: 44px; height: 44px;
      border-radius: 12px;
      background: rgba(26,79,214,0.1);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.1rem;
      flex-shrink: 0;
    }

    .feature-title {
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--navy);
      margin-bottom: 3px;
    }

    .feature-desc {
      font-size: 0.85rem;
      color: var(--gray);
      line-height: 1.6;
    }

    /* ===========================
       COURSES SECTION
    =========================== */
    #courses { background: var(--light); }

    .courses-header {
      text-align: center;
      margin-bottom: 60px;
    }

    .courses-header .section-desc { margin: 0 auto; }

    .courses-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px;
    }

    /* Course card */
    .course-card {
      background: var(--white);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: 0 2px 20px rgba(10,22,40,0.06);
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: default;
    }

    .course-card:hover {
      transform: translateY(-8px);
      box-shadow: var(--shadow);
    }

    .course-banner {
      height: 140px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3.5rem;
      position: relative;
    }

    /* Different gradient per card color class */
    .course-banner.blue  { background: linear-gradient(135deg, #0a1628 0%, #1a4fd6 100%); }
    .course-banner.teal  { background: linear-gradient(135deg, #0a2820 0%, #0d9488 100%); }
    .course-banner.violet{ background: linear-gradient(135deg, #1a0a38 0%, #7c3aed 100%); }
    .course-banner.rose  { background: linear-gradient(135deg, #2a0a14 0%, #e11d48 100%); }
    .course-banner.amber { background: linear-gradient(135deg, #2a1a00 0%, #d97706 100%); }
    .course-banner.sky   { background: linear-gradient(135deg, #0a1a2a 0%, #0284c7 100%); }

    .course-tag {
      position: absolute;
      top: 14px; right: 14px;
      background: rgba(255,255,255,0.18);
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 100px;
      padding: 3px 10px;
      font-size: 0.68rem;
      font-weight: 600;
      color: rgba(255,255,255,0.85);
      letter-spacing: 0.8px;
      text-transform: uppercase;
    }

    .course-body { padding: 24px; }

    .course-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 8px;
    }

    .course-desc {
      font-size: 0.85rem;
      color: var(--gray);
      line-height: 1.65;
      margin-bottom: 20px;
    }

    .course-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .course-duration {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--blue);
      background: rgba(26,79,214,0.08);
      padding: 4px 10px;
      border-radius: 100px;
    }

    .course-enroll {
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--navy);
      text-decoration: none;
      border-bottom: 2px solid var(--gold);
      padding-bottom: 1px;
      transition: color 0.2s;
    }

    .course-enroll:hover { color: var(--blue); }

    /* ===========================
       CONTACT SECTION
    =========================== */
    #contact { background: var(--white); }

    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1.5fr;
      gap: 72px;
      align-items: start;
    }

    .contact-info { padding-top: 12px; }

    .contact-items {
      margin-top: 36px;
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    .contact-item {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .contact-icon {
      width: 48px; height: 48px;
      background: rgba(26,79,214,0.08);
      border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.2rem;
      flex-shrink: 0;
    }

    .contact-item-title {
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--navy);
      margin-bottom: 2px;
    }

    .contact-item-val {
      font-size: 0.85rem;
      color: var(--gray);
    }

    /* Contact form */
    .contact-form-wrap {
      background: var(--light);
      border-radius: 24px;
      padding: 40px;
    }

    .form-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 28px;
    }

    .form-row { margin-bottom: 20px; }

    .form-row label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--navy);
      margin-bottom: 7px;
      letter-spacing: 0.3px;
    }

    /* Text inputs & textarea */
    .form-row input,
    .form-row textarea {
      width: 100%;
      padding: 13px 16px;
      border: 2px solid #e5e7eb;
      border-radius: 10px;
      font-size: 0.92rem;
      font-family: 'DM Sans', sans-serif;
      color: var(--navy);
      background: var(--white);
      transition: border-color 0.2s, box-shadow 0.2s;
      outline: none;
    }

    /* Focus state on inputs */
    .form-row input:focus,
    .form-row textarea:focus {
      border-color: var(--blue);
      box-shadow: 0 0 0 4px rgba(26,79,214,0.1);
    }

    /* Error highlight on input */
    .form-row input.error,
    .form-row textarea.error {
      border-color: #e11d48;
      box-shadow: 0 0 0 4px rgba(225,29,72,0.08);
    }

    .form-row textarea { resize: vertical; min-height: 130px; }

    .error-msg {
      display: none;
      font-size: 0.78rem;
      color: #e11d48;
      margin-top: 5px;
      font-weight: 500;
    }

    .error-msg.show { display: block; }

    /* Submit button */
    #submitBtn {
      width: 100%;
      background: linear-gradient(135deg, var(--navy) 0%, var(--blue) 100%);
      color: var(--white);
      border: none;
      padding: 15px;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 700;
      font-family: 'DM Sans', sans-serif;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      margin-top: 8px;
    }

    #submitBtn:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 30px rgba(26,79,214,0.4);
    }

    /* Success banner after form submit */
    #formSuccess {
      display: none;
      background: linear-gradient(135deg, #ecfdf5, #d1fae5);
      border: 1px solid #6ee7b7;
      border-radius: 12px;
      padding: 20px;
      text-align: center;
      margin-top: 16px;
      animation: fadeIn 0.5s ease;
    }

    #formSuccess .success-icon { font-size: 2rem; margin-bottom: 6px; }

    #formSuccess p {
      font-weight: 700;
      color: #065f46;
      font-size: 1rem;
    }

    #formSuccess small {
      color: #047857;
      font-size: 0.83rem;
    }

    /* ===========================
       FOOTER
    =========================== */
    footer {
      background: var(--navy);
      color: rgba(255,255,255,0.5);
      text-align: center;
      padding: 40px 24px;
    }

    .footer-logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.4rem;
      font-weight: 900;
      color: var(--white);
      margin-bottom: 10px;
    }

    .footer-logo span { color: var(--gold); }

    footer p { font-size: 0.85rem; margin-top: 8px; }

    footer a { color: var(--gold); text-decoration: none; }

    /* ===========================
       BACK TO TOP BUTTON
    =========================== */
    #backTop {
      position: fixed;
      bottom: 28px;
      right: 28px;
      width: 46px; height: 46px;
      background: var(--navy);
      color: var(--white);
      border: 2px solid rgba(255,255,255,0.15);
      border-radius: 50%;
      cursor: pointer;
      font-size: 1.1rem;
      display: flex; align-items: center; justify-content: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s, transform 0.3s, background 0.2s;
      z-index: 999;
    }

    #backTop.visible {
      opacity: 1;
      pointer-events: auto;
    }

    #backTop:hover {
      background: var(--blue);
      transform: translateY(-3px);
    }

    /* ===========================
       RESPONSIVE / MOBILE
    =========================== */
    @media (max-width: 900px) {
      /* Hamburger visible on mobile */
      .hamburger { display: flex; }
      .nav-links  { display: none; }

      /* Hero stacks vertically */
      .hero-content { grid-template-columns: 1fr; gap: 48px; padding: 60px 24px; }
      .hero-visual  { order: -1; }
      .hero-stats   { gap: 20px; }
      .stat-number  { font-size: 1.5rem; }

      /* About stacks */
      .about-grid { grid-template-columns: 1fr; gap: 48px; }
      .about-img-block { height: 280px; }

      /* Courses stacks to 1 column */
      .courses-grid { grid-template-columns: 1fr; }

      /* Contact stacks */
      .contact-grid { grid-template-columns: 1fr; gap: 48px; }
    }

    @media (max-width: 480px) {
      section { padding: 70px 16px; }
      .hero-buttons { flex-direction: column; }
      .btn-primary, .btn-secondary { text-align: center; }
      .contact-form-wrap { padding: 24px; }
    }
  </style>
</head>
<body>

  <!-- ==============================
       HEADER / NAVIGATION
  ============================== -->
  <header id="siteHeader">
    <nav>
      <!-- School logo -->
      <a href="#home" class="logo">
        <div class="logo-icon">H</div>
        <div class="logo-text">
          Horizon Academy
          <span class="logo-sub">Est. 1998</span>
        </div>
      </a>

      <!-- Desktop navigation links -->
      <ul class="nav-links" id="navLinks">
        <li><a href="#home"    class="active">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>

      <!-- Mobile hamburger button -->
      <button class="hamburger" id="hamburger" aria-label="Toggle menu">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </nav>

    <!-- Mobile dropdown menu -->
    <div class="mobile-menu" id="mobileMenu">
      <a href="#home"    onclick="closeMobile()">🏠 Home</a>
      <a href="#about"   onclick="closeMobile()">📖 About</a>
      <a href="#courses" onclick="closeMobile()">🎓 Courses</a>
      <a href="#contact" onclick="closeMobile()">✉️ Contact</a>
    </div>
  </header>

  <!-- ==============================
       HOME / HERO SECTION
  ============================== -->
  <section id="home">
    <div class="dots"></div>

    <div class="hero-content">
      <!-- Left: text content -->
      <div class="hero-left">
        <div class="hero-badge">Ranked #1 School in the District</div>

        <h1 class="hero-title">
          Shape Your Future
          <span>With Excellence</span>
        </h1>

        <p class="hero-subtitle">
          Horizon Academy is committed to nurturing bright minds with world-class education,
          modern infrastructure, and passionate educators who inspire every step of the way.
        </p>

        <div class="hero-buttons">
          <a href="#courses" class="btn-primary">Explore Courses</a>
          <a href="#contact" class="btn-secondary">Get in Touch</a>
        </div>

        <!-- Stats row -->
        <div class="hero-stats">
          <div class="stat-item">
            <span class="stat-number">25+</span>
            <span class="stat-label">Years of Excellence</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">5K+</span>
            <span class="stat-label">Alumni</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">98%</span>
            <span class="stat-label">Pass Rate</span>
          </div>
        </div>
      </div>

      <!-- Right: interactive card -->
      <div class="hero-visual">
        <div class="hero-card">
          <span class="hero-card-emoji">🏫</span>

          <div class="hero-card-items">
            <div class="hero-card-item">
              <span class="hero-card-item-icon">🏆</span>
              Award-Winning Curriculum
            </div>
            <div class="hero-card-item">
              <span class="hero-card-item-icon">👩‍🏫</span>
              Expert & Certified Faculty
            </div>
            <div class="hero-card-item">
              <span class="hero-card-item-icon">💻</span>
              Digital Classrooms & Labs
            </div>
          </div>

          <!-- Interactive welcome button -->
          <button id="welcomeBtn" onclick="showWelcome()">
            🎉 Click for a Welcome Message!
          </button>

          <!-- Welcome message (hidden by default, shown by JS) -->
          <div id="welcomeMsg">
            🌟 Welcome to Horizon Academy — where every learner is a future leader!
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==============================
       ABOUT SECTION
  ============================== -->
  <section id="about">
    <div class="section-inner">
      <div class="about-grid">

        <!-- Left: decorative visual -->
        <div class="about-visual">
          <div class="about-img-block">🎓</div>
          <!-- Floating badge -->
          <div class="about-badge">
            <span class="about-badge-number">A+</span>
            <span class="about-badge-text">Accredited School</span>
          </div>
        </div>

        <!-- Right: text content -->
        <div class="about-text">
          <span class="section-label">About Us</span>
          <h2 class="section-title">A Legacy of Learning Since 1998</h2>
          <p class="section-desc">
            Horizon Academy has been at the forefront of quality education for over two decades.
            We believe every child has the potential to excel — our mission is to unlock it through
            innovative teaching, a safe environment, and holistic development programs.
          </p>

          <div class="about-features">
            <div class="about-feature">
              <div class="feature-icon">📚</div>
              <div>
                <div class="feature-title">Comprehensive Curriculum</div>
                <div class="feature-desc">CBSE/ICSE-aligned syllabus enriched with practical projects, field trips, and research activities.</div>
              </div>
            </div>
            <div class="about-feature">
              <div class="feature-icon">🌍</div>
              <div>
                <div class="feature-title">Global Perspective</div>
                <div class="feature-desc">Exchange programs and international collaborations prepare students for the global stage.</div>
              </div>
            </div>
            <div class="about-feature">
              <div class="feature-icon">🏅</div>
              <div>
                <div class="feature-title">Sports & Extracurriculars</div>
                <div class="feature-desc">State-of-the-art sports facilities, music rooms, and art studios for all-round development.</div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==============================
       COURSES SECTION
  ============================== -->
  <section id="courses">
    <div class="section-inner">
      <div class="courses-header">
        <span class="section-label">What We Offer</span>
        <h2 class="section-title">Our Courses & Programs</h2>
        <p class="section-desc">
          From foundational sciences to creative arts, our course catalogue is designed
          to challenge, inspire, and equip every student for the future.
        </p>
      </div>

      <!-- Course cards grid -->
      <div class="courses-grid">

        <!-- Course 1 -->
        <div class="course-card">
          <div class="course-banner blue">
            🔬
            <span class="course-tag">Science</span>
          </div>
          <div class="course-body">
            <div class="course-title">Science & Technology</div>
            <p class="course-desc">Hands-on lab experiments, robotics workshops, and STEM challenges that bring textbook concepts to life.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ 1 Year</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

        <!-- Course 2 -->
        <div class="course-card">
          <div class="course-banner teal">
            📐
            <span class="course-tag">Math</span>
          </div>
          <div class="course-body">
            <div class="course-title">Advanced Mathematics</div>
            <p class="course-desc">Algebra, calculus, and statistics taught through real-world problem solving and interactive digital tools.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ 1 Year</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

        <!-- Course 3 -->
        <div class="course-card">
          <div class="course-banner violet">
            💻
            <span class="course-tag">Technology</span>
          </div>
          <div class="course-body">
            <div class="course-title">Computer Science & AI</div>
            <p class="course-desc">Coding, web development, and introduction to machine learning — preparing students for a digital world.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ 6 Months</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

        <!-- Course 4 -->
        <div class="course-card">
          <div class="course-banner rose">
            🎨
            <span class="course-tag">Arts</span>
          </div>
          <div class="course-body">
            <div class="course-title">Visual Arts & Design</div>
            <p class="course-desc">Painting, digital illustration, graphic design, and photography to develop creative expression and aesthetic sensibility.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ 6 Months</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

        <!-- Course 5 -->
        <div class="course-card">
          <div class="course-banner amber">
            🌐
            <span class="course-tag">Language</span>
          </div>
          <div class="course-body">
            <div class="course-title">English Language & Literature</div>
            <p class="course-desc">Grammar, creative writing, debate, and classic literature analysis — building communication champions.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ 1 Year</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

        <!-- Course 6 -->
        <div class="course-card">
          <div class="course-banner sky">
            🏃
            <span class="course-tag">Sports</span>
          </div>
          <div class="course-body">
            <div class="course-title">Physical Education & Sports</div>
            <p class="course-desc">Cricket, football, badminton, swimming, athletics — coached by professional trainers for competitive excellence.</p>
            <div class="course-meta">
              <span class="course-duration">⏱ Year-round</span>
              <a href="#contact" class="course-enroll">Enroll Now →</a>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==============================
       CONTACT SECTION
  ============================== -->
  <section id="contact">
    <div class="section-inner">
      <div class="contact-grid">

        <!-- Left: contact info -->
        <div class="contact-info">
          <span class="section-label">Get in Touch</span>
          <h2 class="section-title">We'd Love to Hear From You</h2>
          <p class="section-desc">
            Have a question about admissions, courses, or school events?
            Reach out — our team will get back to you within 24 hours.
          </p>

          <div class="contact-items">
            <div class="contact-item">
              <div class="contact-icon">📍</div>
              <div>
                <div class="contact-item-title">Address</div>
                <div class="contact-item-val">12 Horizon Road, Knowledge Park, Delhi – 110001</div>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">📞</div>
              <div>
                <div class="contact-item-title">Phone</div>
                <div class="contact-item-val">+91 98765 43210</div>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">✉️</div>
              <div>
                <div class="contact-item-title">Email</div>
                <div class="contact-item-val">info@horizonacademy.edu</div>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">🕘</div>
              <div>
                <div class="contact-item-title">Office Hours</div>
                <div class="contact-item-val">Mon – Sat: 8:00 AM – 4:00 PM</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: contact form -->
        <div class="contact-form-wrap">
          <div class="form-title">Send Us a Message 📬</div>

          <form id="contactForm" novalidate>

            <!-- Name field -->
            <div class="form-row">
              <label for="nameInput">Full Name *</label>
              <input type="text" id="nameInput" placeholder="e.g. Rahul Sharma" />
              <span class="error-msg" id="nameErr">⚠ Please enter your full name.</span>
            </div>

            <!-- Email field -->
            <div class="form-row">
              <label for="emailInput">Email Address *</label>
              <input type="email" id="emailInput" placeholder="e.g. rahul@example.com" />
              <span class="error-msg" id="emailErr">⚠ Please enter a valid email address.</span>
            </div>

            <!-- Subject field -->
            <div class="form-row">
              <label for="subjectInput">Subject</label>
              <input type="text" id="subjectInput" placeholder="e.g. Admission Inquiry" />
            </div>

            <!-- Message field -->
            <div class="form-row">
              <label for="msgInput">Message *</label>
              <textarea id="msgInput" placeholder="Type your message here…"></textarea>
              <span class="error-msg" id="msgErr">⚠ Please enter your message.</span>
            </div>

            <!-- Submit button -->
            <button type="submit" id="submitBtn">🚀 Send Message</button>

          </form>

          <!-- Success message (shown after valid submission) -->
          <div id="formSuccess">
            <div class="success-icon">✅</div>
            <p>Message Sent Successfully!</p>
            <small>Thank you for reaching out. We'll respond within 24 hours.</small>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==============================
       FOOTER
  ============================== -->
  <footer>
    <div class="footer-logo">Horizon <span>Academy</span></div>
    <p>🌟 Empowering Minds, Building Futures — since 1998.</p>
    <p style="margin-top:12px;">
      &copy; 2025 Horizon Academy. Designed with ❤️ for learners everywhere.
      &nbsp;|&nbsp; <a href="#home">Back to Top ↑</a>
    </p>
  </footer>

  <!-- Back to top floating button -->
  <button id="backTop" onclick="window.scrollTo({top:0,behavior:'smooth'})" title="Back to Top">↑</button>


  <!-- ==============================
       JAVASCRIPT
  ============================== -->
  <script>

    /* ----------------------------------------
       1. MOBILE HAMBURGER MENU TOGGLE
    ---------------------------------------- */
    const hamburger  = document.getElementById('hamburger');
    const mobileMenu = document.getElementById('mobileMenu');

    hamburger.addEventListener('click', function () {
      hamburger.classList.toggle('open');
      mobileMenu.classList.toggle('open');
    });

    // Close mobile menu when a link is clicked
    function closeMobile() {
      hamburger.classList.remove('open');
      mobileMenu.classList.remove('open');
    }


    /* ----------------------------------------
       2. HEADER SCROLL SHADOW
    ---------------------------------------- */
    const header = document.getElementById('siteHeader');

    window.addEventListener('scroll', function () {
      if (window.scrollY > 40) {
        header.classList.add('scrolled');
      } else {
        header.classList.remove('scrolled');
      }
    });


    /* ----------------------------------------
       3. ACTIVE NAV LINK ON SCROLL
       Highlights the nav link matching the
       currently visible section
    ---------------------------------------- */
    const sections  = document.querySelectorAll('section[id]');
    const navItems  = document.querySelectorAll('.nav-links a');

    window.addEventListener('scroll', function () {
      let currentSection = '';

      sections.forEach(function (sec) {
        const sectionTop = sec.offsetTop - 100;
        if (window.scrollY >= sectionTop) {
          currentSection = sec.getAttribute('id');
        }
      });

      navItems.forEach(function (link) {
        link.classList.remove('active');
        if (link.getAttribute('href') === '#' + currentSection) {
          link.classList.add('active');
        }
      });
    });


    /* ----------------------------------------
       4. BACK-TO-TOP BUTTON VISIBILITY
    ---------------------------------------- */
    const backTop = document.getElementById('backTop');

    window.addEventListener('scroll', function () {
      if (window.scrollY > 400) {
        backTop.classList.add('visible');
      } else {
        backTop.classList.remove('visible');
      }
    });


    /* ----------------------------------------
       5. INTERACTIVE WELCOME BUTTON
       Clicking the hero card button shows
       a friendly welcome message
    ---------------------------------------- */
    function showWelcome() {
      const msg = document.getElementById('welcomeMsg');
      const btn = document.getElementById('welcomeBtn');

      if (msg.style.display === 'block') {
        // Toggle off
        msg.style.display = 'none';
        btn.textContent = '🎉 Click for a Welcome Message!';
      } else {
        // Toggle on
        msg.style.display = 'block';
        btn.textContent = '✖ Hide Message';
      }
    }


    /* ----------------------------------------
       6. CONTACT FORM VALIDATION
       Checks:
         - Name field is not empty
         - Email is not empty and is valid format
         - Message field is not empty
       On success: shows a success banner
    ---------------------------------------- */
    const contactForm = document.getElementById('contactForm');

    contactForm.addEventListener('submit', function (e) {
      e.preventDefault(); // Stop default page reload

      // Get field values (trimmed of whitespace)
      const name    = document.getElementById('nameInput').value.trim();
      const email   = document.getElementById('emailInput').value.trim();
      const message = document.getElementById('msgInput').value.trim();

      // Clear previous error states
      clearErrors();

      let isValid = true; // Assume form is valid until a check fails

      // --- Validate Name ---
      if (name === '') {
        showError('nameInput', 'nameErr');
        isValid = false;
      }

      // --- Validate Email ---
      // Simple regex pattern: something@something.something
      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (email === '') {
        showError('emailInput', 'emailErr');
        isValid = false;
      } else if (!emailPattern.test(email)) {
        showError('emailInput', 'emailErr');
        document.getElementById('emailErr').textContent = '⚠ Please enter a valid email (e.g. you@example.com).';
        isValid = false;
      }

      // --- Validate Message ---
      if (message === '') {
        showError('msgInput', 'msgErr');
        isValid = false;
      }

      // --- If all valid, show success ---
      if (isValid) {
        contactForm.reset();                              // Clear the form
        document.getElementById('formSuccess').style.display = 'block'; // Show success box

        // Hide the success message again after 6 seconds
        setTimeout(function () {
          document.getElementById('formSuccess').style.display = 'none';
        }, 6000);
      }
    });


    /* Helper: mark a field as error and show its error message */
    function showError(inputId, errId) {
      document.getElementById(inputId).classList.add('error');
      document.getElementById(errId).classList.add('show');
    }

    /* Helper: remove all error states */
    function clearErrors() {
      // Remove 'error' class from all inputs
      document.querySelectorAll('.form-row input, .form-row textarea').forEach(function (el) {
        el.classList.remove('error');
      });
      // Hide all error messages
      document.querySelectorAll('.error-msg').forEach(function (el) {
        el.classList.remove('show');
        // Reset email error text to default
        if (el.id === 'emailErr') {
          el.textContent = '⚠ Please enter a valid email address.';
        }
      });
    }

    /* Clear error on input when user starts typing */
    document.querySelectorAll('.form-row input, .form-row textarea').forEach(function (el) {
      el.addEventListener('input', function () {
        this.classList.remove('error');
      });
    });

  </script>

</body>
</html>
