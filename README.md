<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Alex Rivera · Creative Portfolio</title>
  <!-- Google Fonts & simple reset -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #fefefe;
      color: #1a1a2c;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    /* custom vars */
    :root {
      --primary: #7c3aed;
      --primary-dark: #5b21b6;
      --secondary: #f0f4ff;
      --gray-light: #f9fafb;
      --gray-mid: #e5e7eb;
      --text-dark: #0f172a;
      --text-muted: #475569;
      --shadow-sm: 0 10px 25px -5px rgba(0,0,0,0.05), 0 8px 10px -6px rgba(0,0,0,0.02);
      --shadow-md: 0 20px 25px -5px rgba(0,0,0,0.05), 0 10px 10px -5px rgba(0,0,0,0.01);
      --border-radius: 2rem;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 2rem;
    }

    /* navigation */
    nav {
      position: sticky;
      top: 0;
      background: rgba(255,255,255,0.92);
      backdrop-filter: blur(12px);
      z-index: 50;
      border-bottom: 1px solid rgba(0,0,0,0.03);
      padding: 1rem 0;
    }

    .nav-container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .logo {
      font-size: 1.8rem;
      font-weight: 800;
      background: linear-gradient(135deg, #7c3aed, #a855f7);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
      letter-spacing: -0.02em;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      font-weight: 500;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text-dark);
      transition: color 0.2s;
      font-size: 1rem;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    /* buttons & elements */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: white;
      border: 1px solid var(--gray-mid);
      padding: 0.7rem 1.6rem;
      border-radius: 40px;
      font-weight: 600;
      text-decoration: none;
      color: var(--text-dark);
      transition: all 0.2s ease;
    }

    .btn-primary {
      background: var(--primary);
      border: none;
      color: white;
      box-shadow: 0 2px 8px rgba(124,58,237,0.2);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-2px);
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
      background: #f5f3ff;
    }

    section {
      padding: 5rem 0;
    }

    .section-title {
      font-size: 2.5rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 1rem;
      background: linear-gradient(to right, #1e1b4b, #4c1d95);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }

    .section-sub {
      color: var(--text-muted);
      max-width: 650px;
      margin-bottom: 3rem;
      font-size: 1.2rem;
    }

    /* hero */
    .hero {
      padding: 4rem 0 5rem 0;
    }

    .hero-grid {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 3rem;
    }

    .hero-content {
      flex: 1;
      min-width: 280px;
    }

    .hero-badge {
      background: #eef2ff;
      color: var(--primary-dark);
      padding: 0.3rem 1rem;
      border-radius: 30px;
      display: inline-block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.5rem;
    }

    .hero-content h1 {
      font-size: 3.8rem;
      font-weight: 800;
      line-height: 1.2;
      letter-spacing: -0.03em;
      margin-bottom: 1.2rem;
    }

    .hero-highlight {
      color: var(--primary);
      border-bottom: 3px solid rgba(124,58,237,0.3);
    }

    .hero-desc {
      font-size: 1.2rem;
      color: var(--text-muted);
      max-width: 500px;
      margin-bottom: 2rem;
    }

    .hero-buttons {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .hero-avatar {
      flex: 0.8;
      display: flex;
      justify-content: center;
    }

    .avatar-img {
      background: linear-gradient(145deg, #c4b5fd, #a78bfa);
      width: 280px;
      height: 280px;
      border-radius: 35% 65% 70% 30% / 44% 30% 70% 56%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: var(--shadow-md);
      transition: all 0.3s;
    }

    .avatar-img span {
      font-size: 5rem;
      font-weight: 500;
    }

    /* skills chips */
    .skills-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 0.9rem;
      margin-top: 2rem;
    }
    .skill-chip {
      background: white;
      border-radius: 60px;
      padding: 0.5rem 1.3rem;
      font-weight: 500;
      font-size: 0.9rem;
      box-shadow: 0 1px 2px rgba(0,0,0,0.05);
      border: 1px solid var(--gray-mid);
      transition: all 0.2s;
    }
    .skill-chip:hover {
      border-color: var(--primary);
      transform: translateY(-2px);
    }
    /* projects */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 2rem;
      margin-top: 1rem;
    }
    .project-card {
      background: white;
      border-radius: 1.8rem;
      overflow: hidden;
      transition: transform 0.25s ease, box-shadow 0.25s;
      box-shadow: var(--shadow-sm);
      border: 1px solid #f1f1f5;
    }
    .project-card:hover {
      transform: translateY(-5px);
      box-shadow: var(--shadow-md);
      border-color: #e0e7ff;
    }
    .project-img {
      height: 200px;
      background: linear-gradient(135deg, #e0e7ff, #f3e8ff);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
      font-weight: 600;
      color: var(--primary-dark);
    }
    .project-info {
      padding: 1.5rem;
    }
    .project-info h3 {
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 0.6rem;
    }
    .project-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin: 0.8rem 0 1rem;
    }
    .tag {
      background: var(--gray-light);
      padding: 0.2rem 0.8rem;
      border-radius: 30px;
      font-size: 0.75rem;
      font-weight: 500;
    }
    /* about & experience */
    .about-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 3rem;
      background: var(--gray-light);
      border-radius: 2rem;
      padding: 2rem;
      align-items: center;
    }
    .about-text {
      flex: 2;
    }
    .exp-item {
      margin-bottom: 1.5rem;
      border-left: 3px solid var(--primary);
      padding-left: 1.2rem;
    }
    /* contact & footer */
    .contact-form {
      max-width: 560px;
      background: white;
      border-radius: 2rem;
      padding: 2rem;
      box-shadow: var(--shadow-sm);
      border: 1px solid var(--gray-mid);
    }
    .form-group {
      margin-bottom: 1.2rem;
    }
    input, textarea {
      width: 100%;
      padding: 0.9rem 1.2rem;
      border: 1px solid var(--gray-mid);
      border-radius: 1.5rem;
      font-family: inherit;
      transition: 0.2s;
      background: white;
    }
    input:focus, textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(124,58,237,0.1);
    }
    footer {
      background: #0f172a;
      color: #cbd5e1;
      padding: 2rem 0;
      text-align: center;
      margin-top: 2rem;
    }
    .social-links {
      display: flex;
      justify-content: center;
      gap: 1.8rem;
      margin-bottom: 1.2rem;
    }
    .social-links a {
      color: #cbd5e1;
      text-decoration: none;
      font-weight: 500;
      transition: color 0.2s;
    }
    .social-links a:hover {
      color: white;
    }
    @media (max-width: 760px) {
      .hero-content h1 { font-size: 2.5rem; }
      .container { padding: 0 1.5rem; }
      .nav-container { flex-direction: column; align-items: flex-start; }
      .nav-links { gap: 1.2rem; }
      .section-title { font-size: 2rem; }
      .avatar-img { width: 200px; height: 200px; }
    }
  </style>
