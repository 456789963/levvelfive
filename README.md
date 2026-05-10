<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Levvel 5 — Terrace Restro & Café, Surat</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --black: #0a0806;
      --dark: #110e0a;
      --surface: #1a1410;
      --gold: #c9a84c;
      --gold-light: #e8c97a;
      --gold-dim: #7a6230;
      --cream: #f5efe6;
      --cream-dim: #b8a898;
      --accent: #8b4513;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--cream);
      font-family: 'DM Sans', sans-serif;
      font-weight: 300;
      overflow-x: hidden;
      cursor: none;
    }

    .cursor {
      position: fixed; width: 8px; height: 8px;
      background: var(--gold); border-radius: 50%;
      pointer-events: none; z-index: 9999;
      transform: translate(-50%, -50%);
      transition: transform 0.1s, width 0.3s, height 0.3s;
      mix-blend-mode: difference;
    }
    .cursor-ring {
      position: fixed; width: 36px; height: 36px;
      border: 1px solid rgba(201,168,76,0.5); border-radius: 50%;
      pointer-events: none; z-index: 9998;
      transform: translate(-50%, -50%);
      transition: transform 0.15s ease-out, width 0.3s, height 0.3s, border-color 0.3s;
    }

    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      padding: 28px 60px;
      display: flex; align-items: center; justify-content: space-between;
      background: linear-gradient(to bottom, rgba(10,8,6,0.95), transparent);
    }
    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem; font-weight: 300; letter-spacing: 0.15em;
      color: var(--gold); text-decoration: none;
    }
    .nav-logo span { font-style: italic; }
    .nav-links { display: flex; gap: 40px; list-style: none; }
    .nav-links a {
      color: var(--cream-dim); text-decoration: none;
      font-size: 0.72rem; letter-spacing: 0.2em; text-transform: uppercase;
      transition: color 0.3s;
    }
    .nav-links a:hover { color: var(--gold); }
    .nav-cta {
      border: 1px solid var(--gold); color: var(--gold);
      padding: 10px 24px; text-decoration: none;
      font-size: 0.7rem; letter-spacing: 0.2em; text-transform: uppercase;
      transition: all 0.3s;
    }
    .nav-cta:hover { background: var(--gold); color: var(--black); }

    #hero {
      height: 100vh; position: relative;
      display: flex; align-items: center; justify-content: center;
      overflow: hidden;
    }
    .hero-bg {
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 50% 40%, rgba(139,69,19,0.12) 0%, transparent 70%),
        radial-gradient(ellipse 60% 80% at 20% 80%, rgba(201,168,76,0.06) 0%, transparent 60%),
        linear-gradient(160deg, #0a0806 0%, #1a0f08 40%, #0d0b08 100%);
    }
    .hero-bg::after {
      content: '';
      position: absolute; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      opacity: 0.4; pointer-events: none;
    }

    .hero-line { position: absolute; background: var(--gold-dim); opacity: 0.2; }
    .hero-line-1 { width: 1px; height: 120px; top: 0; left: 50%; animation: lineDown 2s ease forwards 0.5s; transform-origin: top; transform: scaleY(0); }
    .hero-line-2 { width: 80px; height: 1px; bottom: 120px; right: 60px; animation: lineRight 1.5s ease forwards 1s; transform-origin: left; transform: scaleX(0); }
    .hero-line-3 { width: 1px; height: 80px; bottom: 0; right: 60px; animation: lineDown 1.5s ease forwards 0.8s; transform-origin: top; transform: scaleY(0); }
    @keyframes lineDown { to { transform: scaleY(1); } }
    @keyframes lineRight { to { transform: scaleX(1); } }

    .hero-ring {
      position: absolute; width: 500px; height: 500px;
      border: 1px solid rgba(201,168,76,0.08); border-radius: 50%;
      animation: spin 30s linear infinite;
      top: 50%; left: 50%; transform: translate(-50%, -50%);
    }
    .hero-ring::before {
      content: ''; position: absolute;
      width: 8px; height: 8px; background: var(--gold);
      border-radius: 50%; top: -4px; left: 50%; opacity: 0.4;
    }
    .hero-ring-2 {
      width: 700px; height: 700px;
      border-color: rgba(201,168,76,0.04);
      animation: spin 50s linear infinite reverse;
      top: 50%; left: 50%; transform: translate(-50%, -50%);
    }
    @keyframes spin { to { transform: translate(-50%,-50%) rotate(360deg); } }

    .hero-content {
      position: relative; text-align: center; z-index: 2;
      animation: fadeUp 1.2s ease forwards;
    }
    @keyframes fadeUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }

    .hero-eyebrow {
      font-size: 0.65rem; letter-spacing: 0.4em; text-transform: uppercase;
      color: var(--gold); margin-bottom: 24px;
      display: flex; align-items: center; gap: 16px; justify-content: center;
    }
    .hero-eyebrow::before, .hero-eyebrow::after {
      content: ''; width: 40px; height: 1px; background: var(--gold-dim);
    }

    .hero-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(5rem, 12vw, 10rem);
      font-weight: 300; line-height: 0.9;
      color: var(--cream); letter-spacing: -0.02em;
    }
    .hero-title em { display: block; font-style: italic; color: var(--gold); font-weight: 300; }
    .hero-title .level-num {
      display: inline-block;
      background: linear-gradient(135deg, var(--gold), var(--gold-light), var(--gold));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-sub {
      margin-top: 28px; font-size: 0.8rem;
      letter-spacing: 0.25em; text-transform: uppercase; color: var(--cream-dim);
    }

    .hero-actions {
      margin-top: 52px; display: flex; gap: 20px; justify-content: center; align-items: center;
    }
    .btn-primary {
      background: var(--gold); color: var(--black);
      padding: 16px 40px; text-decoration: none;
      font-size: 0.72rem; letter-spacing: 0.2em; text-transform: uppercase;
      font-weight: 500; transition: all 0.3s; display: inline-block;
    }
    .btn-primary:hover { background: var(--gold-light); transform: translateY(-2px); }
    .btn-ghost {
      border: 1px solid rgba(201,168,76,0.4); color: var(--cream-dim);
      padding: 16px 40px; text-decoration: none;
      font-size: 0.72rem; letter-spacing: 0.2em; text-transform: uppercase;
      transition: all 0.3s; display: inline-block;
    }
    .btn-ghost:hover { border-color: var(--gold); color: var(--gold); }

    .hero-scroll {
      position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%);
      display: flex; flex-direction: column; align-items: center; gap: 10px;
      color: var(--gold-dim); font-size: 0.6rem; letter-spacing: 0.3em; text-transform: uppercase;
      animation: bounce 2s ease-in-out infinite;
    }
    .scroll-bar { width: 1px; height: 50px; background: linear-gradient(to bottom, var(--gold-dim), transparent); }
    @keyframes bounce { 0%,100%{transform:translateX(-50%) translateY(0)} 50%{transform:translateX(-50%) translateY(6px)} }

    #about {
      padding: 140px 60px;
      display: grid; grid-template-columns: 1fr 1fr; gap: 100px; align-items: center;
      max-width: 1300px; margin: 0 auto;
    }
    .about-img-frame {
      width: 100%; aspect-ratio: 3/4;
      background: linear-gradient(135deg, #1a1008 0%, #2a1a0a 50%, #1a1008 100%);
      position: relative; overflow: hidden;
    }
    .about-img-frame::before {
      content: ''; position: absolute; inset: 0;
      background: radial-gradient(ellipse at 30% 30%, rgba(201,168,76,0.15), transparent 60%),
        radial-gradient(ellipse at 70% 70%, rgba(139,69,19,0.2), transparent 60%);
    }
    .about-img-inner {
      position: absolute; inset: 0;
      display: flex; align-items: center; justify-content: center;
      flex-direction: column; gap: 16px;
    }
    .rooftop-icon { font-size: 4rem; opacity: 0.3; }
    .about-img-text {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1rem; color: var(--gold-dim); letter-spacing: 0.2em; text-transform: uppercase;
    }
    .about-img-frame::after {
      content: ''; position: absolute; top: 16px; left: 16px; right: 16px; bottom: 16px;
      border: 1px solid rgba(201,168,76,0.15); pointer-events: none;
    }
    .about-badge {
      position: absolute; bottom: -24px; right: -24px;
      width: 120px; height: 120px; background: var(--gold); color: var(--black);
      border-radius: 50%; display: flex; flex-direction: column; align-items: center; justify-content: center;
    }
    .about-visual { position: relative; }
    .badge-num { font-family: 'Cormorant Garamond', serif; font-size: 2.5rem; font-weight: 300; line-height: 1; }
    .badge-label { font-size: 0.5rem; letter-spacing: 0.15em; text-transform: uppercase; font-weight: 500; }

    .section-label {
      font-size: 0.6rem; letter-spacing: 0.4em; text-transform: uppercase;
      color: var(--gold); margin-bottom: 20px;
      display: flex; align-items: center; gap: 12px;
    }
    .section-label::before { content: ''; width: 24px; height: 1px; background: var(--gold); }
    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.5rem, 5vw, 4rem); font-weight: 300;
      line-height: 1.1; color: var(--cream); margin-bottom: 28px;
    }
    .section-title em { font-style: italic; color: var(--gold); }
    .about-text { color: var(--cream-dim); line-height: 1.9; font-size: 0.92rem; margin-bottom: 20px; }
    .stat-row { display: flex; gap: 48px; margin-top: 48px; padding-top: 48px; border-top: 1px solid rgba(201,168,76,0.12); }
    .stat-num { font-family: 'Cormorant Garamond', serif; font-size: 2.5rem; font-weight: 300; color: var(--gold); }
    .stat-desc { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--cream-dim); margin-top: 4px; }

    .gold-divider {
      display: flex; align-items: center; gap: 20px;
      padding: 0 60px; max-width: 1300px; margin: 0 auto;
    }
    .gold-divider::before, .gold-divider::after {
      content: ''; flex: 1; height: 1px;
      background: linear-gradient(to right, transparent, rgba(201,168,76,0.3), transparent);
    }
    .divider-icon { color: var(--gold-dim); font-size: 1.2rem; }

    #menu { padding: 120px 60px; background: var(--dark); }
    .menu-header { text-align: center; margin-bottom: 80px; }
    .menu-header .section-label { justify-content: center; }
    .menu-header .section-label::before { display: none; }

    .menu-tabs {
      display: flex; gap: 0; justify-content: center;
      border-bottom: 1px solid rgba(201,168,76,0.15); margin-bottom: 60px; flex-wrap: wrap;
    }
    .tab-btn {
      background: none; border: none; cursor: pointer; padding: 16px 32px;
      font-family: 'DM Sans', sans-serif; font-size: 0.7rem; letter-spacing: 0.2em;
      text-transform: uppercase; color: var(--cream-dim); position: relative; transition: color 0.3s;
    }
    .tab-btn.active { color: var(--gold); }
    .tab-btn.active::after {
      content: ''; position: absolute; bottom: -1px; left: 0; right: 0; height: 2px; background: var(--gold);
    }
    .tab-btn:hover { color: var(--gold); }

    .menu-grid {
      display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
      gap: 2px; max-width: 1200px; margin: 0 auto;
    }
    .menu-item {
      background: var(--surface); padding: 28px 32px;
      display: flex; justify-content: space-between; align-items: flex-start;
      gap: 20px; transition: background 0.3s; border: 1px solid transparent;
    }
    .menu-item:hover { background: #1f1812; border-color: rgba(201,168,76,0.1); }
    .menu-item-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem; font-weight: 400; color: var(--cream); margin-bottom: 6px;
    }
    .menu-item-desc { font-size: 0.78rem; color: var(--cream-dim); line-height: 1.6; }
    .menu-item-tag {
      font-size: 0.55rem; letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--gold); background: rgba(201,168,76,0.08);
      padding: 3px 8px; border-radius: 2px; margin-top: 8px; display: inline-block;
    }
    .menu-price {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem; font-weight: 300; color: var(--gold); white-space: nowrap;
    }
    .menu-price span { font-size: 0.8rem; }
    .tab-content { display: none; }
    .tab-content.active { display: block; }

    #experience { padding: 140px 60px; max-width: 1300px; margin: 0 auto; }
    .exp-header { text-align: center; margin-bottom: 80px; }
    .exp-header .section-label { justify-content: center; }
    .exp-header .section-label::before { display: none; }
    .exp-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2px; }
    .exp-card {
      background: var(--surface); padding: 48px 36px; position: relative;
      overflow: hidden; transition: transform 0.4s;
    }
    .exp-card:hover { transform: translateY(-4px); }
    .exp-card::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px;
      background: linear-gradient(to right, transparent, var(--gold), transparent);
      transform: scaleX(0); transition: transform 0.4s;
    }
    .exp-card:hover::before { transform: scaleX(1); }
    .exp-num { font-family: 'Cormorant Garamond', serif; font-size: 4rem; font-weight: 300; color: rgba(201,168,76,0.12); line-height: 1; margin-bottom: 24px; }
    .exp-icon { font-size: 2rem; margin-bottom: 20px; }
    .exp-title { font-family: 'Cormorant Garamond', serif; font-size: 1.6rem; font-weight: 400; color: var(--cream); margin-bottom: 16px; }
    .exp-desc { font-size: 0.85rem; color: var(--cream-dim); line-height: 1.8; }

    #ambiance { padding: 0; background: var(--dark); overflow: hidden; }
    .ambiance-hero {
      height: 70vh; position: relative; display: flex; align-items: center; justify-content: center;
      background: linear-gradient(135deg, #0f0a05 0%, #1f1208 50%, #0f0a05 100%);
    }
    .ambiance-hero::before {
      content: ''; position: absolute; inset: 0;
      background: radial-gradient(ellipse 100% 80% at 50% 50%, rgba(201,168,76,0.05) 0%, transparent 70%);
    }
    .ambiance-quote { position: relative; text-align: center; padding: 0 40px; z-index: 2; }
    .quote-mark { font-family: 'Cormorant Garamond', serif; font-size: 8rem; color: rgba(201,168,76,0.1); line-height: 0.5; display: block; margin-bottom: 20px; }
    .quote-text { font-family: 'Cormorant Garamond', serif; font-size: clamp(1.8rem, 4vw, 3rem); font-style: italic; font-weight: 300; color: var(--cream); line-height: 1.4; max-width: 800px; }
    .quote-sub { margin-top: 24px; font-size: 0.7rem; letter-spacing: 0.3em; text-transform: uppercase; color: var(--gold-dim); }
    .ambiance-strip { display: grid; grid-template-columns: repeat(4, 1fr); }
    .ambiance-tile { aspect-ratio: 1; background: var(--surface); display: flex; align-items: flex-end; padding: 24px; position: relative; overflow: hidden; transition: transform 0.4s; }
    .ambiance-tile:hover { transform: scale(1.02); z-index: 2; }
    .ambiance-tile-bg { position: absolute; inset: 0; }
    .tile-1 .ambiance-tile-bg { background: linear-gradient(135deg, #1a1008, #2d1a08); }
    .tile-2 .ambiance-tile-bg { background: linear-gradient(135deg, #0f1a0a, #1a2d10); }
    .tile-3 .ambiance-tile-bg { background: linear-gradient(135deg, #1a080a, #2d0f10); }
    .tile-4 .ambiance-tile-bg { background: linear-gradient(135deg, #081a1a, #0f2d2d); }
    .ambiance-tile-bg::after { content: ''; position: absolute; inset: 0; background: linear-gradient(to top, rgba(0,0,0,0.7), transparent); }
    .ambiance-tile-label { position: relative; z-index: 1; font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; color: var(--cream); }
    .ambiance-icon { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -60%); font-size: 3rem; opacity: 0.2; }

    #reserve {
      padding: 140px 60px; display: grid; grid-template-columns: 1fr 1fr; gap: 100px;
      max-width: 1300px; margin: 0 auto; align-items: center;
    }
    .reserve-detail { display: flex; gap: 20px; align-items: flex-start; padding: 24px 0; border-bottom: 1px solid rgba(201,168,76,0.1); }
    .reserve-detail:first-of-type { border-top: 1px solid rgba(201,168,76,0.1); margin-top: 40px; }
    .detail-icon { font-size: 1.2rem; color: var(--gold); flex-shrink: 0; margin-top: 2px; }
    .detail-label { font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--gold-dim); margin-bottom: 4px; }
    .detail-val { font-size: 0.92rem; color: var(--cream-dim); line-height: 1.6; }
    .detail-val a { color: var(--gold); text-decoration: none; }
    .detail-val a:hover { text-decoration: underline; }
    .reserve-form { background: var(--surface); padding: 56px 48px; }
    .form-row { margin-bottom: 28px; }
    .form-label { display: block; font-size: 0.62rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--gold-dim); margin-bottom: 10px; }
    .form-input, .form-select {
      width: 100%; background: rgba(255,255,255,0.03);
      border: 1px solid rgba(201,168,76,0.15); color: var(--cream);
      padding: 14px 18px; font-family: 'DM Sans', sans-serif;
      font-size: 0.88rem; outline: none; transition: border-color 0.3s; -webkit-appearance: none;
    }
    .form-input:focus, .form-select:focus { border-color: rgba(201,168,76,0.5); }
    .form-input::placeholder { color: rgba(245,239,230,0.2); }
    .form-select option { background: #1a1410; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    .btn-submit {
      width: 100%; background: var(--gold); color: var(--black); border: none;
      padding: 18px; cursor: pointer; font-family: 'DM Sans', sans-serif;
      font-size: 0.72rem; letter-spacing: 0.25em; text-transform: uppercase;
      font-weight: 500; margin-top: 8px; transition: all 0.3s;
    }
    .btn-submit:hover { background: var(--gold-light); transform: translateY(-1px); }

    footer {
      background: #050403; padding: 60px;
      display: flex; align-items: center; justify-content: space-between;
      border-top: 1px solid rgba(201,168,76,0.1); flex-wrap: wrap; gap: 32px;
    }
    .footer-logo { font-family: 'Cormorant Garamond', serif; font-size: 1.6rem; font-weight: 300; color: var(--gold-dim); }
    .footer-logo em { font-style: italic; }
    .footer-copy { font-size: 0.72rem; color: rgba(184,168,152,0.4); letter-spacing: 0.1em; }
    .footer-links { display: flex; gap: 28px; }
    .footer-links a { font-size: 0.68rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--cream-dim); text-decoration: none; transition: color 0.3s; }
    .footer-links a:hover { color: var(--gold); }

    .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.8s ease, transform 0.8s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal-delay-1 { transition-delay: 0.15s; }
    .reveal-delay-2 { transition-delay: 0.3s; }
    .reveal-delay-3 { transition-delay: 0.45s; }
    .menu-toggle { display: none; background: none; border: none; cursor: pointer; color: var(--gold); font-size: 1.5rem; }

    @media (max-width: 900px) {
      nav { padding: 20px 24px; }
      .nav-links, .nav-cta { display: none; }
      .menu-toggle { display: block; }
      #about { grid-template-columns: 1fr; gap: 60px; padding: 80px 24px; }
      .about-visual { order: -1; }
      #menu { padding: 80px 24px; }
      .tab-btn { padding: 12px 16px; font-size: 0.62rem; }
      .menu-grid { grid-template-columns: 1fr; }
      #experience { padding: 80px 24px; }
      .exp-grid { grid-template-columns: 1fr; }
      .ambiance-strip { grid-template-columns: repeat(2, 1fr); }
      #reserve { grid-template-columns: 1fr; gap: 60px; padding: 80px 24px; }
      .reserve-form { padding: 32px 24px; }
      .form-grid { grid-template-columns: 1fr; }
      footer { padding: 40px 24px; flex-direction: column; text-align: center; }
      .hero-actions { flex-direction: column; gap: 12px; }
      .gold-divider { padding: 0 24px; }
      .stat-row { gap: 28px; }
    }
  </style>
</head>
<body>

  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursor-ring"></div>

  <nav>
    <a href="#hero" class="nav-logo">Levvel <span>Five</span></a>
    <ul class="nav-links">
      <li><a href="#about">Story</a></li>
      <li><a href="#menu">Menu</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#reserve">Reserve</a></li>
    </ul>
    <a href="tel:+919727955853" class="nav-cta">Call to Reserve</a>
    <button class="menu-toggle">☰</button>
  </nav>

  <section id="hero">
    <div class="hero-bg"></div>
    <div class="hero-ring"></div>
    <div class="hero-ring hero-ring-2"></div>
    <div class="hero-line hero-line-1"></div>
    <div class="hero-line hero-line-2"></div>
    <div class="hero-line hero-line-3"></div>
    <div class="hero-content">
      <div class="hero-eyebrow">Adajan, Surat · Since 2018</div>
      <h1 class="hero-title">
        <span class="level-num">Levvel</span>
        <em>Five</em>
      </h1>
      <p class="hero-sub">Terrace Restro &amp; Café · 5th Floor · Surat</p>
      <div class="hero-actions">
        <a href="#reserve" class="btn-primary">Reserve a Table</a>
        <a href="#menu" class="btn-ghost">Explore Menu</a>
      </div>
    </div>
    <div class="hero-scroll">
      <div class="scroll-bar"></div>
      Scroll
    </div>
  </section>

  <section id="about">
    <div class="about-visual reveal">
      <div class="about-img-frame">
        <div class="about-img-inner">
          <div class="rooftop-icon">🏙️</div>
          <div class="about-img-text">Rooftop Dining</div>
        </div>
      </div>
      <div class="about-badge">
        <div class="badge-num">5★</div>
        <div class="badge-label">Floor</div>
      </div>
    </div>
    <div class="about-text-col">
      <div class="section-label reveal">Our Story</div>
      <h2 class="section-title reveal reveal-delay-1">Dining above <em>the ordinary</em></h2>
      <p class="about-text reveal reveal-delay-2">Perched on the 5th floor of Royal Trade Centre, Levvel 5 is Surat's most talked-about terrace dining destination. We combine multi-cuisine mastery with a rooftop ambience that transforms every meal into a memory.</p>
      <p class="about-text reveal reveal-delay-2">From bamboo cubicles to open-sky floor seating, every corner of Levvel 5 is crafted for an experience you'll want to live again. Our open kitchen lets you watch the craft behind every dish.</p>
      <div class="stat-row reveal reveal-delay-3">
        <div class="stat-item">
          <div class="stat-num">4,100+</div>
          <div class="stat-desc">Google Reviews</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">4.4★</div>
          <div class="stat-desc">Rating</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">113+</div>
          <div class="stat-desc">Dishes</div>
        </div>
      </div>
    </div>
  </section>

  <div class="gold-divider"><div class="divider-icon">✦</div></div>

  <section id="menu">
    <div class="menu-header">
      <div class="section-label reveal">Culinary Selection</div>
      <h2 class="section-title reveal reveal-delay-1">Our <em>Menu</em></h2>
    </div>
    <div class="menu-tabs">
      <button class="tab-btn active" onclick="showTab('thali', this)">Thali & Combos</button>
      <button class="tab-btn" onclick="showTab('mains', this)">Main Course</button>
      <button class="tab-btn" onclick="showTab('starters', this)">Starters</button>
      <button class="tab-btn" onclick="showTab('chinese', this)">Chinese</button>
      <button class="tab-btn" onclick="showTab('breads', this)">Breads</button>
      <button class="tab-btn" onclick="showTab('drinks', this)">Drinks</button>
    </div>

    <div id="tab-thali" class="tab-content active">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Punjabi Thali</div><div class="menu-item-desc">Paneer Sabji · Veg Sabji · 2 Tandoori Butter Roti · Dal Fry · Jeera Rice · Salad · Achar · Raita · Papad</div><span class="menu-item-tag">Bestseller</span></div><div class="menu-price"><span>₹</span>330</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Punjabi Thali Mini</div><div class="menu-item-desc">Paneer Sabji · 2 Butter Tandoori Roti · Salad · Pickle</div><span class="menu-item-tag">Bestseller</span></div><div class="menu-price"><span>₹</span>240</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Levvel 5 Special Khichdi</div><div class="menu-item-desc">Served with Plain Curd, Pickle & Papad</div></div><div class="menu-price"><span>₹</span>230</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Hakka Noodles Combo</div><div class="menu-item-desc">With Schezwan Gravy and Cabbage Salad</div></div><div class="menu-price"><span>₹</span>240</div></div>
      </div>
    </div>

    <div id="tab-mains" class="tab-content">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Dal Makhani</div><div class="menu-item-desc">Rich and creamy North Indian lentil curry, slow-cooked to perfection</div></div><div class="menu-price"><span>₹</span>220</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Paneer Tikka Masala</div><div class="menu-item-desc">Grilled paneer cubes in a rich spiced tomato-cream sauce</div><span class="menu-item-tag">Bestseller</span></div><div class="menu-price"><span>₹</span>250</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Paneer Lababdar</div><div class="menu-item-desc">Succulent paneer cubes in a velvety aromatic onion-tomato gravy</div></div><div class="menu-price"><span>₹</span>290</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Mexican Garden Sizzler</div><div class="menu-item-desc">Seasonal vegetables with Mexican spices, served sizzling hot</div></div><div class="menu-price"><span>₹</span>320</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Veg Lasagne</div><div class="menu-item-desc">Layered pasta with rich béchamel and garden vegetables</div></div><div class="menu-price"><span>₹</span>280</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Veg Fried Rice</div><div class="menu-item-desc">Fragrant stir-fried rice with colorful seasonal vegetables</div></div><div class="menu-price"><span>₹</span>199</div></div>
      </div>
    </div>

    <div id="tab-starters" class="tab-content">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Veg Crispy</div><div class="menu-item-desc">Crunchy fried vegetables with house dipping sauce</div><span class="menu-item-tag">Must Try</span></div><div class="menu-price"><span>₹</span>199</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">American Cheese Corn Balls</div><div class="menu-item-desc">Golden fried balls stuffed with sweet corn and melted cheese</div></div><div class="menu-price"><span>₹</span>220</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Paneer Tikka</div><div class="menu-item-desc">Marinated cottage cheese grilled to perfection in tandoor</div></div><div class="menu-price"><span>₹</span>260</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Falafel</div><div class="menu-item-desc">Lebanese-style chickpea patties with tahini and fresh herbs</div></div><div class="menu-price"><span>₹</span>180</div></div>
      </div>
    </div>

    <div id="tab-chinese" class="tab-content">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Hakka Noodles</div><div class="menu-item-desc">Wok-tossed noodles with vegetables in classic Chinese sauce</div></div><div class="menu-price"><span>₹</span>180</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Schezwan Fried Rice</div><div class="menu-item-desc">Spicy Sichuan-style fried rice with crispy vegetables</div></div><div class="menu-price"><span>₹</span>190</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Manchurian Gravy</div><div class="menu-item-desc">Crispy vegetable balls in tangy Indo-Chinese sauce</div></div><div class="menu-price"><span>₹</span>210</div></div>
      </div>
    </div>

    <div id="tab-breads" class="tab-content">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Cheese Garlic Bread</div><div class="menu-item-desc">Toasted bread with herb butter and melted mozzarella</div><span class="menu-item-tag">Most Loved</span></div><div class="menu-price"><span>₹</span>180</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Butter Tandoori Roti</div><div class="menu-item-desc">Soft whole-wheat bread brushed with fresh butter from tandoor</div></div><div class="menu-price"><span>₹</span>40</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Paneer Butter Masala Naan</div><div class="menu-item-desc">Stuffed leavened bread with paneer and spiced filling</div></div><div class="menu-price"><span>₹</span>90</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Karari Roomali</div><div class="menu-item-desc">Crispy thin bread, classic companion to any gravy</div></div><div class="menu-price"><span>₹</span>50</div></div>
      </div>
    </div>

    <div id="tab-drinks" class="tab-content">
      <div class="menu-grid">
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Sunshine Mocktail</div><div class="menu-item-desc">Levvel 5's signature refreshing blend</div><span class="menu-item-tag">Signature</span></div><div class="menu-price"><span>₹</span>180</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Pina Colada</div><div class="menu-item-desc">Tropical pineapple and coconut mocktail</div></div><div class="menu-price"><span>₹</span>160</div></div>
        <div class="menu-item"><div class="menu-item-info"><div class="menu-item-name">Broccoli Almond Soup</div><div class="menu-item-desc">Made from broccoli, almond & spinach flavoured with cream</div></div><div class="menu-price"><span>₹</span>300</div></div>
      </div>
    </div>
  </section>

  <section id="experience">
    <div class="exp-header">
      <div class="section-label reveal">Why Levvel 5</div>
      <h2 class="section-title reveal reveal-delay-1">The <em>Experience</em></h2>
    </div>
    <div class="exp-grid">
      <div class="exp-card reveal"><div class="exp-num">01</div><div class="exp-icon">🎋</div><div class="exp-title">Bamboo Cubicles</div><div class="exp-desc">Private bamboo-walled seating pods surrounded by lush greenery — your own slice of calm in the city.</div></div>
      <div class="exp-card reveal reveal-delay-1"><div class="exp-num">02</div><div class="exp-icon">🌇</div><div class="exp-title">Open Sky Terrace</div><div class="exp-desc">Floor seating under open skies with a refreshing city breeze. Perfect for evenings with friends and family.</div></div>
      <div class="exp-card reveal reveal-delay-2"><div class="exp-num">03</div><div class="exp-icon">👨‍🍳</div><div class="exp-title">Open Kitchen</div><div class="exp-desc">Watch your food come to life behind glass. Our open kitchen is our promise of freshness and hygiene.</div></div>
    </div>
  </section>

  <section id="ambiance">
    <div class="ambiance-hero">
      <div class="ambiance-quote">
        <span class="quote-mark">"</span>
        <p class="quote-text">A place where the city view meets culinary craft — and every evening becomes unforgettable</p>
        <p class="quote-sub">— Levvel 5, Adajan, Surat</p>
      </div>
    </div>
    <div class="ambiance-strip">
      <div class="ambiance-tile tile-1"><div class="ambiance-tile-bg"></div><div class="ambiance-icon">🎋</div><div class="ambiance-tile-label">Bamboo Seating</div></div>
      <div class="ambiance-tile tile-2"><div class="ambiance-tile-bg"></div><div class="ambiance-icon">🌿</div><div class="ambiance-tile-label">Garden Vibes</div></div>
      <div class="ambiance-tile tile-3"><div class="ambiance-tile-bg"></div><div class="ambiance-icon">🍽️</div><div class="ambiance-tile-label">Open Kitchen</div></div>
      <div class="ambiance-tile tile-4"><div class="ambiance-tile-bg"></div><div class="ambiance-icon">🌃</div><div class="ambiance-tile-label">Night Terrace</div></div>
    </div>
  </section>

  <section id="reserve">
    <div class="reserve-info">
      <div class="section-label reveal">Come Visit Us</div>
      <h2 class="section-title reveal reveal-delay-1">Reserve Your <em>Table</em></h2>
      <p class="about-text reveal reveal-delay-2">Walk in or call ahead to secure the best rooftop spot in Surat. We're open every day of the week.</p>
      <div class="reserve-detail reveal"><div class="detail-icon">📍</div><div><div class="detail-label">Address</div><div class="detail-val">515, 5th Floor, Royal Trade Centre,<br>Opposite Star Bazaar, Adajan Gam, Surat – 395009</div></div></div>
      <div class="reserve-detail reveal"><div class="detail-icon">📞</div><div><div class="detail-label">Phone</div><div class="detail-val"><a href="tel:+919727955853">+91 97279 55853</a></div></div></div>
      <div class="reserve-detail reveal"><div class="detail-icon">🕐</div><div><div class="detail-label">Hours</div><div class="detail-val">Monday – Sunday<br>11:30 AM – 11:00 PM</div></div></div>
      <div class="reserve-detail reveal"><div class="detail-icon">🍽️</div><div><div class="detail-label">Cuisine</div><div class="detail-val">North Indian · Chinese · Continental · Mexican · Italian · Pizza</div></div></div>
    </div>
    <div class="reserve-form reveal">
      <div class="section-label" style="margin-bottom:28px;">Book a Table</div>
      <div class="form-row"><label class="form-label">Full Name</label><input type="text" class="form-input" placeholder="Your name"></div>
      <div class="form-grid">
        <div class="form-row"><label class="form-label">Phone</label><input type="tel" class="form-input" placeholder="+91 XXXXX XXXXX"></div>
        <div class="form-row"><label class="form-label">Guests</label><select class="form-select form-input"><option value="">Select</option><option>1 – 2 Guests</option><option>3 – 4 Guests</option><option>5 – 6 Guests</option><option>7+ Guests</option></select></div>
      </div>
      <div class="form-grid">
        <div class="form-row"><label class="form-label">Date</label><input type="date" class="form-input"></div>
        <div class="form-row"><label class="form-label">Time</label><select class="form-select form-input"><option value="">Preferred Time</option><option>12:00 PM – 2:00 PM</option><option>2:00 PM – 5:00 PM</option><option>5:00 PM – 7:00 PM</option><option>7:00 PM – 9:00 PM</option><option>9:00 PM – 11:00 PM</option></select></div>
      </div>
      <div class="form-row"><label class="form-label">Special Request</label><input type="text" class="form-input" placeholder="Anniversary setup, dietary needs..."></div>
      <button class="btn-submit" onclick="handleReserve()">Confirm Reservation</button>
    </div>
  </section>

  <footer>
    <div>
      <div class="footer-logo">Levvel <em>Five</em></div>
      <div class="footer-copy" style="margin-top:8px;">© 2025 Levvel 5 Restaurant · Adajan, Surat</div>
    </div>
    <div class="footer-links">
      <a href="#about">Story</a>
      <a href="#menu">Menu</a>
      <a href="#experience">Experience</a>
      <a href="#reserve">Reserve</a>
      <a href="tel:+919727955853">Call Us</a>
    </div>
  </footer>

  <script>
    const cursor = document.getElementById('cursor');
    const ring = document.getElementById('cursor-ring');
    document.addEventListener('mousemove', e => {
      cursor.style.left = e.clientX + 'px';
      cursor.style.top = e.clientY + 'px';
      ring.style.left = e.clientX + 'px';
      ring.style.top = e.clientY + 'px';
    });

    function showTab(id, btn) {
      document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById('tab-' + id).classList.add('active');
      btn.classList.add('active');
    }

    const observer = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
    }, { threshold: 0.1 });
    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

    function handleReserve() {
      const name = document.querySelector('#reserve input[placeholder="Your name"]').value;
      if (!name.trim()) { alert('Please enter your name.'); return; }
      const phone = document.querySelector('#reserve input[type="tel"]').value;
      const msg = `Hello, I'd like to reserve a table at Levvel 5!\n\nName: ${name}\nPhone: ${phone}`;
      window.open('https://wa.me/919727955853?text=' + encodeURIComponent(msg), '_blank');
    }
  </script>
</body>
</html>
