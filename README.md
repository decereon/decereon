<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DECEREON — future of intelligence</title>
  <!-- Font & Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #02030b;
      background-image: radial-gradient(circle at 20% 10%, #0e1a2b 0%, #03050c 80%);
      font-family: 'Inter', sans-serif;
      color: #eef2ff;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    /* smooth scroll & selection */
    html {
      scroll-behavior: smooth;
    }
    ::selection {
      background: #3b7bff;
      color: #fff;
    }

    /* cosmic noise overlay */
    body::before {
      content: "";
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background-image: url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMDAiIGhlaWdodD0iMzAwIj48ZmlsdGVyIGlkPSJmIj48ZmVUdXJidWxlbmNlIHR5cGU9ImZyYWN0YWxOb2lzZSIgYmFzZUZyZXF1ZW5jeT0iLjc1IiBudW1PY3RhdmVzPSIzIiAvPjwvZmlsdGVyPjxyZWN0IHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiIGZpbHRlcj0idXJsKCNmKSIgb3BhY2l0eT0iMC4wNSIgLz48L3N2Zz4=');
      opacity: 0.2;
      pointer-events: none;
      z-index: 1000;
      mix-blend-mode: overlay;
    }

    .container {
      max-width: 1320px;
      margin: 0 auto;
      padding: 0 2rem;
      position: relative;
      z-index: 2;
    }

    /* -------------------- HERO / INTRO -------------------- */
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      position: relative;
      overflow: hidden;
      padding: 4rem 0;
    }

    .hero::after {
      content: "";
      position: absolute;
      top: -30%; left: -10%;
      width: 70%; height: 140%;
      background: radial-gradient(circle, rgba(59, 123, 255, 0.12) 0%, transparent 70%);
      filter: blur(80px);
      z-index: 0;
      pointer-events: none;
    }

    .hero-grid {
      display: flex;
      flex-direction: column;
      gap: 2rem;
      width: 100%;
    }

    .hero-tagline {
      font-size: 0.9rem;
      letter-spacing: 8px;
      text-transform: uppercase;
      color: #7f95c0;
      font-weight: 500;
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .hero-tagline span {
      display: inline-block;
      width: 40px;
      height: 1px;
      background: linear-gradient(90deg, #3b7bff, transparent);
    }

    .hero h1 {
      font-size: clamp(3.5rem, 10vw, 7rem);
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -0.03em;
      background: linear-gradient(135deg, #ffffff 0%, #b0c8ff 40%, #3b7bff 80%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin: 0.5rem 0 1.5rem;
      text-shadow: 0 0 30px rgba(59, 123, 255, 0.4);
    }

    .hero p {
      font-size: 1.3rem;
      max-width: 700px;
      color: #a8bbdd;
      font-weight: 300;
      margin-bottom: 2rem;
      line-height: 1.6;
    }

    .hero-cta {
      display: flex;
      gap: 1.5rem;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 0.9rem 2.2rem;
      border-radius: 50px;
      font-weight: 600;
      font-size: 1rem;
      text-decoration: none;
      transition: all 0.3s ease;
      letter-spacing: 0.2px;
      border: 1px solid transparent;
      backdrop-filter: blur(8px);
    }

    .btn-primary {
      background: rgba(59, 123, 255, 0.2);
      border-color: #3b7bff;
      color: #ffffff;
      box-shadow: 0 0 20px rgba(59, 123, 255, 0.2);
    }

    .btn-primary:hover {
      background: #3b7bff;
      box-shadow: 0 0 35px #3b7bff;
      transform: translateY(-3px);
      border-color: transparent;
    }

    .btn-outline {
      border-color: #2a3a5e;
      color: #cbd5f0;
    }

    .btn-outline:hover {
      border-color: #7f95c0;
      background: rgba(255, 255, 255, 0.03);
      transform: translateY(-3px);
    }

    /* -------------------- FLOATING ORBS / STARS (decor) -------------------- */
    .glow-orb {
      position: absolute;
      width: 500px;
      height: 500px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(59, 123, 255, 0.2) 0%, transparent 70%);
      filter: blur(70px);
      z-index: 0;
      pointer-events: none;
    }

    /* -------------------- SECTION STYLES -------------------- */
    section {
      padding: 6rem 0;
      position: relative;
      z-index: 2;
    }

    .section-header {
      margin-bottom: 3.5rem;
    }

    .section-label {
      display: inline-block;
      font-size: 0.8rem;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: #3b7bff;
      font-weight: 600;
      margin-bottom: 0.75rem;
      background: rgba(59, 123, 255, 0.1);
      padding: 0.3rem 1rem;
      border-radius: 30px;
      border: 1px solid rgba(59, 123, 255, 0.2);
    }

    h2 {
      font-size: 2.8rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.2;
      margin-bottom: 1rem;
      background: linear-gradient(135deg, #fff, #a8bbdd);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .subhead {
      color: #8899bb;
      font-size: 1.2rem;
      font-weight: 300;
      max-width: 700px;
    }

    /* -------------------- FOCUS CARDS -------------------- */
    .focus-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.8rem;
      margin-top: 2rem;
    }

    .focus-card {
      background: rgba(12, 20, 35, 0.6);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(59, 123, 255, 0.15);
      border-radius: 28px;
      padding: 2rem 1.8rem;
      transition: all 0.35s cubic-bezier(0.2, 0.8, 0.2, 1);
      box-shadow: 0 15px 30px -10px rgba(0, 0, 0, 0.7);
      position: relative;
      overflow: hidden;
    }

    .focus-card::before {
      content: "";
      position: absolute;
      top: 0; left: 0; width: 100%; height: 3px;
      background: linear-gradient(90deg, transparent, #3b7bff, transparent);
      opacity: 0;
      transition: opacity 0.4s;
    }

    .focus-card:hover {
      transform: translateY(-8px);
      border-color: rgba(59, 123, 255, 0.6);
      box-shadow: 0 25px 40px -12px #0a1a3a;
      background: rgba(18, 28, 48, 0.8);
    }

    .focus-card:hover::before {
      opacity: 1;
    }

    .card-icon {
      font-size: 2.5rem;
      color: #3b7bff;
      margin-bottom: 1.2rem;
      background: rgba(59, 123, 255, 0.1);
      width: 60px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 18px;
      border: 1px solid rgba(59, 123, 255, 0.2);
      transition: all 0.3s;
    }

    .focus-card:hover .card-icon {
      background: #3b7bff;
      color: #000;
      border-color: #3b7bff;
      box-shadow: 0 0 25px #3b7bff80;
      transform: scale(1.05);
    }

    .focus-card h3 {
      font-size: 1.5rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
      color: #ffffff;
    }

    .focus-card p {
      color: #9aacd0;
      font-weight: 300;
      font-size: 0.95rem;
      line-height: 1.6;
    }

    /* -------------------- VISION / MISSION -------------------- */
    .vm-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2.5rem;
      margin-top: 2rem;
    }

    .vm-card {
      background: rgba(10, 18, 30, 0.5);
      backdrop-filter: blur(12px);
      border-radius: 32px;
      padding: 2.5rem;
      border: 1px solid rgba(59, 123, 255, 0.12);
      box-shadow: 0 10px 25px -15px #000;
      transition: all 0.3s;
    }

    .vm-card:hover {
      border-color: rgba(59, 123, 255, 0.4);
      background: rgba(16, 26, 45, 0.7);
    }

    .vm-icon {
      font-size: 2.2rem;
      color: #3b7bff;
      margin-bottom: 1.5rem;
      opacity: 0.9;
    }

    .vm-card h3 {
      font-size: 1.8rem;
      font-weight: 700;
      margin-bottom: 1rem;
      letter-spacing: -0.01em;
      color: #fff;
    }

    .vm-card p {
      color: #b8c7e3;
      font-size: 1.1rem;
      line-height: 1.7;
      font-weight: 300;
    }

    /* -------------------- PHILOSOPHY / 01 02 03 -------------------- */
    .philosophy-motto {
      font-size: 2.5rem;
      font-weight: 700;
      letter-spacing: -0.01em;
      line-height: 1.3;
      margin: 1rem 0 2rem;
      background: linear-gradient(135deg, #fff, #7f95c0);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .philosophy-motto span {
      display: inline-block;
      margin: 0 0.2rem;
    }

    .steps-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2rem;
      margin-top: 2rem;
    }

    .step-item {
      background: rgba(12, 20, 35, 0.6);
      backdrop-filter: blur(12px);
      border-radius: 28px;
      padding: 2rem 2rem 2rem 2.2rem;
      border: 1px solid rgba(59, 123, 255, 0.15);
      transition: all 0.3s;
      position: relative;
      box-shadow: 0 10px 20px -12px #000;
    }

    .step-item:hover {
      border-color: #3b7bff;
      transform: scale(1.02);
      background: rgba(20, 32, 55, 0.8);
    }

    .step-number {
      font-size: 3.5rem;
      font-weight: 800;
      color: rgba(59, 123, 255, 0.2);
      line-height: 1;
      margin-bottom: 1rem;
      transition: color 0.3s;
    }

    .step-item:hover .step-number {
      color: #3b7bff;
    }

    .step-item h4 {
      font-size: 1.6rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
      color: #fff;
    }

    .step-item p {
      color: #a0b2d4;
      font-weight: 300;
      font-size: 1rem;
    }

    /* -------------------- CONNECT / SOCIAL -------------------- */
    .connect-box {
      background: linear-gradient(145deg, #0b121f, #070b12);
      border-radius: 50px;
      padding: 4rem 3rem;
      border: 1px solid #1e2a44;
      text-align: center;
      box-shadow: 0 30px 40px -30px #000;
      position: relative;
      overflow: hidden;
      margin: 3rem 0;
    }

    .connect-box::before {
      content: "";
      position: absolute;
      top: -50%; left: -20%;
      width: 140%; height: 200%;
      background: radial-gradient(circle at 30% 20%, rgba(59, 123, 255, 0.08), transparent 70%);
      pointer-events: none;
    }

    .connect-box h2 {
      font-size: 3rem;
      margin-bottom: 1rem;
      background: linear-gradient(135deg, #ffffff, #7f95c0);
      -webkit-background-clip: text;
      background-clip: text;
    }

    .social-links {
      display: flex;
      justify-content: center;
      gap: 2rem;
      margin: 2rem 0 1rem;
    }

    .social-link {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.02);
      border: 1px solid #2d3d5e;
      color: #b8c7e3;
      font-size: 1.8rem;
      transition: all 0.3s;
      text-decoration: none;
    }

    .social-link:hover {
      background: #3b7bff;
      color: #000;
      border-color: #3b7bff;
      transform: translateY(-5px);
      box-shadow: 0 0 30px #3b7bff;
    }

    /* -------------------- FOOTER -------------------- */
    footer {
      text-align: center;
      padding: 3rem 0 2rem;
      border-top: 1px solid rgba(59, 123, 255, 0.1);
      margin-top: 2rem;
    }

    .footer-logo {
      font-size: 1.8rem;
      font-weight: 800;
      letter-spacing: 6px;
      color: #fff;
      margin-bottom: 0.5rem;
    }

    .footer-tagline {
      color: #7f95c0;
      font-size: 0.9rem;
      letter-spacing: 2px;
      margin-bottom: 1.5rem;
    }

    .footer-motto {
      font-size: 1rem;
      color: #3b7bff;
      font-weight: 500;
      letter-spacing: 4px;
      text-transform: uppercase;
    }

    /* -------------------- RESPONSIVE -------------------- */
    @media (max-width: 900px) {
      .vm-grid { grid-template-columns: 1fr; }
      .steps-grid { grid-template-columns: 1fr; }
      .hero h1 { font-size: 3.5rem; }
      .container { padding: 0 1.5rem; }
      .connect-box { padding: 2.5rem 1.5rem; }
      .connect-box h2 { font-size: 2.2rem; }
      .philosophy-motto { font-size: 1.8rem; }
    }

    @media (max-width: 600px) {
      .hero h1 { font-size: 2.8rem; }
      section { padding: 4rem 0; }
      .focus-grid { grid-template-columns: 1fr; }
      .social-links { gap: 1rem; }
      .social-link { width: 50px; height: 50px; font-size: 1.5rem; }
    }

    /* reveal animation */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    .reveal.active {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>

  <!-- decorative glowing orbs -->
  <div class="glow-orb" style="top: -10%; left: -5%;"></div>
  <div class="glow-orb" style="bottom: 20%; right: -10%; width: 600px; height: 600px; background: radial-gradient(circle, rgba(100, 150, 255, 0.1) 0%, transparent 70%);"></div>

  <div class="container">
    <!-- HERO -->
    <div class="hero">
      <div class="hero-grid">
        <div class="hero-tagline">
          <span></span> BEYOND INTELLIGENCE
        </div>
        <h1>DECEREON</h1>
        <p>Welcome to a technology-driven brand exploring the future of artificial intelligence, software, and next-generation innovation.</p>
        <div class="hero-cta">
          <a href="#" class="btn btn-primary"><i class="fas fa-arrow-right"></i> Explore</a>
          <a href="#" class="btn btn-outline"><i class="fas fa-code-branch"></i> Open Source</a>
        </div>
      </div>
    </div>

    <!-- ABOUT / BELIEF -->
    <section>
      <div class="section-header">
        <div class="section-label">OUR BELIEF</div>
        <h2>Technology is the foundation<br>of tomorrow’s possibilities.</h2>
        <div class="subhead">We believe technology is more than a tool — it’s the canvas for a new era.</div>
      </div>
      <p style="font-size: 1.4rem; font-weight: 300; color: #cbd5f0; max-width: 900px; line-height: 1.6;">
        Our ambition is to explore new ideas, develop intelligent solutions, and contribute to technologies that can positively transform the world.
      </p>
    </section>

    <!-- FOCUS -->
    <section>
      <div class="section-header">
        <div class="section-label">OUR FOCUS</div>
        <h2>Where we explore</h2>
      </div>
      <div class="focus-grid">
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-brain"></i></div>
          <h3>Artificial Intelligence</h3>
          <p>Intelligent systems and AI-powered solutions that learn and adapt.</p>
        </div>
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-code"></i></div>
          <h3>Software Engineering</h3>
          <p>Modern, scalable software built for performance and reliability.</p>
        </div>
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-rocket"></i></div>
          <h3>Emerging Technologies</h3>
          <p>The technologies shaping tomorrow — from quantum to edge.</p>
        </div>
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-lightbulb"></i></div>
          <h3>Digital Innovation</h3>
          <p>New possibilities through creative technology and design.</p>
        </div>
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-flask"></i></div>
          <h3>Research & Development</h3>
          <p>Learning, experimenting, and advancing ideas to reality.</p>
        </div>
        <div class="focus-card">
          <div class="card-icon"><i class="fas fa-globe"></i></div>
          <h3>Open Source</h3>
          <p>Collaboration and knowledge sharing for collective progress.</p>
        </div>
      </div>
    </section>

    <!-- VISION & MISSION -->
    <section>
      <div class="section-header">
        <div class="section-label">DIRECTION</div>
        <h2>Vision & Mission</h2>
      </div>
      <div class="vm-grid">
        <div class="vm-card">
          <div class="vm-icon"><i class="fas fa-eye"></i></div>
          <h3>🔭 Our Vision</h3>
          <p>To contribute to a future where intelligent technology expands human capabilities, connects industries, and creates endless possibilities.</p>
        </div>
        <div class="vm-card">
          <div class="vm-icon"><i class="fas fa-bullseye"></i></div>
          <h3>🎯 Our Mission</h3>
          <p>To explore, develop, and advance innovative technologies that solve meaningful real-world challenges.</p>
        </div>
      </div>
    </section>

    <!-- PHILOSOPHY -->
    <section>
      <div class="section-header">
        <div class="section-label">PHILOSOPHY</div>
        <h2>Think Beyond. Build Beyond. Evolve Beyond.</h2>
        <div class="subhead">Meaningful innovation begins with curiosity, grows through experimentation, and becomes reality through execution.</div>
      </div>
      <div class="steps-grid">
        <div class="step-item">
          <div class="step-number">01</div>
          <h4>Curiosity</h4>
          <p>Ask better questions and explore new ideas.</p>
        </div>
        <div class="step-item">
          <div class="step-number">02</div>
          <h4>Experimentation</h4>
          <p>Learn by building, testing, and improving.</p>
        </div>
        <div class="step-item">
          <div class="step-number">03</div>
          <h4>Execution</h4>
          <p>Turn ideas into real, useful technology.</p>
        </div>
      </div>
    </section>

    <!-- CONNECT -->
    <section>
      <div class="connect-box">
        <h2>Connect with DECEREON</h2>
        <p style="color: #b8c7e3; font-size: 1.2rem; max-width: 500px; margin: 0 auto 1.5rem;">Join us on our journey to build the future of intelligence.</p>
        <div class="social-links">
          <a href="#" class="social-link" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
          <a href="#" class="social-link" aria-label="GitHub"><i class="fab fa-github"></i></a>
          <a href="#" class="social-link" aria-label="LinkedIn"><i class="fab fa-linkedin-in"></i></a>
          <a href="#" class="social-link" aria-label="Discord"><i class="fab fa-discord"></i></a>
        </div>
        <p style="color: #5d6f91; margin-top: 1.5rem; font-size: 0.9rem; letter-spacing: 1px;">Innovate. Build. Evolve.</p>
      </div>
    </section>

    <!-- FOOTER -->
    <footer>
      <div class="footer-logo">DECEREON</div>
      <div class="footer-tagline">Building the Future of Intelligence</div>
      <div class="footer-motto">Innovate · Build · Evolve</div>
    </footer>
  </div>

  <!-- intersection observer for reveal animations -->
  <script>
    (function() {
      const reveals = document.querySelectorAll('.hero-grid, .section-header, .focus-card, .vm-card, .step-item, .connect-box');
      reveals.forEach(el => el.classList.add('reveal'));

      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('active');
            observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.15, rootMargin: '0px 0px -50px 0px' });

      reveals.forEach(el => observer.observe(el
