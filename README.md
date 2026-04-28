<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Briefly AI — Intelligent Newsletter Automation</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --ink: #0e0e0d;
    --ink-2: #3a3a36;
    --ink-3: #7a7a74;
    --cream: #f9f6ef;
    --cream-2: #f0ece0;
    --cream-3: #e4dece;
    --accent: #1a5c3a;
    --accent-2: #2d8a5a;
    --accent-pale: #e8f4ee;
    --amber: #b85c00;
    --amber-pale: #fef3e2;
    --serif: 'Instrument Serif', Georgia, serif;
    --sans: 'DM Sans', system-ui, sans-serif;
    --r: 10px;
    --r-lg: 18px;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: var(--sans);
    background: var(--cream);
    color: var(--ink);
    font-size: 16px;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 18px 6vw;
    background: rgba(249,246,239,0.88);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--cream-3);
  }
  .nav-logo { display: flex; align-items: center; gap: 10px; text-decoration: none; }
  .nav-logo-mark {
    width: 32px; height: 32px; background: var(--accent);
    border-radius: 8px; display: flex; align-items: center; justify-content: center;
  }
  .nav-logo-mark svg { width: 16px; height: 16px; fill: #fff; }
  .nav-wordmark { font-family: var(--serif); font-size: 18px; color: var(--ink); }
  .nav-links { display: flex; align-items: center; gap: 28px; }
  .nav-links a {
    font-size: 14px; font-weight: 400; color: var(--ink-2);
    text-decoration: none; transition: color .2s;
  }
  .nav-links a:hover { color: var(--accent); }
  .nav-cta {
    background: var(--ink); color: var(--cream) !important;
    padding: 9px 20px; border-radius: 100px;
    font-weight: 500 !important; transition: background .2s !important;
  }
  .nav-cta:hover { background: var(--accent) !important; color: #fff !important; }
  .nav-hamburger { display: none; background: none; border: none; cursor: pointer; padding: 4px; }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 120px 6vw 80px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse 60% 50% at 50% -10%, rgba(26,92,58,0.09) 0%, transparent 70%),
      radial-gradient(ellipse 40% 30% at 80% 80%, rgba(184,92,0,0.06) 0%, transparent 60%);
  }
  .hero-grid {
    position: absolute; inset: 0; z-index: 0;
    background-image:
      linear-gradient(var(--cream-3) 1px, transparent 1px),
      linear-gradient(90deg, var(--cream-3) 1px, transparent 1px);
    background-size: 48px 48px;
    opacity: 0.4;
    mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 30%, transparent 80%);
  }
  .hero-content { position: relative; z-index: 1; max-width: 780px; }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    background: var(--accent-pale); color: var(--accent);
    border: 1px solid rgba(26,92,58,0.18);
    padding: 6px 16px; border-radius: 100px;
    font-size: 13px; font-weight: 500; letter-spacing: 0.02em;
    margin-bottom: 32px;
    animation: fadeUp .6s ease both;
  }
  .hero-eyebrow-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 2s ease infinite; }
  @keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:.3; } }
  h1.hero-title {
    font-family: var(--serif);
    font-size: clamp(44px, 7vw, 78px);
    font-weight: 400;
    line-height: 1.1;
    color: var(--ink);
    margin-bottom: 24px;
    animation: fadeUp .6s .1s ease both;
  }
  h1.hero-title em { font-style: italic; color: var(--accent); }
  .hero-sub {
    font-size: clamp(16px, 2vw, 19px);
    color: var(--ink-2);
    font-weight: 300;
    max-width: 560px;
    margin: 0 auto 40px;
    animation: fadeUp .6s .2s ease both;
  }
  .hero-actions {
    display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: 12px;
    animation: fadeUp .6s .3s ease both;
  }
  .btn-primary {
    background: var(--accent); color: #fff;
    padding: 14px 32px; border-radius: 100px;
    font-family: var(--sans); font-size: 15px; font-weight: 500;
    text-decoration: none; border: none; cursor: pointer;
    transition: background .2s, transform .15s;
    display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-primary:hover { background: #154d30; transform: translateY(-1px); }
  .btn-secondary {
    background: transparent; color: var(--ink);
    padding: 14px 28px; border-radius: 100px;
    font-family: var(--sans); font-size: 15px; font-weight: 400;
    text-decoration: none; border: 1.5px solid var(--cream-3);
    transition: border-color .2s, background .2s;
  }
  .btn-secondary:hover { border-color: var(--ink-3); background: var(--cream-2); }
  .hero-proof {
    margin-top: 60px;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    font-size: 13px; color: var(--ink-3);
    animation: fadeUp .6s .45s ease both;
  }
  .hero-proof-avatars { display: flex; }
  .hero-proof-avatars span {
    width: 28px; height: 28px; border-radius: 50%; border: 2px solid var(--cream);
    display: inline-flex; align-items: center; justify-content: center;
    font-size: 11px; font-weight: 500; margin-left: -8px;
    color: #fff;
  }
  .hero-proof-avatars span:first-child { margin-left: 0; }
  .a1{background:#3a6b4e;} .a2{background:#7a4e3a;} .a3{background:#3a4e7a;} .a4{background:#7a3a6b;}
  .hero-ticker {
    margin-top: 64px; width: 100%; overflow: hidden;
    animation: fadeUp .6s .5s ease both;
  }
  .ticker-track {
    display: flex; gap: 16px; width: max-content;
    animation: ticker 28s linear infinite;
  }
  @keyframes ticker { from { transform: translateX(0); } to { transform: translateX(-50%); } }
  .ticker-item {
    white-space: nowrap; padding: 8px 20px;
    background: var(--cream-2); border: 1px solid var(--cream-3); border-radius: 100px;
    font-size: 13px; color: var(--ink-2);
    display: flex; align-items: center; gap: 8px;
  }
  .ticker-item svg { width: 14px; height: 14px; opacity: .5; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* SECTION SHELL */
  section { padding: 100px 6vw; }
  .section-label {
    font-size: 12px; font-weight: 500; letter-spacing: 0.1em;
    text-transform: uppercase; color: var(--accent);
    margin-bottom: 16px;
  }
  .section-title {
    font-family: var(--serif);
    font-size: clamp(32px, 4.5vw, 52px);
    font-weight: 400; line-height: 1.15;
    color: var(--ink);
    margin-bottom: 20px;
  }
  .section-title em { font-style: italic; color: var(--ink-2); }
  .section-sub {
    font-size: 17px; font-weight: 300; color: var(--ink-2); line-height: 1.7;
    max-width: 560px;
  }

  /* HOW IT WORKS */
  #how { background: #fff; }
  .how-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 2px; margin-top: 60px;
    border: 1px solid var(--cream-3); border-radius: var(--r-lg); overflow: hidden;
  }
  .how-card {
    padding: 36px 28px; background: #fff;
    border-right: 1px solid var(--cream-3);
    transition: background .2s;
    position: relative;
  }
  .how-card:last-child { border-right: none; }
  .how-card:hover { background: var(--accent-pale); }
  .how-num {
    font-family: var(--serif); font-size: 48px; font-weight: 400;
    color: var(--cream-3); line-height: 1; margin-bottom: 20px;
  }
  .how-icon {
    width: 44px; height: 44px; border-radius: var(--r);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 16px;
  }
  .how-icon svg { width: 22px; height: 22px; }
  .ic-green { background: var(--accent-pale); }
  .ic-green svg { color: var(--accent); }
  .ic-amber { background: var(--amber-pale); }
  .ic-amber svg { color: var(--amber); }
  .how-card h3 {
    font-family: var(--serif); font-size: 20px; font-weight: 400;
    color: var(--ink); margin-bottom: 10px;
  }
  .how-card p { font-size: 14px; color: var(--ink-2); line-height: 1.6; }

  /* FEATURES */
  #features { background: var(--cream); }
  .features-header { max-width: 600px; margin-bottom: 64px; }
  .features-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 24px;
  }
  .feat-card {
    background: #fff; border: 1px solid var(--cream-3);
    border-radius: var(--r-lg); padding: 32px;
    transition: transform .2s, box-shadow .2s;
  }
  .feat-card:hover { transform: translateY(-3px); box-shadow: 0 8px 32px rgba(0,0,0,0.06); }
  .feat-card.featured {
    background: var(--ink); color: var(--cream);
    border-color: var(--ink);
  }
  .feat-tag {
    display: inline-block; font-size: 11px; font-weight: 500; letter-spacing: 0.08em;
    text-transform: uppercase; padding: 4px 10px; border-radius: 100px;
    margin-bottom: 20px;
  }
  .tag-green { background: var(--accent-pale); color: var(--accent); }
  .tag-amber { background: var(--amber-pale); color: var(--amber); }
  .tag-dark { background: rgba(255,255,255,0.12); color: rgba(255,255,255,0.7); }
  .feat-card h3 {
    font-family: var(--serif); font-size: 22px; font-weight: 400;
    margin-bottom: 12px; line-height: 1.3;
  }
  .feat-card p { font-size: 14px; line-height: 1.7; color: var(--ink-2); }
  .feat-card.featured p { color: rgba(249,246,239,0.7); }
  .feat-visual {
    margin-top: 24px; padding: 16px;
    background: var(--cream-2); border-radius: var(--r);
    font-size: 13px; color: var(--ink-3);
  }
  .feat-visual-dark {
    margin-top: 24px; padding: 16px;
    background: rgba(255,255,255,0.07); border-radius: var(--r);
    font-size: 13px; color: rgba(249,246,239,0.5);
  }
  .feed-line {
    display: flex; align-items: center; justify-content: space-between;
    padding: 8px 0; border-bottom: 1px solid var(--cream-3);
    font-size: 13px;
  }
  .feed-line:last-child { border-bottom: none; }
  .feed-source { font-weight: 500; color: var(--ink); font-size: 12px; }
  .feed-badge {
    font-size: 10px; padding: 2px 8px; border-radius: 100px; font-weight: 500;
  }
  .badge-hot { background: #fee2e2; color: #991b1b; }
  .badge-new { background: #dcfce7; color: #166534; }
  .badge-trend { background: #fef3c7; color: #92400e; }
  .metric-row {
    display: flex; align-items: center; justify-content: space-between; padding: 8px 0;
    border-bottom: 1px solid rgba(255,255,255,0.08); font-size: 13px;
  }
  .metric-row:last-child { border-bottom: none; }
  .metric-val { font-weight: 500; color: rgba(255,255,255,0.9); }

  /* STATS */
  .stats-band {
    background: var(--accent);
    padding: 60px 6vw;
    display: flex; justify-content: center;
  }
  .stats-inner {
    display: flex; flex-wrap: wrap; gap: 48px;
    justify-content: center; max-width: 900px;
  }
  .stat-item { text-align: center; }
  .stat-num {
    font-family: var(--serif); font-size: 52px; font-weight: 400;
    color: #fff; line-height: 1;
  }
  .stat-label { font-size: 14px; color: rgba(255,255,255,0.65); margin-top: 6px; }

  /* WORKFLOW */
  #workflow { background: #fff; }
  .workflow-container { max-width: 800px; margin: 60px auto 0; }
  .wf-item {
    display: flex; gap: 24px; padding: 32px 0;
    border-bottom: 1px solid var(--cream-2);
    position: relative;
  }
  .wf-item:last-child { border-bottom: none; }
  .wf-line {
    position: absolute; left: 19px; top: 60px; bottom: -32px; width: 1px;
    background: linear-gradient(var(--accent-pale), transparent);
  }
  .wf-item:last-child .wf-line { display: none; }
  .wf-dot {
    flex-shrink: 0; width: 40px; height: 40px; border-radius: 50%;
    background: var(--accent-pale); border: 2px solid var(--accent);
    display: flex; align-items: center; justify-content: center;
    font-family: var(--serif); font-size: 16px; color: var(--accent); font-weight: 400;
  }
  .wf-body h3 { font-family: var(--serif); font-size: 20px; font-weight: 400; margin-bottom: 8px; }
  .wf-body p { font-size: 14px; color: var(--ink-2); line-height: 1.65; }
  .wf-chip {
    display: inline-flex; align-items: center; gap: 6px;
    margin-top: 12px; padding: 5px 12px; border-radius: 100px;
    font-size: 12px; font-weight: 500; background: var(--cream-2); color: var(--ink-2);
  }

  /* TESTIMONIAL */
  .testimonial-band { background: var(--cream-2); padding: 80px 6vw; text-align: center; }
  .testimonial-band blockquote {
    font-family: var(--serif); font-style: italic;
    font-size: clamp(20px, 3vw, 32px); color: var(--ink); max-width: 740px;
    margin: 0 auto 28px; line-height: 1.5;
  }
  .testimonial-author { font-size: 14px; color: var(--ink-3); }
  .testimonial-author strong { color: var(--ink); font-weight: 500; }

  /* CONTACT */
  #contact { background: var(--cream); }
  .contact-wrap {
    display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: start;
    max-width: 1100px; margin: 0 auto;
  }
  .contact-left .section-sub { margin-bottom: 36px; }
  .contact-pill {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 10px 18px; border-radius: 100px;
    border: 1px solid var(--cream-3); font-size: 13px; color: var(--ink-2);
    margin-bottom: 12px; background: #fff;
  }
  .contact-pill svg { width: 16px; height: 16px; color: var(--accent); }
  .contact-form {
    background: #fff; border: 1px solid var(--cream-3);
    border-radius: var(--r-lg); padding: 40px;
  }
  .form-group { margin-bottom: 20px; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  label {
    display: block; font-size: 13px; font-weight: 500; color: var(--ink);
    margin-bottom: 6px;
  }
  input, select, textarea {
    width: 100%; padding: 11px 14px;
    border: 1.5px solid var(--cream-3); border-radius: var(--r);
    font-family: var(--sans); font-size: 14px; color: var(--ink);
    background: var(--cream); outline: none;
    transition: border-color .2s;
  }
  input:focus, select:focus, textarea:focus { border-color: var(--accent); }
  textarea { resize: vertical; min-height: 100px; }
  select { cursor: pointer; }
  .form-submit {
    width: 100%; padding: 14px; border: none; border-radius: 100px;
    background: var(--accent); color: #fff;
    font-family: var(--sans); font-size: 15px; font-weight: 500;
    cursor: pointer; transition: background .2s;
    margin-top: 8px;
  }
  .form-submit:hover { background: #154d30; }
  .form-note { font-size: 12px; color: var(--ink-3); text-align: center; margin-top: 12px; }

  /* FOOTER */
  footer {
    background: var(--ink); color: var(--cream);
    padding: 60px 6vw 36px;
  }
  .footer-top {
    display: flex; justify-content: space-between; flex-wrap: wrap;
    gap: 48px; padding-bottom: 48px;
    border-bottom: 1px solid rgba(255,255,255,0.1);
  }
  .footer-brand { max-width: 300px; }
  .footer-logo {
    display: flex; align-items: center; gap: 10px;
    font-family: var(--serif); font-size: 20px; color: var(--cream);
    text-decoration: none; margin-bottom: 14px;
  }
  .footer-logo-mark {
    width: 30px; height: 30px; background: var(--accent);
    border-radius: 7px; display: flex; align-items: center; justify-content: center;
  }
  .footer-logo-mark svg { width: 14px; height: 14px; fill: #fff; }
  .footer-tagline { font-size: 13px; color: rgba(249,246,239,0.5); line-height: 1.6; }
  .footer-col h4 {
    font-size: 13px; font-weight: 500; color: rgba(249,246,239,0.5);
    letter-spacing: 0.06em; text-transform: uppercase; margin-bottom: 16px;
  }
  .footer-col a {
    display: block; font-size: 14px; color: rgba(249,246,239,0.75);
    text-decoration: none; margin-bottom: 10px; transition: color .2s;
  }
  .footer-col a:hover { color: var(--cream); }
  .footer-bottom {
    display: flex; justify-content: space-between; flex-wrap: wrap;
    gap: 12px; padding-top: 28px;
    font-size: 12px; color: rgba(249,246,239,0.35);
  }

  /* MOBILE */
  @media (max-width: 768px) {
    .nav-links { display: none; }
    .nav-hamburger { display: block; }
    .how-card { border-right: none; border-bottom: 1px solid var(--cream-3); }
    .how-card:last-child { border-bottom: none; }
    .contact-wrap { grid-template-columns: 1fr; gap: 40px; }
    .form-row { grid-template-columns: 1fr; }
    .footer-top { flex-direction: column; }
    .stats-inner { gap: 32px; }
    section { padding: 70px 5vw; }
    .hero { padding: 100px 5vw 60px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">
    <div class="nav-logo-mark">
      <svg viewBox="0 0 24 24"><path d="M4 4h16v2H4V4zm0 5h12v2H4V9zm0 5h14v2H4v-2zm0 5h10v2H4v-2z"/></svg>
    </div>
    <span class="nav-wordmark">Briefly AI</span>
  </a>
  <div class="nav-links">
    <a href="#how">How it works</a>
    <a href="#features">Features</a>
    <a href="#workflow">Workflow</a>
    <a href="#contact" class="nav-cta">Get started</a>
  </div>
  <button class="nav-hamburger" onclick="this.closest('nav').querySelector('.nav-links').style.display='flex'" aria-label="Open menu">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
  </button>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">
      <span class="hero-eyebrow-dot"></span>
      AI-powered newsletter automation
    </div>
    <h1 class="hero-title">
      Your newsletter,<br><em>written by morning</em>
    </h1>
    <p class="hero-sub">Briefly AI monitors your RSS feeds, surfaces the top 5 trending stories with GPT-4, and delivers a polished newsletter draft — before your first coffee.</p>
    <div class="hero-actions">
      <a href="#contact" class="btn-primary">
        Start for free
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
      <a href="#how" class="btn-secondary">See how it works</a>
    </div>
    <div class="hero-proof">
      <div class="hero-proof-avatars">
        <span class="a1">JL</span><span class="a2">AR</span><span class="a3">SK</span><span class="a4">MP</span>
      </div>
      <span>Trusted by 1,200+ newsletter creators</span>
    </div>
  </div>
  <div class="hero-ticker">
    <div class="ticker-track" id="ticker"></div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section id="how">
  <p class="section-label">The process</p>
  <h2 class="section-title">From feeds to inbox <em>in minutes</em></h2>
  <p class="section-sub">Four automated steps turn raw RSS noise into a publication-ready newsletter your readers will actually open.</p>
  <div class="how-grid">
    <div class="how-card">
      <div class="how-num">01</div>
      <div class="how-icon ic-green">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 11a9 9 0 0 1 9 9M4 4a16 16 0 0 1 16 16"/><circle cx="5" cy="19" r="1" fill="currentColor"/></svg>
      </div>
      <h3>RSS trend monitor</h3>
      <p>Connect any RSS feed. Briefly continuously scans sources, scores stories by engagement velocity and novelty in real time.</p>
    </div>
    <div class="how-card">
      <div class="how-num">02</div>
      <div class="how-icon ic-green">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
      </div>
      <h3>GPT-4 story selection</h3>
      <p>The top 5 stories are curated by GPT-4, which weighs relevance to your niche, reader history, and editorial tone.</p>
    </div>
    <div class="how-card">
      <div class="how-num">03</div>
      <div class="how-icon ic-amber">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 20h9M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4 12.5-12.5z"/></svg>
      </div>
      <h3>Newsletter draft</h3>
      <p>A complete outline with subject line, intro, body, and CTA is drafted in your voice — ready to edit or send as-is.</p>
    </div>
    <div class="how-card">
      <div class="how-num">04</div>
      <div class="how-icon ic-amber">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
      </div>
      <h3>Optimize & grow</h3>
      <p>Real-time analytics feed back into the engine. A/B tests auto-launch when open rates dip. Growth compounds.</p>
    </div>
  </div>
</section>

<!-- FEATURES -->
<section id="features">
  <div class="features-header">
    <p class="section-label">Features</p>
    <h2 class="section-title">Everything a serious newsletter needs</h2>
    <p class="section-sub">Automation that handles the repetitive, analysis that drives decisions, and monetization that scales with you.</p>
  </div>
  <div class="features-grid">
    <!-- Card 1 -->
    <div class="feat-card">
      <span class="feat-tag tag-green">Content</span>
      <h3>Live RSS trend scoring</h3>
      <p>Monitor unlimited feeds. Stories are ranked by novelty, share velocity, and reader preference signals — you always see what matters most.</p>
      <div class="feat-visual">
        <div class="feed-line"><span class="feed-source">TechCrunch</span><span>AI funding round surges in Q1<br><span style="color:#888;font-size:11px">2 min ago · 4.2k shares</span></span><span class="feed-badge badge-hot">Hot</span></div>
        <div class="feed-line"><span class="feed-source">The Verge</span><span>OpenAI releases new model<br><span style="color:#888;font-size:11px">14 min ago · 1.8k shares</span></span><span class="feed-badge badge-trend">Trend</span></div>
        <div class="feed-line"><span class="feed-source">Wired</span><span>Newsletter economy 2025<br><span style="color:#888;font-size:11px">1 hr ago · 940 shares</span></span><span class="feed-badge badge-new">New</span></div>
      </div>
    </div>
    <!-- Card 2 -->
    <div class="feat-card">
      <span class="feat-tag tag-green">Onboarding</span>
      <h3>5-day welcome sequence</h3>
      <p>New subscribers receive a personalized drip sequence over 5 days. Content adapts to their reading behaviour as data accumulates.</p>
      <div class="feat-visual">
        <div style="font-size:12px;color:#888;margin-bottom:8px">Day sequence progress</div>
        <div style="display:flex;gap:4px;margin-bottom:12px">
          <div style="flex:1;height:6px;border-radius:3px;background:var(--accent)"></div>
          <div style="flex:1;height:6px;border-radius:3px;background:var(--accent)"></div>
          <div style="flex:1;height:6px;border-radius:3px;background:var(--accent)"></div>
          <div style="flex:1;height:6px;border-radius:3px;background:var(--cream-3)"></div>
          <div style="flex:1;height:6px;border-radius:3px;background:var(--cream-3)"></div>
        </div>
        <div style="font-size:12px;color:var(--ink-2)">Day 3 of 5 · 68% open rate</div>
      </div>
    </div>
    <!-- Card 3 — featured -->
    <div class="feat-card featured">
      <span class="feat-tag tag-dark">Optimization</span>
      <h3>Auto A/B subject line testing</h3>
      <p>When open rates fall below 30%, Briefly automatically generates and tests two subject line variants across a 20% audience split — no action needed.</p>
      <div class="feat-visual-dark">
        <div class="metric-row"><span>Variant A open rate</span><span class="metric-val">28.4% →</span></div>
        <div class="metric-row"><span>Variant B open rate</span><span class="metric-val" style="color:#6ee7b7">41.2% ↑</span></div>
        <div class="metric-row"><span>Winner selected</span><span class="metric-val">auto</span></div>
      </div>
    </div>
    <!-- Card 4 -->
    <div class="feat-card">
      <span class="feat-tag tag-amber">Monetization</span>
      <h3>Sponsor slot outreach</h3>
      <p>Whenever a sponsor slot opens, Briefly drafts a pitch email to your pre-loaded brand list, personalised by niche relevance and past performance.</p>
      <div class="feat-visual">
        <div style="font-size:12px;color:#888;margin-bottom:8px">Outreach drafted for</div>
        <div style="display:flex;flex-wrap:wrap;gap:6px">
          <span style="background:var(--amber-pale);color:var(--amber);font-size:11px;padding:3px 10px;border-radius:100px;">Notion</span>
          <span style="background:var(--amber-pale);color:var(--amber);font-size:11px;padding:3px 10px;border-radius:100px;">Linear</span>
          <span style="background:var(--amber-pale);color:var(--amber);font-size:11px;padding:3px 10px;border-radius:100px;">Beehiiv</span>
          <span style="background:var(--amber-pale);color:var(--amber);font-size:11px;padding:3px 10px;border-radius:100px;">+4 more</span>
        </div>
      </div>
    </div>
    <!-- Card 5 -->
    <div class="feat-card">
      <span class="feat-tag tag-amber">Analytics</span>
      <h3>Monthly strategy report</h3>
      <p>Every month, a full editorial strategy report lands in your inbox: subscriber growth, engagement by topic, best-performing sends, and AI-backed recommendations.</p>
      <div class="feat-visual">
        <div style="display:flex;align-items:flex-end;gap:4px;height:52px">
          <div style="flex:1;background:var(--accent-pale);border-radius:3px;height:40%;"></div>
          <div style="flex:1;background:var(--accent-pale);border-radius:3px;height:60%;"></div>
          <div style="flex:1;background:var(--accent);border-radius:3px;height:75%;"></div>
          <div style="flex:1;background:var(--accent);border-radius:3px;height:55%;"></div>
          <div style="flex:1;background:var(--accent);border-radius:3px;height:90%;"></div>
          <div style="flex:1;background:var(--accent-pale);border-radius:3px;height:68%;"></div>
        </div>
        <div style="font-size:12px;color:var(--ink-3);margin-top:8px">Subscriber growth — last 6 months</div>
      </div>
    </div>
  </div>
</section>

<!-- STATS -->
<div class="stats-band">
  <div class="stats-inner">
    <div class="stat-item"><div class="stat-num">3.2M</div><div class="stat-label">Emails delivered monthly</div></div>
    <div class="stat-item"><div class="stat-num">44%</div><div class="stat-label">Average open rate</div></div>
    <div class="stat-item"><div class="stat-num">1,200+</div><div class="stat-label">Active newsletter brands</div></div>
    <div class="stat-item"><div class="stat-num">8 min</div><div class="stat-label">Avg. draft-to-ready time</div></div>
  </div>
</div>

<!-- WORKFLOW -->
<section id="workflow">
  <p class="section-label">Automation flow</p>
  <h2 class="section-title">Set it once. <em>It runs itself.</em></h2>
  <p class="section-sub">Briefly orchestrates your full newsletter operation from content to revenue — so you can focus on big ideas.</p>
  <div class="workflow-container">
    <div class="wf-item">
      <div class="wf-dot">1</div>
      <div class="wf-line"></div>
      <div class="wf-body">
        <h3>RSS feeds are monitored 24/7</h3>
        <p>Connect your sources once. Briefly watches for trending content, scoring every story by engagement velocity and relevance to your niche in real time.</p>
        <span class="wf-chip">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 16 14"/></svg>
          Continuous · no cron needed
        </span>
      </div>
    </div>
    <div class="wf-item">
      <div class="wf-dot">2</div>
      <div class="wf-line"></div>
      <div class="wf-body">
        <h3>GPT-4 picks the top 5 stories</h3>
        <p>Filtered by your editorial brief, your readers' past behaviour, and current trend data — the model surfaces the five stories most likely to resonate.</p>
        <span class="wf-chip">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3M12 17h.01"/></svg>
          GPT-4 · your editorial tone
        </span>
      </div>
    </div>
    <div class="wf-item">
      <div class="wf-dot">3</div>
      <div class="wf-line"></div>
      <div class="wf-body">
        <h3>Full newsletter draft is generated</h3>
        <p>A complete send — subject line, preview text, intro, story summaries, commentary, and CTA — is ready in your dashboard. Edit or schedule with one click.</p>
        <span class="wf-chip">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 20h9M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4 12.5-12.5z"/></svg>
          Ready in ~8 minutes
        </span>
      </div>
    </div>
    <div class="wf-item">
      <div class="wf-dot">4</div>
      <div class="wf-line"></div>
      <div class="wf-body">
        <h3>Performance is tracked & optimised</h3>
        <p>Opens, clicks, unsubscribes, and revenue are monitored. If open rates slip, A/B testing fires automatically. Sponsor slots trigger targeted brand outreach.</p>
        <span class="wf-chip">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
          Fully autonomous loop
        </span>
      </div>
    </div>
    <div class="wf-item">
      <div class="wf-dot">5</div>
      <div class="wf-body">
        <h3>Monthly report delivered to you</h3>
        <p>A plain-language editorial strategy report lands in your inbox every month — growth data, top-performing formats, and AI-recommended pivots for the next 30 days.</p>
        <span class="wf-chip">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
          Monthly · actionable insights
        </span>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIAL -->
<div class="testimonial-band">
  <blockquote>"Briefly cut my newsletter prep from four hours to twenty minutes. The drafts are genuinely good — I mostly just change the sign-off."</blockquote>
  <p class="testimonial-author"><strong>Ariana Reyes</strong> · Founder, The Signal Brief · 18,000 subscribers</p>
</div>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-wrap">
    <div class="contact-left">
      <p class="section-label">Get in touch</p>
      <h2 class="section-title">Ready to <em>automate</em> your editorial workflow?</h2>
      <p class="section-sub">Whether you're a solo creator or a media brand, we'll set up your feeds, tone profile, and first draft pipeline together.</p>
      <div style="margin-top: 32px; display: flex; flex-direction: column; gap: 10px;">
        <div class="contact-pill">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          hello@briefly.ai
        </div>
        <div class="contact-pill">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
          Response within 4 business hours
        </div>
        <div class="contact-pill">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
          Free 14-day trial · no card required
        </div>
      </div>
    </div>
    <div class="contact-form">
      <div class="form-row">
        <div class="form-group">
          <label for="fname">First name</label>
          <input type="text" id="fname" placeholder="Alex">
        </div>
        <div class="form-group">
          <label for="lname">Last name</label>
          <input type="text" id="lname" placeholder="Johnson">
        </div>
      </div>
      <div class="form-group">
        <label for="email">Work email</label>
        <input type="email" id="email" placeholder="alex@yournewsletter.com">
      </div>
      <div class="form-group">
        <label for="size">Newsletter size</label>
        <select id="size">
          <option value="">Select subscriber count</option>
          <option>Just starting out (&lt;500)</option>
          <option>Growing (500 – 5,000)</option>
          <option>Established (5,000 – 50,000)</option>
          <option>Large (50,000+)</option>
        </select>
      </div>
      <div class="form-group">
        <label for="niche">Your newsletter niche</label>
        <input type="text" id="niche" placeholder="e.g. AI & tech, finance, health...">
      </div>
      <div class="form-group">
        <label for="message">Anything else?</label>
        <textarea id="message" placeholder="Tell us about your current workflow or what you'd like to automate..."></textarea>
      </div>
      <button class="form-submit" onclick="handleSubmit(this)">Start my free trial →</button>
      <p class="form-note">No credit card. Cancel anytime. GDPR compliant.</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <a href="#" class="footer-logo">
        <div class="footer-logo-mark">
          <svg viewBox="0 0 24 24"><path d="M4 4h16v2H4V4zm0 5h12v2H4V9zm0 5h14v2H4v-2zm0 5h10v2H4v-2z"/></svg>
        </div>
        Briefly AI
      </a>
      <p class="footer-tagline">Intelligent newsletter automation for creators who want to spend more time thinking and less time writing.</p>
    </div>
    <div class="footer-col">
      <h4>Product</h4>
      <a href="#how">How it works</a>
      <a href="#features">Features</a>
      <a href="#workflow">Workflow</a>
      <a href="#contact">Pricing</a>
    </div>
    <div class="footer-col">
      <h4>Company</h4>
      <a href="#">About</a>
      <a href="#">Blog</a>
      <a href="#">Careers</a>
      <a href="#contact">Contact</a>
    </div>
    <div class="footer-col">
      <h4>Legal</h4>
      <a href="#">Privacy policy</a>
      <a href="#">Terms of service</a>
      <a href="#">GDPR</a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2025 Briefly AI. All rights reserved.</span>
    <span>Built for newsletter creators worldwide</span>
  </div>
</footer>

<script>
  // Ticker
  const items = [
    'RSS feeds monitored 24/7',
    'GPT-4 story curation',
    'Auto A/B subject line tests',
    '5-day welcome sequences',
    'Sponsor slot outreach',
    'Monthly strategy reports',
    'Open rate optimisation',
    'One-click scheduling',
  ];
  const track = document.getElementById('ticker');
  const doubled = [...items, ...items];
  doubled.forEach(t => {
    const el = document.createElement('div');
    el.className = 'ticker-item';
    el.innerHTML = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="20 6 9 17 4 12"/></svg>${t}`;
    track.appendChild(el);
  });

  // Form submit
  async function handleSubmit(btn) {
  const fname = document.getElementById("fname").value;
  const lname = document.getElementById("lname").value;
  const email = document.getElementById("email").value;
  const size = document.getElementById("size").value;
  const niche = document.getElementById("niche").value;
  const message = document.getElementById("message").value;

  await fetch("https://ai.mnu.kz/webhook-test/newsletter-signup", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      firstName: fname,
      lastName: lname,
      email: email,
      size: size,
      niche: niche,
      message: message
    })
  });

  btn.textContent = "✓ Submitted!";
  btn.style.background = "#154d30";
  btn.disabled = true;
}

  // Intersection observer for subtle entrance
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.style.opacity = '1';
        e.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.feat-card, .how-card, .wf-item').forEach(el => {
    el.style.cssText += 'opacity:0;transform:translateY(16px);transition:opacity .5s ease,transform .5s ease';
    observer.observe(el);
  });
</script>
</body>
</html>
