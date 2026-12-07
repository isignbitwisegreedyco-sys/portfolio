<!doctype html>
<html lang="en" data-theme="light">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#142522">
  <meta name="description" content="Ankush Kushwaha — SDE & Front-End Developer (React.js, TypeScript, JS ES6+, C/C++). Portfolio, architecture, categorized skills, certifications, resume, and recruiter feedback.">
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%23142522'/%3E%3Cpath d='M32 12L50 22V42L32 52L14 42V22Z' fill='none' stroke='%23d6f36a' stroke-width='3'/%3E%3Ccircle cx='32' cy='32' r='6' fill='%23d6f36a'/%3E%3C/svg%3E">
  <title>Ankush Kushwaha — SDE &amp; Front-End Developer</title>
  <style>
    :root {
      --ink: #142522;
      --muted: #586c66;
      --paper: #f7f8f5;
      --surface: #ffffff;
      --surface-alt: #eef3ee;
      --about-bg: linear-gradient(145deg, #edf5f0 0%, #f7faf4 100%);
      --about-border: #cde0d5;
      --line: #dde4df;
      --green: #176b58;
      --lime: #d6f36a;
      --soft: #eaf1ec;
      --nav-bg: rgba(247, 248, 245, 0.88);
      --card-shadow: 0 10px 28px rgba(20, 37, 34, 0.05);
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --max: 1120px;
    }
    [data-theme="dark"] {
      --ink: #ecf4f1;
      --muted: #9eb3ac;
      --paper: #0b1412;
      --surface: #12201d;
      --surface-alt: #182b27;
      --about-bg: linear-gradient(145deg, #132521 0%, #0f1c19 100%);
      --about-border: #27443d;
      --line: #233833;
      --green: #2cc498;
      --lime: #d6f36a;
      --soft: #1a2e29;
      --nav-bg: rgba(11, 20, 18, 0.88);
      --card-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 132px; }
    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font: 16px/1.65 Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      transition: background 0.25s ease, color 0.25s ease;
    }
    .scroll-progress {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 6px;
      background: rgba(23, 107, 88, 0.14);
      z-index: 100;
      pointer-events: none;
    }
    .scroll-progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #176b58 0%, #22c55e 52%, #d6f36a 100%);
      box-shadow: 0 2px 14px rgba(23, 107, 88, 0.55), 0 0 10px rgba(214, 243, 106, 0.6);
      border-radius: 0 6px 6px 0;
      transition: width 0.06s linear;
    }
    .wrap { width: min(var(--max), calc(100% - 48px)); margin: auto; }
    .topbar {
      height: 72px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--line);
    }
    .brand {
      display: flex;
      gap: 11px;
      align-items: center;
      font-weight: 750;
      letter-spacing: -0.03em;
      color: var(--ink);
      text-decoration: none;
    }
    .monogram {
      display: grid;
      place-items: center;
      width: 36px;
      height: 36px;
      border-radius: 11px;
      background: #142522;
      color: var(--lime);
      font-family: var(--mono);
      font-size: 13px;
      font-weight: 700;
    }
    .top-actions { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; }
    .nav-cta, .button, .theme-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      border-radius: 999px;
      padding: 9px 16px;
      font-size: 13.5px;
      font-weight: 650;
      cursor: pointer;
      border: 0;
      text-decoration: none;
      transition: transform 0.16s ease, background 0.2s ease, border-color 0.2s ease;
    }
    .nav-cta:hover, .button:hover, .theme-btn:hover { transform: translateY(-1px); }
    .button.primary, .nav-cta.primary { background: var(--ink); color: var(--paper); }
    .button.secondary, .nav-cta.secondary, .theme-btn {
      border: 1px solid var(--line);
      background: var(--surface);
      color: var(--ink);
    }
    .button.accent {
      background: var(--green);
      color: #fff;
    }
    [data-theme="dark"] .button.accent { color: #091411; }
    .catbar-wrap {
      position: sticky;
      top: 6px;
      z-index: 50;
      background: var(--nav-bg);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--line);
    }
    .catbar {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 10px 0;
      overflow-x: auto;
      scrollbar-width: none;
    }
    .catbar::-webkit-scrollbar { display: none; }
    .cat-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 650;
      color: var(--muted);
      background: var(--surface);
      border: 1px solid var(--line);
      text-decoration: none;
      white-space: nowrap;
      transition: all 0.16s ease;
    }
    .cat-pill:hover { color: var(--ink); border-color: var(--green); }
    .cat-pill .ptr {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: transparent;
      transition: background 0.18s ease;
    }
    .cat-pill.is-active {
      background: var(--ink);
      color: var(--paper);
      border-color: var(--ink);
    }
    .cat-pill.is-active .ptr {
      background: var(--lime);
      box-shadow: 0 0 0 3px rgba(214, 243, 106, 0.28);
    }
    .hero {
      padding: 58px 0 54px;
      display: grid;
      grid-template-columns: 1.22fr 0.78fr;
      gap: 44px;
      align-items: center;
    }
    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      text-transform: uppercase;
      font-size: 12px;
      letter-spacing: 0.14em;
      color: var(--green);
      font-weight: 750;
      font-family: var(--mono);
    }
    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 0 5px rgba(34, 197, 94, 0.18);
    }
    .hero h1 {
      font-size: clamp(38px, 5.4vw, 62px);
      letter-spacing: -0.055em;
      line-height: 1.04;
      margin: 16px 0 14px;
    }
    .hero h1 span { color: var(--green); }
    .lead { font-size: 17px; line-height: 1.65; color: var(--muted); max-width: 600px; margin: 0; }
    .hero-points { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 18px; }
    .logo-chip {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 12.5px;
      font-weight: 650;
      color: var(--ink);
    }
    .logo-chip svg { width: 15px; height: 15px; flex-shrink: 0; }
    .actions { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 24px; }
    .intro-card {
      background: #142522;
      color: #fff;
      border-radius: 24px;
      padding: 26px;
      position: relative;
      overflow: hidden;
      min-height: 295px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border: 1px solid rgba(214, 243, 106, 0.22);
      box-shadow: var(--card-shadow);
    }
    .term-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-family: var(--mono);
      font-size: 12px;
      color: #9fb3aa;
    }
    .term-dots { display: flex; gap: 6px; }
    .term-dots span { width: 9px; height: 9px; border-radius: 50%; }
    .term-dots span:nth-child(1) { background: #ff6b6b; }
    .term-dots span:nth-child(2) { background: #ffd166; }
    .term-dots span:nth-child(3) { background: #79a634; }
    .intro-quote {
      font-family: var(--mono);
      font-size: 13.5px;
      line-height: 1.7;
      color: #e6f0ec;
      margin: 18px 0;
    }
    .kw { color: #7cd4b8; }
    .str { color: var(--lime); }
    .cmt { color: #819990; }
    .mini-meta {
      display: flex;
      justify-content: space-between;
      border-top: 1px solid rgba(255, 255, 255, 0.14);
      padding-top: 14px;
      font-size: 12.5px;
      color: #b3c2ba;
      font-family: var(--mono);
    }
    .section { padding: 54px 0; border-top: 1px solid var(--line); }
    .section-heading {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 24px;
      margin-bottom: 24px;
    }
    .kicker {
      font-size: 12px;
      color: var(--green);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-weight: 750;
      font-family: var(--mono);
    }
    .section h2 {
      font-size: clamp(26px, 3.6vw, 38px);
      letter-spacing: -0.04em;
      line-height: 1.12;
      margin: 8px 0 0;
    }
    .section-note { color: var(--muted); font-size: 14px; max-width: 400px; margin: 0; }
    .about-grid { display: grid; grid-template-columns: 1.25fr 0.75fr; gap: 20px; }
    .panel {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 24px;
      box-shadow: var(--card-shadow);
    }
    .about-panel {
      background: var(--about-bg);
      border: 1px solid var(--about-border);
    }
    .panel-head { display: flex; align-items: center; gap: 11px; margin-bottom: 14px; }
    .panel-icon {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--soft);
      color: var(--green);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }
    .panel-icon svg { width: 18px; height: 18px; }
    .panel h3 { margin: 0; font-size: 18.5px; letter-spacing: -0.025em; }
    .about-block { margin-bottom: 14px; }
    .about-block:last-child { margin-bottom: 0; }
    .about-label {
      display: inline-block;
      font-family: var(--mono);
      font-size: 11.5px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--green);
      font-weight: 700;
      margin-bottom: 4px;
    }
    .about-text { color: var(--ink); font-size: 14.8px; margin: 0; opacity: 0.92; }
    .highlight-strip { display: flex; flex-wrap: wrap; gap: 7px; margin: 14px 0 4px; }
    .hi-pill {
      padding: 5px 11px;
      border-radius: 999px;
      font-size: 12.2px;
      font-weight: 700;
      background: var(--ink);
      color: var(--lime);
    }
    .role-list { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
    .role-list li {
      background: var(--surface-alt);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 11px 14px;
      font-size: 13.5px;
      color: var(--muted);
    }
    .role-list strong { display: block; color: var(--ink); margin-bottom: 2px; }
    .resume-actions { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px; }
    .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .project {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: var(--card-shadow);
    }
    .project-top { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; }
    .project-logo {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: #142522;
      color: var(--lime);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }
    .project-logo svg { width: 22px; height: 22px; }
    .project-num { font-family: var(--mono); font-size: 11.5px; color: var(--muted); letter-spacing: 0.08em; }
    .project h3 { margin: 2px 0 8px; font-size: 18px; letter-spacing: -0.025em; }
    .project p { margin: 0 0 12px; font-size: 14.2px; color: var(--muted); }
    .logic-box {
      background: var(--surface-alt);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 11px 13px;
      font-size: 13.2px;
      color: var(--ink);
      margin-bottom: 14px;
    }
    .logic-box strong { color: var(--green); }
    .skills { display: flex; flex-wrap: wrap; gap: 7px; }
    .skill {
      padding: 5px 10px;
      border-radius: 999px;
      background: var(--soft);
      color: var(--ink);
      font-size: 12px;
      font-weight: 600;
    }
    .project-links { display: flex; gap: 14px; margin-top: 14px; padding-top: 12px; border-top: 1px solid var(--line); }
    .project-links a { font-size: 13.5px; font-weight: 700; color: var(--green); text-decoration: none; }
    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
    .timeline { display: grid; gap: 14px; }
    .item {
      background: var(--surface-alt);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 15px 17px;
    }
    .item h4 { margin: 0 0 3px; font-size: 16px; }
    .sub { font-weight: 650; color: var(--green); font-size: 13.5px; }
    .date { font-family: var(--mono); font-size: 12px; color: var(--muted); margin: 3px 0 8px; }
    .item p { margin: 0; font-size: 13.8px; color: var(--muted); }
    .credential-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; }
    .credential {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 16px 18px;
      display: flex;
      gap: 14px;
      align-items: flex-start;
    }
    .cred-badge {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: #142522;
      color: var(--lime);
      font-family: var(--mono);
      font-size: 12px;
      font-weight: 700;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }
    .credential h4 { margin: 0 0 3px; font-size: 15px; }
    .issuer { font-size: 13px; color: var(--muted); margin-bottom: 4px; }
    .cskills { font-size: 12.5px; color: var(--green); }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    .field { display: flex; flex-direction: column; gap: 6px; margin-bottom: 12px; }
    .field label { font-size: 13px; font-weight: 650; }
    .field input, .field select, .field textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: var(--surface-alt);
      color: var(--ink);
      font: inherit;
    }
    .field textarea { min-height: 96px; resize: vertical; }
    .form-actions { display: flex; gap: 10px; flex-wrap: wrap; }
    .status-msg { display: none; margin-top: 10px; font-size: 13.5px; color: var(--green); font-weight: 650; }
    .contact {
      background: #142522;
      color: #fff;
      border-radius: 22px;
      padding: 32px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
      flex-wrap: wrap;
    }
    .contact h2 { margin: 8px 0; font-size: clamp(24px, 3vw, 34px); }
    .contact p { margin: 0; color: #c7d5ce; }
    .contact-actions { display: flex; gap: 10px; flex-wrap: wrap; }
    .button.ghost { background: rgba(255, 255, 255, 0.12); color: #fff; border: 1px solid rgba(255, 255, 255, 0.22); }
    footer { padding: 26px 0 40px; text-align: center; color: var(--muted); font-size: 13px; }
    @media (max-width: 900px) {
      .hero, .about-grid, .grid, .two-col, .credential-grid, .form-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="scroll-progress" aria-hidden="true">
    <div class="scroll-progress-bar" id="scroll-progress-bar"></div>
  </div>

  <header>
    <div class="wrap topbar">
      <a class="brand" href="#top">
        <span class="monogram">&lt;AK/&gt;</span>
        <span>Ankush Kushwaha</span>
      </a>
      <div class="top-actions">
        <button class="theme-btn" id="theme-toggle" type="button" aria-label="Toggle dark and light theme">
          <span id="theme-icon">🌙</span>
          <span id="theme-label">Dark</span>
        </button>
        <a class="nav-cta secondary" href="./Ankush_Kushwaha_Resume.pdf" download="Ankush_Kushwaha_Resume.pdf">Download Resume ↓</a>
        <a class="nav-cta secondary" href="https://github.com/isignbitwisegreedyco-sys" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="nav-cta primary" href="https://www.linkedin.com/in/ankushkushwaha-binarylab/" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>
      </div>
    </div>
  </header>

  <div class="catbar-wrap">
    <nav class="wrap catbar" aria-label="Portfolio sections">
      <a class="cat-pill is-active" href="#top" data-section="top"><span class="ptr"></span>Overview</a>
      <a class="cat-pill" href="#about" data-section="about"><span class="ptr"></span>About &amp; Roles</a>
      <a class="cat-pill" href="#projects" data-section="projects"><span class="ptr"></span>Projects</a>
      <a class="cat-pill" href="#skills" data-section="skills"><span class="ptr"></span>Skills</a>
      <a class="cat-pill" href="#experience" data-section="experience"><span class="ptr"></span>Experience &amp; Edu</a>
      <a class="cat-pill" href="#certifications" data-section="certifications"><span class="ptr"></span>Certifications</a>
      <a class="cat-pill" href="#feedback" data-section="feedback"><span class="ptr"></span>Recruiter Feedback</a>
    </nav>
  </div>

  <main>
    <section class="wrap hero" id="top">
      <div>
        <div class="eyebrow"><span class="dot"></span> SDE &bull; REACT.JS &bull; FRONT-END DEVELOPER</div>
        <h1>Hi, I'm Ankush<span>.</span><br>I build for the web.</h1>
        <p class="lead">
          MCA developer in Noida crafting responsive, deterministic web applications with React.js, TypeScript, JavaScript (ES6+), HTML5, CSS3, and C/C++.
        </p>
        <div class="hero-points">
          <span class="logo-chip">React.js</span>
          <span class="logo-chip">TypeScript</span>
          <span class="logo-chip">JavaScript (ES6+)</span>
          <span class="logo-chip">HTML5 &amp; CSS3</span>
          <span class="logo-chip">C / C++</span>
        </div>
        <div class="actions">
          <a class="button primary" href="#projects">Explore my work ↓</a>
          <a class="button secondary" href="./Ankush_Kushwaha_Resume.pdf" target="_blank" rel="noopener noreferrer">Resume ↗</a>
          <a class="button accent" href="./Ankush_Kushwaha_Resume.pdf" download="Ankush_Kushwaha_Resume.pdf">Download Resume ↓</a>
          <a class="button secondary" href="#feedback">Leave Feedback</a>
        </div>
      </div>

      <aside class="intro-card" aria-label="Developer configuration snippet">
        <div class="term-head">
          <div class="term-dots"><span></span><span></span><span></span></div>
          <span>ankush.config.ts</span>
        </div>
        <pre class="intro-quote"><span class="kw">const</span> developer = {
  role: <span class="str">"SDE &amp; Front-End"</span>,
  stack: [<span class="str">"React"</span>, <span class="str">"TS"</span>, <span class="str">"C++"</span>],
  focus: <span class="str">"Zero-latency UI"</span>,
  status: <span class="str">"Open to roles"</span>
};</pre>
        <div class="mini-meta">
          <span>Noida, India</span>
          <span class="cmt">// precision &amp; craft</span>
        </div>
      </aside>
    </section>

    <section class="section" id="about">
      <div class="wrap">
        <div class="section-heading">
          <div>
            <div class="kicker">About &amp; Role Alignment</div>
            <h2>Engineering meets product thinking.</h2>
          </div>
          <p class="section-note">Tailored for SDE, React Developer, and Front-End Developer openings.</p>
        </div>

        <div class="about-grid">
          <article class="panel about-panel">
            <div class="panel-head">
              <span class="panel-icon">⌘</span>
              <h3>About Me — Craft, Builds &amp; Direction</h3>
            </div>
            <div class="about-block">
              <span class="about-label">Core Craft &amp; Highlighted Skills</span>
              <p class="about-text">
                Pursuing an MCA in Computer Software Engineering at Uttaranchal University after a B.Sc. in Computer Programming (CSJMU), I specialize in transforming intricate domain logic into crisp, resilient interfaces.
              </p>
              <div class="highlight-strip">
                <span class="hi-pill">React.js &amp; Hooks</span>
                <span class="hi-pill">TypeScript</span>
                <span class="hi-pill">JavaScript ES6+</span>
                <span class="hi-pill">C / C++</span>
                <span class="hi-pill">Web Audio API</span>
                <span class="hi-pill">BigInt Precision</span>
              </div>
            </div>
            <div class="about-block">
              <span class="about-label">How I Built My Projects</span>
              <p class="about-text">
                Every project solves a concrete client-side engineering challenge: synthesizing stereo PCM WAV buffers in-browser for <strong>Cloud Sound Studio</strong>, orchestrating 35 modular converters with arbitrary-precision <code>BigInt</code> binary arithmetic in <strong>Numerica Calc</strong>, and encoding real DHA, DoH, and MOHRE underwriting rules into <strong>Medicare Health Insurance UAE</strong>.
              </p>
            </div>
            <div class="about-block">
              <span class="about-label">Aim &amp; Fields of Interest</span>
              <p class="about-text">
                My aim is to engineer zero-latency, maintainable front-end architectures and scalable web products. I am deeply interested in <strong>Software Development Engineering (SDE)</strong>, <strong>React.js &amp; Front-End Systems</strong>, <strong>FinTech / InsurTech Platforms</strong>, and <strong>Interactive Browser Tooling</strong>—sharpened by advisory experience at Policybazaar.ae (50+ leads/day, 60% conversion).
              </p>
            </div>
          </article>

          <aside class="panel">
            <div class="panel-head">
              <span class="panel-icon">✦</span>
              <h3>Target Roles &amp; Resume</h3>
            </div>
            <ul class="role-list">
              <li>
                <strong>Software Development Engineer (SDE)</strong>
                Strong C/C++, Data Structures, and modular JavaScript/TypeScript problem solving.
              </li>
              <li>
                <strong>React.js / Front-End Developer</strong>
                Component state management, Web Audio APIs, responsive CSS3, and Vite workflows.
              </li>
              <li>
                <strong>Resume (A4 Single-Page)</strong>
                Clean executive summary aligned with engineering roles—ready to view or download.
              </li>
            </ul>
            <div class="resume-actions">
              <a class="button primary" href="./Ankush_Kushwaha_Resume.pdf" target="_blank" rel="noopener noreferrer">View Resume ↗</a>
              <a class="button accent" href="./Ankush_Kushwaha_Resume.pdf" download="Ankush_Kushwaha_Resume.pdf">Download Resume ↓</a>
            </div>
          </aside>
        </div>
      </div>
    </section>

    <section class="section" id="projects">
      <div class="wrap">
        <div class="section-heading">
          <div>
            <div class="kicker">Selected Work</div>
            <h2>Projects, architecture &amp; logic.</h2>
          </div>
          <p class="section-note">Each build includes its purpose, client-side logic, live demo, and source repository.</p>
        </div>
        <div class="grid">
          <article class="project">
            <div>
              <div class="project-top">
                <span class="project-logo">♫</span>
                <span class="project-num">01 / AUDIO APP</span>
              </div>
              <h3>Cloud Sound Studio</h3>
              <p><strong>Aim:</strong> Deliver a focused React &amp; TypeScript browser music player with search, playlists, favorites, and queue controls.</p>
              <div class="logic-box"><strong>Logic &amp; Tech:</strong> Component-driven state pairs with Web Audio APIs and PCM buffer synthesis to generate stereo WAV tracks for zero-latency offline playback.</div>
              <div class="skills">
                <span class="skill">React.js</span><span class="skill">TypeScript</span><span class="skill">Web Audio API</span><span class="skill">Vite</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://isignbitwisegreedyco-sys.github.io/Cloud-sound-studio/" target="_blank" rel="noopener noreferrer">Live Demo ↗</a>
              <a href="https://github.com/isignbitwisegreedyco-sys/Cloud-sound-studio" target="_blank" rel="noopener noreferrer">GitHub Repo ↗</a>
            </div>
          </article>

          <article class="project">
            <div>
              <div class="project-top">
                <span class="project-logo">∑</span>
                <span class="project-num">02 / WORKBENCH</span>
              </div>
              <h3>Numerica Calc</h3>
              <p><strong>Aim:</strong> Unify 35 everyday unit converters, currency/metal calculators, and health estimators into one fast searchable tool.</p>
              <div class="logic-box"><strong>Logic &amp; Tech:</strong> Routes live input events through modular calculation engines—including BigInt arbitrary-precision binary arithmetic and instant keyword filtering.</div>
              <div class="skills">
                <span class="skill">JavaScript (ES6+)</span><span class="skill">BigInt</span><span class="skill">HTML5</span><span class="skill">CSS3</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://isignbitwisegreedyco-sys.github.io/Numerica-calc/" target="_blank" rel="noopener noreferrer">Live Demo ↗</a>
              <a href="https://github.com/isignbitwisegreedyco-sys/Numerica-calc" target="_blank" rel="noopener noreferrer">GitHub Repo ↗</a>
            </div>
          </article>

          <article class="project">
            <div>
              <div class="project-top">
                <span class="project-logo">✚</span>
                <span class="project-num">03 / FINTECH UI</span>
              </div>
              <h3>Medicare Health Insurance UAE</h3>
              <p><strong>Aim:</strong> Prototype a guided UAE health insurance comparison, underwriting, and checkout flow shaped by industry domain rules.</p>
              <div class="logic-box"><strong>Logic &amp; Tech:</strong> Applies rule-based eligibility filtering for DHA, DoH, and MOHRE compliance, nationality-based actuarial logic, and dynamic quote calculation.</div>
              <div class="skills">
                <span class="skill">HTML5</span><span class="skill">CSS3</span><span class="skill">JavaScript</span><span class="skill">Responsive UI</span>
              </div>
            </div>
            <div class="project-links">
              <a href="https://isignbitwisegreedyco-sys.github.io/Medicare-Health-Insurance-UAE/" target="_blank" rel="noopener noreferrer">Live Demo ↗</a>
              <a href="https://github.com/isignbitwisegreedyco-sys/Medicare-Health-Insurance-UAE" target="_blank" rel="noopener noreferrer">GitHub Repo ↗</a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="skills">
      <div class="wrap">
        <div class="section-heading">
          <div>
            <div class="kicker">Categorized Stack</div>
            <h2>Technical skills by category.</h2>
          </div>
          <p class="section-note">Grouped by engineering layer so recruiters can scan stack fit in seconds.</p>
        </div>
        <div class="grid">
          <div class="panel">
            <div class="panel-head"><span class="panel-icon">◫</span><h3>Frontend &amp; UI</h3></div>
            <div class="skills">
              <span class="skill">React.js</span><span class="skill">TypeScript</span><span class="skill">JavaScript ES6+</span><span class="skill">HTML5</span><span class="skill">CSS3</span><span class="skill">Responsive Web Design</span>
            </div>
          </div>
          <div class="panel">
            <div class="panel-head"><span class="panel-icon">‹›</span><h3>Languages &amp; Core CS</h3></div>
            <div class="skills">
              <span class="skill">C</span><span class="skill">C++</span><span class="skill">Data Structures</span><span class="skill">TCP/IP</span><span class="skill">Computer Networking</span>
            </div>
          </div>
          <div class="panel">
            <div class="panel-head"><span class="panel-icon">⚙</span><h3>Tools, Cloud &amp; Security</h3></div>
            <div class="skills">
              <span class="skill">Git &amp; GitHub</span><span class="skill">Vite</span><span class="skill">Web Audio APIs</span><span class="skill">Google Workspace</span><span class="skill">Data Privacy</span><span class="skill">Information Security</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="experience">
      <div class="wrap two-col">
        <div class="panel">
          <div class="panel-head"><span class="panel-icon">◆</span><h3>Experience</h3></div>
          <div class="timeline">
            <div class="item">
              <h4>Associate Consultant</h4>
              <div class="sub">Policybazaar.ae &bull; Gurugram</div>
              <div class="date">Mar 2026 – Oct 2026</div>
              <p>Handled 50+ qualified leads daily with a 60% conversion rate and 90%+ monthly target attainment advising UAE residents on health insurance.</p>
            </div>
          </div>
        </div>
        <div class="panel">
          <div class="panel-head"><span class="panel-icon">◈</span><h3>Education</h3></div>
          <div class="timeline">
            <div class="item">
              <h4>Master of Computer Applications (MCA)</h4>
              <div class="sub">Uttaranchal University</div>
              <div class="date">Oct 2024 – Nov 2026</div>
              <p>Computer Software Engineering, React.js, TypeScript, JavaScript, Data Structures, and C/C++.</p>
            </div>
            <div class="item">
              <h4>Bachelor of Science (B.Sc.)</h4>
              <div class="sub">Chhatrapati Shahu Ji Maharaj University (CSJMU), Kanpur</div>
              <div class="date">Aug 2020 – Jun 2023</div>
              <p>Computer Programming &amp; core computing foundations.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="certifications">
      <div class="wrap">
        <div class="section-heading">
          <div>
            <div class="kicker">Credentials</div>
            <h2>Certifications &amp; verified skills.</h2>
          </div>
          <p class="section-note">Course-matched credentials synced directly with my LinkedIn profile.</p>
        </div>
        <div class="credential-grid">
          <article class="credential">
            <span class="cred-badge">UC</span>
            <div>
              <h4>Coding for Everyone: C and C++ Specialization</h4>
              <div class="issuer">University of California, Santa Cruz &bull; Dec 2021</div>
              <div class="cskills"><strong>Skills:</strong> C++, C (Programming Language)</div>
            </div>
          </article>
          <article class="credential">
            <span class="cred-badge">YU</span>
            <div>
              <h4>Introduction to TCP/IP</h4>
              <div class="issuer">Yonsei University &bull; Aug 2021</div>
              <div class="cskills"><strong>Skills:</strong> Internet Protocol Suite (TCP/IP), Computer Networking</div>
            </div>
          </article>
          <article class="credential">
            <span class="cred-badge">GC</span>
            <div>
              <h4>Introduction to Google Workspace Administration</h4>
              <div class="issuer">Google Cloud Skills Boost &bull; Jul 2021</div>
              <div class="cskills"><strong>Skills:</strong> Google Workspace, Cloud Administration</div>
            </div>
          </article>
          <article class="credential">
            <span class="cred-badge">IBM</span>
            <div>
              <h4>What is Data Science?</h4>
              <div class="issuer">IBM (Coursera)</div>
              <div class="cskills"><strong>Skills:</strong> Data Science, Machine Learning</div>
            </div>
          </article>
          <article class="credential">
            <span class="cred-badge">UM</span>
            <div>
              <h4>Data Science Ethics</h4>
              <div class="issuer">University of Michigan &bull; Aug 2021</div>
              <div class="cskills"><strong>Skills:</strong> Data Science</div>
            </div>
          </article>
          <article class="credential">
            <span class="cred-badge">NU</span>
            <div>
              <h4>Data Privacy Fundamentals</h4>
              <div class="issuer">Northeastern University London &bull; Aug 2022</div>
              <div class="cskills"><strong>Skills:</strong> Data Privacy, Information Security</div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="feedback">
      <div class="wrap">
        <div class="section-heading">
          <div>
            <div class="kicker">Recruiter Feedback</div>
            <h2>Share feedback or recommendations.</h2>
          </div>
          <p class="section-note">Direct feedback helps refine my engineering portfolio and interview readiness.</p>
        </div>
        <form class="panel" id="recruiter-form">
          <div class="form-grid">
            <div class="field">
              <label for="rec-name">Your Name</label>
              <input id="rec-name" type="text" placeholder="e.g., Priya Sharma" required>
            </div>
            <div class="field">
              <label for="rec-company">Company / Role</label>
              <input id="rec-company" type="text" placeholder="e.g., Tech Recruiter at GlobalLogic" required>
            </div>
          </div>
          <div class="field">
            <label for="rec-focus">Evaluation Area</label>
            <select id="rec-focus">
              <option value="Overall Portfolio & Role Fit">Overall Portfolio &amp; Role Fit</option>
              <option value="Project Architecture & Code">Project Architecture &amp; Code</option>
              <option value="Resume & Interview Readiness">Resume &amp; Interview Readiness</option>
              <option value="Recommendation / Referral">Recommendation / Referral</option>
            </select>
          </div>
          <div class="field">
            <label for="rec-notes">Feedback or Recommendations</label>
            <textarea id="rec-notes" placeholder="Share what stood out or what you'd recommend improving..." required></textarea>
          </div>
          <div class="form-actions">
            <button class="button primary" type="submit">Send Feedback via Email ↗</button>
            <button class="button secondary" type="button" id="copy-feedback">Copy Feedback</button>
          </div>
          <div class="status-msg" id="feedback-status"></div>
        </form>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="contact">
          <div>
            <div class="kicker" style="color:var(--lime)">Open to SDE &amp; React Roles</div>
            <h2>Let's build something reliable together.</h2>
            <p>Connect on LinkedIn, review my repositories on GitHub, or download my resume.</p>
          </div>
          <div class="contact-actions">
            <a class="button primary" style="background:var(--lime);color:#142522" href="https://www.linkedin.com/in/ankushkushwaha-binarylab/" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>
            <a class="button ghost" href="https://github.com/isignbitwisegreedyco-sys" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
            <a class="button ghost" href="./Ankush_Kushwaha_Resume.pdf" download="Ankush_Kushwaha_Resume.pdf">Download Resume ↓</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    &copy; 2026 Ankush Kushwaha &bull; Built with clean HTML, CSS &amp; JavaScript
  </footer>

  <script>
    (function () {
      const root = document.documentElement;
      const themeBtn = document.getElementById('theme-toggle');
      const themeIcon = document.getElementById('theme-icon');
      const themeLabel = document.getElementById('theme-label');

      function applyTheme(t) {
        root.setAttribute('data-theme', t);
        localStorage.setItem('ak-theme', t);
        themeIcon.textContent = t === 'dark' ? '☀️' : '🌙';
        themeLabel.textContent = t === 'dark' ? 'Light' : 'Dark';
      }
      applyTheme(localStorage.getItem('ak-theme') || 'light');
      themeBtn.addEventListener('click', function () {
        applyTheme(root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark');
      });

      const progressBar = document.getElementById('scroll-progress-bar');
      function updateScrollProgress() {
        const scrollTop = window.scrollY || document.documentElement.scrollTop;
        const docHeight = document.documentElement.scrollHeight - window.innerHeight;
        const pct = docHeight > 0 ? Math.min(100, Math.max(0, (scrollTop / docHeight) * 100)) : 0;
        progressBar.style.width = pct.toFixed(2) + '%';
      }
      window.addEventListener('scroll', updateScrollProgress, { passive: true });
      window.addEventListener('resize', updateScrollProgress, { passive: true });
      updateScrollProgress();

      const pills = Array.from(document.querySelectorAll('.cat-pill'));
      const sections = pills.map(p => document.getElementById(p.dataset.section)).filter(Boolean);
      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            pills.forEach(p => p.classList.toggle('is-active', p.dataset.section === entry.target.id));
          }
        });
      }, { rootMargin: '-35% 0px -55% 0px' });
      sections.forEach(sec => observer.observe(sec));

      const form = document.getElementById('recruiter-form');
      const status = document.getElementById('feedback-status');
      const copyBtn = document.getElementById('copy-feedback');
      function buildMessage() {
        const name = document.getElementById('rec-name').value.trim();
        const company = document.getElementById('rec-company').value.trim();
        const focus = document.getElementById('rec-focus').value;
        const notes = document.getElementById('rec-notes').value.trim();
        return { name, company, focus, notes, body: `Name: ${name}\nCompany/Role: ${company}\nFocus: ${focus}\n\nFeedback / Recommendations:\n${notes}` };
      }
      form.addEventListener('submit', function (e) {
        e.preventDefault();
        const data = buildMessage();
        const subject = encodeURIComponent(`Portfolio Feedback (${data.focus}) - ${data.name}`);
        const body = encodeURIComponent(data.body);
        window.location.href = `mailto:isignbitwisegreedy.co@gmail.com?subject=${subject}&body=${body}`;
        status.style.display = 'block';
        status.textContent = 'Thank you! Opening your email client with your feedback pre-filled.';
      });
      copyBtn.addEventListener('click', function () {
        const data = buildMessage();
        if (!data.notes) {
          status.style.display = 'block';
          status.textContent = 'Please add your feedback or recommendation before copying.';
          return;
        }
        navigator.clipboard.writeText(data.body).then(function () {
          status.style.display = 'block';
          status.textContent = 'Feedback copied to clipboard. Thank you for reviewing!';
        });
      });
    })();
  </script>
</body>
</html>