</head>
<body>

<nav>
  <div class="container nav-container">
    <div class="logo">Alex Rivera</div>
    <div class="nav-links">
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </div>
    <a href="#contact" class="btn btn-primary" style="padding: 0.5rem 1.4rem;">Resume →</a>
  </div>
</nav>

<main>
  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="container hero-grid">
      <div class="hero-content">
        <div class="hero-badge">✨ Product Designer & Front-end Architect</div>
        <h1>Crafting digital <span class="hero-highlight">experiences</span> that matter</h1>
        <p class="hero-desc">I'm Alex, a creative developer & designer with 6+ years of shaping bold, accessible web products.</p>
        <div class="hero-buttons">
          <a href="#work" class="btn btn-primary">See my work →</a>
          <a href="#contact" class="btn btn-outline">Let's talk</a>
        </div>
        <div class="skills-grid">
          <span class="skill-chip">React</span>
          <span class="skill-chip">Vue</span>
          <span class="skill-chip">Tailwind</span>
          <span class="skill-chip">Figma</span>
          <span class="skill-chip">Node.js</span>
          <span class="skill-chip">UX Research</span>
        </div>
      </div>
      <div class="hero-avatar">
        <div class="avatar-img">
          <span>✨</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Projects / Work Section -->
  <section id="work" style="background: var(--gray-light);">
    <div class="container">
      <h2 class="section-title">Selected projects</h2>
      <p class="section-sub">Real-world solutions that blend aesthetics, performance, and inclusive design.</p>
      <div class="projects-grid">
        <div class="project-card">
          <div class="project-img">🌿</div>
          <div class="project-info">
            <h3>Forestly — carbon analytics</h3>
            <p>Interactive dashboard helping companies track reforestation impact. Built with D3 & React.</p>
            <div class="project-tags"><span class="tag">React</span><span class="tag">D3.js</span><span class="tag">API</span></div>
          </div>
        </div>
        <div class="project-card">
          <div class="project-img">🎨</div>
          <div class="project-info">
            <h3>Aether Design System</h3>
            <p>Component library used by 12+ products, improving design consistency and dev handoff.</p>
            <div class="project-tags"><span class="tag">Storybook</span><span class="tag">Vue</span><span class="tag">Figma</span></div>
          </div>
        </div>
        <div class="project-card">
          <div class="project-img">⚡</div>
          <div class="project-info">
            <h3>Volt — AI meeting assistant</h3>
            <p>Real-time transcription & summarization tool. boosted user retention by 34%.</p>
            <div class="project-tags"><span class="tag">Next.js</span><span class="tag">WebRTC</span><span class="tag">Tailwind</span></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- About & Experience -->
  <section id="about">
    <div class="container">
      <div class="about-grid">
        <div class="about-text">
          <h2 class="section-title" style="margin-bottom: 0.5rem;">More about me</h2>
          <p style="margin-bottom: 1.5rem; font-size: 1.05rem;">I’m passionate about bridging the gap between design elegance and clean code. Over the years I’ve worked with startups, agencies, and global brands to build inclusive interfaces that users love.</p>
          <div class="exp-item">
            <strong>🏆 Lead Frontend Engineer · Lattice Studio</strong> <span style="color: var(--text-muted);">2022 — present</span>
            <p>Guiding a team of 5, modernizing design system & improving performance by 48%.</p>
          </div>
          <div class="exp-item">
            <strong>🎨 UI/UX Designer (Freelance)</strong> <span style="color: var(--text-muted);">2019 — 2022</span>
            <p>Delivered 20+ client projects from wireframes to high-fidelity prototypes with WCAG compliance.</p>
          </div>
          <div class="exp-item">
            <strong>📚 BFA in Interactive Design · CalArts</strong>
            <p>Graduated with honors, focusing on human-centered technology.</p>
          </div>
        </div>
        <div style="flex: 1; background: white; border-radius: 1.5rem; padding: 1.5rem; text-align: center; box-shadow: var(--shadow-sm);">
          <div style="font-size: 3rem;">🧑‍💻</div>
          <h3 style="margin: 0.7rem 0;">“Design is where science and art break even.”</h3>
          <p style="color: var(--text-muted);"> — Robin Mathew</p>
          <hr style="margin: 1rem 0; border-color: #eee;">
          <div><strong>📍 Based in Austin, TX</strong> · open for collabs</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact & minimal form -->
  <section id="contact" style="background: var(--gray-light);">
    <div class="container" style="max-width: 800px; text-align: center;">
      <h2 class="section-title">Let’s create something great</h2>
      <p class="section-sub" style="margin: 0 auto 2rem auto;">Have a project in mind? Or just want to say hey — drop a message.</p>
      <div class="contact-form" style="margin: 0 auto;">
        <form id="portfolioForm" action="#" method="post">
          <div class="form-group">
            <input type="text" id="name" placeholder="Your name" required>
          </div>
          <div class="form-group">
            <input type="email" id="email" placeholder="Email address" required>
          </div>
          <div class="form-group">
            <textarea rows="4" id="message" placeholder="Tell me about your idea..."></textarea>
          </div>
          <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">Send message →</button>
          <p id="formFeedback" style="margin-top: 1rem; font-size: 0.85rem; color: var(--primary-dark);"></p>
        </form>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="container">
    <div class="social-links">
      <a href="#">GitHub</a>
      <a href="#">LinkedIn</a>
      <a href="#">Twitter</a>
      <a href="#">Instagram</a>
    </div>
    <p>© 2025 Alex Rivera — crafted with ⚡ & purpose</p>
    <p style="margin-top: 0.6rem; font-size: 0.8rem;">Based in Austin · alex@rivera.design</p>
  </div>
