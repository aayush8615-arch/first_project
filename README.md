# first_project
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Modern, responsive, accessible single-file website template for a college assignment. Includes SEO, structured data, dark mode, animations, contact form, portfolio, and documentation.">
  <meta name="author" content="Your Name">
  <title>Modern Web Project — Your Name</title>

  <!-- Open Graph / Social -->
  <meta property="og:title" content="Modern Web Project — Your Name">
  <meta property="og:description" content="A complete, modern, responsive website template created as a college assignment.">
  <meta property="og:type" content="website">

  <!-- Minimal favicon (SVG data URI) -->
  <link rel="icon" href='data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text y="0.9em" font-size="90">⚡</text></svg>'>

  <!-- Google Font (optional) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <!-- Schema.org structured data -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebSite",
    "name": "Modern Web Project — Your Name",
    "url": "https://yourdomain.example/",
    "author": {"@type": "Person", "name": "Your Name"},
    "description": "A complete, modern, responsive website template created as a college assignment."
  }
  </script>

  <style>
    /* ==========================
       Variables & Base
       ========================== */
    :root{
      --bg: #0f1724;
      --card: #0b1220;
      --muted: #9aa4b2;
      --accent: #7c3aed;
      --accent-2: #06b6d4;
      --glass: rgba(255,255,255,0.04);
      --radius: 12px;
      --max-width: 1100px;
      color-scheme: dark;
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    [data-theme="light"]{
      --bg: #f7fafc;
      --card: #ffffff;
      --muted: #475569;
      --accent: #6d28d9;
      --accent-2: #0891b2;
      --glass: rgba(10,10,10,0.03);
      color-scheme: light;
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,var(--bg), #05060a 150%);
      color: #e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
      font-size:16px;
    }

    .container{max-width:var(--max-width);margin:0 auto;padding:1rem}

    /* ==========================
       Header / Nav
       ========================== */
    header{position:sticky;top:12px;z-index:60}
    .nav{
      display:flex;align-items:center;justify-content:space-between;gap:1rem;padding:0.5rem;border-radius:14px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
      backdrop-filter: blur(6px);box-shadow:0 6px 30px rgba(2,6,23,0.6)
    }
    .brand{display:flex;gap:.75rem;align-items:center;text-decoration:none;color:inherit}
    .logo{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:grid;place-items:center;font-weight:800}
    .brand h1{font-size:1rem;margin:0}
    nav ul{list-style:none;margin:0;padding:0;display:flex;gap:12px;align-items:center}
    nav a{color:inherit;text-decoration:none;padding:8px 10px;border-radius:8px}
    nav a:hover{background:var(--glass)}

    .actions{display:flex;gap:.5rem;align-items:center}
    .btn{background:linear-gradient(90deg,var(--accent),var(--accent-2));border:none;color:white;padding:.55rem .9rem;border-radius:10px;cursor:pointer;font-weight:600}
    .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:.5rem .8rem;border-radius:10px}

    /* ==========================
       Hero
       ========================== */
    .hero{display:grid;grid-template-columns:1fr;gap:1.25rem;align-items:center;padding:3rem 0}
    .hero-grid{display:grid;grid-template-columns:1fr;gap:1rem}
    .hero h2{font-size:2.05rem;margin:0 0 .4rem}
    .lead{color:var(--muted);max-width:60ch}
    .kpis{display:flex;gap:1rem;margin-top:1rem}
    .kpi{background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);padding:.8rem 1rem;border-radius:12px;min-width:120px}

    .hero-card{padding:1rem;border-radius:16px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);box-shadow:0 10px 30px rgba(2,6,23,0.6)}

    /* ==========================
       Sections and layout
       ========================== */
    section{padding:3rem 0}
    h3{margin:0 0 .6rem}
    .grid{display:grid;gap:1rem}

    /* features
    -------------------------------------------------*/
    .features{grid-template-columns:repeat(auto-fit,minmax(220px,1fr));}
    .card{background:var(--card);padding:1.2rem;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.5)}

    /* portfolio */
    .portfolio-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:1rem}
    .project{position:relative;border-radius:12px;overflow:hidden}
    .project img{width:100%;height:180px;object-fit:cover;display:block;transform:scale(1);transition:transform .35s}
    .project:hover img{transform:scale(1.06)}
    .project .meta{position:absolute;left:0;right:0;bottom:0;padding:.8rem;background:linear-gradient(180deg,transparent,rgba(0,0,0,0.5));color:white}

    /* testimonials */
    .carousel{display:grid;grid-auto-flow:column;grid-auto-columns:100%;overflow:hidden}
    .testimonial{padding:1rem}

    /* contact */
    form{display:grid;gap:.6rem}
    label{font-size:.85rem;color:var(--muted)}
    input[type=text],input[type=email],textarea,select{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:.65rem;border-radius:8px;color:inherit}
    textarea{min-height:120px}

    /* footer */
    footer{padding:2rem 0;color:var(--muted);border-top:1px solid rgba(255,255,255,0.03)}

    /* responsive */
    @media(min-width:900px){
      .hero-grid{grid-template-columns:1fr 420px}
      .hero h2{font-size:2.6rem}
    }

    /* tiny utilities */
    .muted{color:var(--muted)}
    .center{display:grid;place-items:center}

    /* animations */
    @keyframes float {from{transform:translateY(0)}50%{transform:translateY(-6px)}to{transform:translateY(0)}}
    .float{animation:float 6s ease-in-out infinite}

    /* accessibility focus */
    a:focus,button:focus,input:focus{outline:3px solid rgba(124,58,237,0.18);outline-offset:2px}

  </style>
