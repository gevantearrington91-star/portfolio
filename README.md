<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Gevant Earrington — Portfolio</title>
  <link rel="stylesheet" href="styles.css" />
  <meta name="description" content="Portfolio — Gevant Earrington (placeholder)" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <h1 class="logo">Gevant Arrington</h1>
      <nav class="main-nav">
        <a href="#home">Home</a>
        <a href="#projects">Projects</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main id="home" class="container">
    <section class="hero">
      <h2>Hello — I'm Gevant</h2>
      <p class="lead">Aspiring data professional. Welcome to my portfolio — work coming soon.</p>
      <a class="cta" href="#projects">View Projects</a>
    </section>

    <section id="projects" class="projects">
      <h3>Projects</h3>
      <div class="grid">
        <article class="card">
          <h4>SQL Project</h4>
          <p class="tag coming">Coming Soon</p>
          <p class="card-desc">Placeholder for SQL-focused project (data modeling, queries, and optimization).</p>
          <button disabled class="btn-disabled">Not Ready</button>
        </article>

        <article class="card">
          <h4>Capstone Project</h4>
          <p class="tag coming">Coming Soon</p>
          <p class="card-desc">Placeholder for capstone project showcasing end-to-end solution.</p>
          <button disabled class="btn-disabled">Not Ready</button>
        </article>

        <article class="card">
          <h4>Excel Project</h4>
          <p class="tag coming">Coming Soon</p>
          <p class="card-desc">Placeholder for Excel / reporting project (pivot tables, dashboards).</p>
          <button disabled class="btn-disabled">Not Ready</button>
        </article>
      </div>
    </section>

    <section id="about" class="about">
      <h3>About Me</h3>
      <div class="about-grid">
        <img src="https://via.placeholder.com/240x240.png?text=Your+Headshot" alt="Headshot placeholder" class="headshot">
        <div class="bio">
          <h4>Gevant Earrington</h4>
          <p>Hello — I'm Gevant, an aspiring data professional currently building projects in SQL, Excel, and a capstone portfolio. This site is a placeholder while I complete my coursework and projects. I'll update this portfolio with real projects, code samples, and writeups soon.</p>
          <p><strong>Skills (placeholder):</strong> SQL, Excel, basic data cleaning, visualization, problem solving.</p>
        </div>
      </div>
    </section>

    <section id="contact" class="contact">
      <h3>Contact</h3>
      <p>If you'd like to get in touch, find me on LinkedIn or send an email.</p>
      <ul class="contact-list">
        <li>LinkedIn: <a href="https://www.linkedin.com/in/your-linkedin-username" target="_blank" rel="noopener">https://www.linkedin.com/in/your-linkedin-username</a></li>
        <li>Email: <a href="mailto:yourname@example.com">yourname@example.com</a></li>
      </ul>
      <p class="notes">Replace the LinkedIn URL and email above with your real contact details.</p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> Gevant Earrington — Portfolio (placeholder)</p>
    </div>
  </footer>

  <script>
    // small script for dynamic year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
  /* Basic, clean styling for the portfolio homepage */
:root{
  --bg:#f8fafc;
  --card:#ffffff;
  --accent:#0b6cff;
  --muted:#6b7280;
  --radius:10px;
  --container-width:1000px;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#0f172a;line-height:1.5}
.container{max-width:var(--container-width);margin:0 auto;padding:32px}
.header-inner{display:flex;align-items:center;justify-content:space-between}
.site-header{background:#fff;border-bottom:1px solid #e6eef8;position:sticky;top:0;z-index:10}
.logo{margin:0;font-size:1.25rem;padding:16px 0}
.main-nav a{margin-left:18px;color:var(--muted);text-decoration:none;font-weight:600}
.main-nav a:hover{color:var(--accent)}

.hero{padding:48px 0;text-align:center}
.hero h2{font-size:2rem;margin:0 0 10px}
.lead{color:var(--muted);margin-bottom:18px}
.cta{display:inline-block;background:var(--accent);color:#fff;padding:10px 18px;border-radius:8px;text-decoration:none}

.projects{margin-top:32px}
.projects h3{margin-bottom:12px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
.card{background:var(--card);padding:20px;border-radius:var(--radius);box-shadow:0 6px 18px rgba(15,23,42,0.06)}
.card h4{margin:0 0 8px}
.tag.coming{display:inline-block;background:#fff4e5;color:#a05400;padding:6px 10px;border-radius:999px;font-weight:700;margin-bottom:8px}
.card-desc{color:var(--muted);margin-bottom:12px}
.btn-disabled{background:#f1f5f9;border:none;color:var(--muted);padding:8px 12px;border-radius:8px;cursor:not-allowed}

.about{margin-top:40px}
.about-grid{display:grid;grid-template-columns:240px 1fr;gap:20px;align-items:center}
.headshot{width:100%;height:auto;border-radius:10px;border:4px solid #fff;box-shadow:0 8px 30px rgba(2,6,23,0.08)}
.bio h4{margin:0 0 6px}
.contact{margin-top:36px}
.contact-list{list-style:none;padding:0;color:var(--muted)}
.contact-list li{margin-bottom:6px}
.notes{color:var(--muted);font-size:0.9rem;margin-top:6px}

.site-footer{padding:18px 0;text-align:center;color:var(--muted);border-top:1px solid #e6eef8;margin-top:40px}

/* responsive */
@media (max-width:720px){
  .about-grid{grid-template-columns:1fr; text-align:center}
  .main-nav{display:none}
  .container{padding:20px}
}
</body>
</html>