</footer>

<!-- add smooth scroll and simple form handling -->
<script>
  (function() {
    // smooth anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        const hash = this.getAttribute('href');
        if (hash === "#" || hash === "") return;
        const targetElement = document.querySelector(hash);
        if (targetElement) {
          e.preventDefault();
          targetElement.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
          });
          // update url without jump
          history.pushState(null, null, hash);
        }
      });
    });

    // contact form preview feedback (no actual backend)
    const form = document.getElementById('portfolioForm');
    const feedback = document.getElementById('formFeedback');
    if (form) {
      form.addEventListener('submit', function(e) {
        e.preventDefault();
        const nameInput = document.getElementById('name');
        const emailInput = document.getElementById('email');
        const msgInput = document.getElementById('message');
        
        let isValid = true;
        if (!nameInput.value.trim()) {
          feedback.innerText = "✨ Please enter your name";
          nameInput.focus();
          isValid = false;
        } else if (!emailInput.value.trim() || !emailInput.value.includes('@')) {
          feedback.innerText = "📧 Please provide a valid email address";
          emailInput.focus();
          isValid = false;
        } else if (!msgInput.value.trim()) {
          feedback.innerText = "💬 Message cannot be empty — I'd love to hear from you!";
          msgInput.focus();
          isValid = false;
        } else {
          isValid = true;
        }
        
        if (isValid) {
          feedback.style.color = "#0f7b3a";
          feedback.innerHTML = `🎉 Thanks ${nameInput.value.split(' ')[0]}! Your message was sent (demo). I'll reach out soon.`;
          form.reset();
          setTimeout(() => {
            feedback.style.color = "var(--primary-dark)";
            feedback.innerHTML = "";
          }, 3500);
        } else {
          feedback.style.color = "#b91c1c";
          setTimeout(() => {
            if (feedback.innerText !== "🎉 Thanks ...") 
              feedback.innerHTML = "";
          }, 3000);
        }
      });
    }
    
    // add subtle hover effect for avatar, just for joy
    const avatarDiv = document.querySelector('.avatar-img');
    if(avatarDiv){
      avatarDiv.addEventListener('mouseenter', () => {
        avatarDiv.style.transform = 'scale(1.02) rotate(1deg)';
        avatarDiv.style.transition = '0.2s';
      });
      avatarDiv.addEventListener('mouseleave', () => {
        avatarDiv.style.transform = 'scale(1) rotate(0deg)';
      });
    }
  })();
</script>
</body>
</html>