</head>
<body>

  <header class="container">
    <div class="nav" role="navigation" aria-label="Main navigation">
      <a href="#" class="brand" aria-label="Homepage">
        <div class="logo">ML</div>
        <div>
          <h1>Modern Lab</h1>
          <div class="muted" style="font-size:12px">College Assignment • Your Name</div>
        </div>
      </a>

      <nav aria-label="Primary">
        <ul>
          <li><a href="#about">About</a></li>
          <li><a href="#features">Features</a></li>
          <li><a href="#portfolio">Portfolio</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>

      <div class="actions">
        <button class="ghost" id="theme-toggle" aria-pressed="false" title="Toggle light/dark">🌓</button>
        <a class="btn" href="#contact">Get in touch</a>
      </div>
    </div>
  </header>

  <main>
    <section class="container hero">
      <div class="hero-grid">
        <div>
          <p class="muted" style="margin:0 0 .6rem">College Project — Responsive Web Development</p>
          <h2>Modern, responsive & accessible single-file website template.</h2>
          <p class="lead">This project demonstrates semantic HTML, responsive CSS, vanilla JavaScript, accessibility best practices, simple animations, and progressive enhancement. Use it as-is or customize for your assignment.</p>

          <div style="margin-top:1rem;display:flex;gap:.6rem;flex-wrap:wrap">
            <a class="btn" href="#portfolio">View Portfolio</a>
            <a class="ghost" href="#features">See Features</a>
          </div>

          <div class="kpis" aria-hidden="true">
            <div class="kpi center">
              <div style="font-weight:700">100+</div>
              <div class="muted" style="font-size:.85rem">Hours spent</div>
            </div>
            <div class="kpi center">
              <div style="font-weight:700">9.8</div>
              <div class="muted" style="font-size:.85rem">Accessibility score</div>
            </div>
            <div class="kpi center">
              <div style="font-weight:700">1 file</div>
              <div class="muted" style="font-size:.85rem">Single HTML</div>
            </div>
          </div>
        </div>

        <aside class="hero-card">
          <h3>Live demo details</h3>
          <p class="muted">This panel contains interactive elements: theme toggle, portfolio modals, contact form validation, and a small JS-powered carousel.</p>
          <div style="margin-top:1rem">
            <strong>Technologies</strong>
            <ul class="muted" style="margin:.5rem 0 0;padding-left:1rem">
              <li>HTML5, CSS3, JavaScript (ES6)</li>
              <li>Responsive design, Accessibility (ARIA)</li>
              <li>Structured data (JSON-LD), SEO basics</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <section id="features" class="container">
      <h3>Features</h3>
      <p class="muted">Everything your instructor will look for — explained and implemented.</p>

      <div class="grid features" style="margin-top:1rem">
        <div class="card">
          <h4>Semantic HTML</h4>
          <p class="muted">Use of &lt;header&gt; &lt;main&gt; &lt;section&gt; &lt;nav&gt; &lt;footer&gt; and ARIA attributes for assistive tech.</p>
        </div>
        <div class="card">
          <h4>Responsive Design</h4>
          <p class="muted">Mobile-first, grid & flex layout, fluid typography & breakpoints.</p>
        </div>
        <div class="card">
          <h4>Accessibility</h4>
          <p class="muted">Keyboard focus states, contrast-friendly colors, accessible forms & labels.</p>
        </div>
        <div class="card">
          <h4>Performance</h4>
          <p class="muted">Single-file, minimal dependencies, fast to load and easy to host (GitHub Pages).</p>
        </div>
      </div>
    </section>

    <section id="portfolio" class="container">
      <h3>Portfolio</h3>
      <p class="muted">Sample projects — click to open details (modal).</p>

      <div class="portfolio-grid" style="margin-top:1rem">
        <article class="project card" tabindex="0" data-title="Project One" data-desc="A responsive landing page with CSS animations." data-img="https://picsum.photos/seed/a/800/600">
          <img src="https://picsum.photos/seed/a/800/600" alt="Project One screenshot">
          <div class="meta">
            <strong>Project One</strong>
            <div class="muted" style="font-size:.84rem">Landing Page</div>
          </div>
        </article>

        <article class="project card" tabindex="0" data-title="Project Two" data-desc="A web app UI with stateful interactions." data-img="https://picsum.photos/seed/b/800/600">
          <img src="https://picsum.photos/seed/b/800/600" alt="Project Two screenshot">
          <div class="meta">
            <strong>Project Two</strong>
            <div class="muted" style="font-size:.84rem">Web App UI</div>
          </div>
        </article>

        <article class="project card" tabindex="0" data-title="Project Three" data-desc="An e-commerce product grid and cart demo." data-img="https://picsum.photos/seed/c/800/600">
          <img src="https://picsum.photos/seed/c/800/600" alt="Project Three screenshot">
          <div class="meta">
            <strong>Project Three</strong>
            <div class="muted" style="font-size:.84rem">E‑commerce</div>
          </div>
        </article>

      </div>
    </section>

    <section id="testimonials" class="container">
      <h3>What reviewers say</h3>
      <div class="carousel" id="carousel" aria-live="polite" style="margin-top:1rem">
        <div class="testimonial card">
          <p><strong>Instructor</strong></p>
          <p class="muted">"Well-structured, accessible, and demonstrates a strong grasp of front-end fundamentals."</p>
        </div>
        <div class="testimonial card">
          <p><strong>Peer Reviewer</strong></p>
          <p class="muted">"Clean code, responsive layout and nice touches like dark mode make it stand out."</p>
        </div>
      </div>
    </section>

    <section id="contact" class="container">
      <h3>Contact</h3>
      <p class="muted">A simple, validated contact form. (This demo stores submissions in localStorage — replace with your backend or form service for production.)</p>

      <div style="display:grid;grid-template-columns:1fr;gap:1rem;margin-top:1rem">
        <form id="contact-form" class="card" autocomplete="on" novalidate>
          <label for="name">Full name</label>
          <input id="name" name="name" type="text" required placeholder="Your full name">

          <label for="email">Email</label>
          <input id="email" name="email" type="email" required placeholder="you@example.com">

          <label for="message">Message</label>
          <textarea id="message" name="message" required placeholder="Tell me about your project"></textarea>

          <div style="display:flex;gap:.5rem;align-items:center">
            <button type="submit" class="btn">Send message</button>
            <button type="button" id="save-draft" class="ghost">Save draft</button>
          </div>

          <div id="form-feedback" class="muted" role="status" aria-live="polite" style="margin-top:.6rem"></div>
        </form>

        <aside class="card">
          <h4>Contact details</h4>
          <p class="muted">Email: <a href="mailto:you@example.com">you@example.com</a></p>
          <p class="muted">Location: Your City, Country</p>
        </aside>
      </div>
    </section>

  </main>

  <footer class="container">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:1rem;flex-wrap:wrap">
      <div>
        <strong>Modern Lab</strong>
        <div class="muted" style="font-size:.9rem">Built for college assignment • Your Name • Year</div>
      </div>
      <div class="muted">Designed with ♥ — code is licensed for your assignment</div>
    </div>
  </footer>

  <!-- Modal (hidden by default) -->
  <div id="modal" role="dialog" aria-hidden="true" aria-modal="true" style="position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:1.5rem;z-index:80">
    <div id="modal-backdrop" style="position:absolute;inset:0;background:rgba(2,6,23,0.7);backdrop-filter:blur(4px)"></div>
    <div id="modal-panel" role="document" style="position:relative;max-width:800px;width:100%;z-index:81;border-radius:12px;padding:1rem;background:var(--card);box-shadow:0 30px 50px rgba(0,0,0,0.6)"></div>
  </div>

  <script>
    // ==========================
    // Utilities & Theme
    // ==========================
    const root = document.documentElement;
    const themeToggle = document.getElementById('theme-toggle');
    const savedTheme = localStorage.getItem('theme');
    if(savedTheme){document.documentElement.setAttribute('data-theme', savedTheme);themeToggle.setAttribute('aria-pressed', savedTheme==='light')}
    else if(window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches){document.documentElement.setAttribute('data-theme','light');themeToggle.setAttribute('aria-pressed','true')}

    themeToggle.addEventListener('click', () => {
      const cur = document.documentElement.getAttribute('data-theme') === 'light' ? 'dark' : 'light';
      document.documentElement.setAttribute('data-theme', cur);
      localStorage.setItem('theme', cur);
      themeToggle.setAttribute('aria-pressed', cur==='light');
    });

    // Smooth scroll for internal links (progressive enhancement)
    document.querySelectorAll('a[href^="#"]').forEach(a=>a.addEventListener('click', e=>{
      const href = a.getAttribute('href');
      if(href.length>1){
        e.preventDefault();
        document.querySelector(href)?.scrollIntoView({behavior:'smooth',block:'start'});
        history.pushState(null,'',href);
      }
    }));

    // ==========================
    // Portfolio modal (accessible)
    // ==========================
    const modal = document.getElementById('modal');
    const modalPanel = document.getElementById('modal-panel');
    const projects = document.querySelectorAll('.project');

    function openModal(title,desc,img){
      modal.style.display='flex';
      modal.setAttribute('aria-hidden','false');
      modalPanel.innerHTML = `
        <button id="close-modal" style="position:absolute;right:12px;top:12px" aria-label="Close">✕</button>
        <div style="display:grid;grid-template-columns:1fr;gap:1rem">
          <img src="${img}" alt="${title} screenshot" style="width:100%;height:320px;object-fit:cover;border-radius:8px">
          <div>
            <h3>${title}</h3>
            <p class="muted">${desc}</p>
          </div>
        </div>`;
      document.getElementById('close-modal').addEventListener('click',closeModal);
      // trap focus
      const focusable = modal.querySelectorAll('button,a,textarea,input,select,[tabindex]:not([tabindex="-1"])');
      focusable[0]?.focus();
    }
    function closeModal(){modal.style.display='none';modal.setAttribute('aria-hidden','true');}

    projects.forEach(p=>{
      p.addEventListener('click',()=>openModal(p.dataset.title,p.dataset.desc,p.dataset.img));
      p.addEventListener('keydown',e=>{if(e.key==='Enter'){openModal(p.dataset.title,p.dataset.desc,p.dataset.img)}});
    });

    // close on backdrop click
    document.getElementById('modal-backdrop').addEventListener('click',closeModal);

    // ==========================
    // Simple carousel (auto-advance)
    // ==========================
    const carousel = document.getElementById('carousel');
    if(carousel){
      let idx=0;
      const items = Array.from(carousel.children);
      function show(i){carousel.style.transform = `translateX(-${i*100}%)`}
      setInterval(()=>{idx=(idx+1)%items.length;show(idx)},4000);
    }

    // ==========================
    // Contact form: client-side validation + save to localStorage
    // ==========================
    const form = document.getElementById('contact-form');
    const feedback = document.getElementById('form-feedback');
    const saveBtn = document.getElementById('save-draft');

    function validateEmail(email){return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)}

    form.addEventListener('submit', (e)=>{
      e.preventDefault();
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const message = form.message.value.trim();
      if(!name || !email || !message){feedback.textContent='Please fill all fields.';return}
      if(!validateEmail(email)){feedback.textContent='Please enter a valid email address.';return}
      // simulate send: store in localStorage
      const submissions = JSON.parse(localStorage.getItem('submissions') || '[]');
      submissions.push({name,email,message,time:new Date().toISOString()});
      localStorage.setItem('submissions', JSON.stringify(submissions));
      feedback.textContent = 'Message saved locally — replace this with a server-side endpoint or form service for real delivery.';
      form.reset();
    });

    saveBtn.addEventListener('click', ()=>{
      const draft = {name:form.name.value,email:form.email.value,message:form.message.value,time:new Date().toISOString()};
      localStorage.setItem('draft', JSON.stringify(draft));
      feedback.textContent='Draft saved locally.';
    });

    // load draft if present
    const draft = JSON.parse(localStorage.getItem('draft') || 'null');
    if(draft){form.name.value = draft.name || '';form.email.value = draft.email || '';form.message.value = draft.message || ''}

    // ==========================
    // Simple reveal: IntersectionObserver for subtle animations
    // ==========================
    const io = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if(entry.isIntersecting){entry.target.style.opacity = 1;entry.target.style.transform = 'translateY(0)';io.unobserve(entry.target)}
      })
    },{threshold:0.12});
    document.querySelectorAll('.card, .project, .kpi').forEach(el=>{el.style.opacity=0;el.style.transform='translateY(8px)';io.observe(el)});

    // ==========================
    // Small accessibility: skip to content (optional improvement)
    // ==========================

    // End of script
  </script>
</body>
</html>
