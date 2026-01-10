<!-- =========================
     PORTFOLIO — GITHUB PAGES
     ========================= -->

<style>
:root {
  --bg: #0e1116;
  --card: #151a21;
  --text: #e6e6e6;
  --muted: #9aa4b2;
  --accent: #5da9ff;
  --border: #232a36;
  --radius: 14px;
  --gap: 1.5rem;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
}

body {
  background: var(--bg);
  color: var(--text);
  margin: 0;
  padding: 2rem;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

p.subtitle {
  color: var(--muted);
  max-width: 720px;
  margin-bottom: 2rem;
}

.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.filter-btn {
  border: 1px solid var(--border);
  background: transparent;
  color: var(--text);
  padding: 0.4rem 0.8rem;
  border-radius: 999px;
  cursor: pointer;
  font-size: 0.85rem;
}

.filter-btn.active {
  background: var(--accent);
  color: #000;
  border-color: var(--accent);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: var(--gap);
}

.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 1.2rem;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.card h3 {
  margin: 0;
  font-size: 1.25rem;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.4rem;
}

.gallery img {
  width: 100%;
  border-radius: 8px;
  object-fit: cover;
}

.description {
  font-size: 0.9rem;
  color: var(--muted);
}

.tools, .tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.badge {
  font-size: 0.75rem;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  background: #1e2633;
  color: var(--text);
}

.tags .badge {
  background: transparent;
  border: 1px solid var(--border);
}

.private-note {
  font-size: 0.75rem;
  color: var(--muted);
  margin-top: auto;
}
</style>

<h1>Spielplatz</h1>
<p class="subtitle">
Selected projects from private repositories.  
Focus areas include product engineering, data, ML, and developer tooling.
</p>

<div class="filters">
  <button class="filter-btn active" data-filter="all">All</button>
  <button class="filter-btn" data-filter="frontend">Frontend</button>
  <button class="filter-btn" data-filter="backend">Backend</button>
  <button class="filter-btn" data-filter="ml">ML</button>
  <button class="filter-btn" data-filter="data">Data</button>
  <button class="filter-btn" data-filter="infra">Infrastructure</button>
</div>

<div class="grid">

  <!-- ================= PROJECT ================= -->
  <div class="card" data-tags="frontend backend">
    <h3>Ral Window Simulator</h3>

    <div class="gallery">
      <img src="assets/project1-1.png" alt="">
      <img src="assets/project1-2.png" alt="">
      <img src="assets/project1-3.png" alt="">
    </div>

    <div class="description">
      Comparing results of OpenCV and different ML models in changing house exterior elements' colors using RAL color codes.
    </div>

    <div class="tools">
      <span class="badge">Streamlit</span>
      <span class="badge">Python</span>
      <span class="badge">OpenCV</span>
      <span class="badge">AI</span>
    </div>

    <div class="tags">
      <span class="badge">AI</span>
      <span class="badge">Python</span>
    </div>

    <div class="private-note">
      Private repository · Code available on request
    </div>
  </div>

  <!-- ================= PROJECT ================= -->
  <div class="card" data-tags="ml data">
    <h3>mukiz</h3>

    <div class="gallery">
      <img src="assets/project2-1.png" alt="">
      <img src="assets/project2-2.png" alt="">
      <img src="assets/project2-3.png" alt="">
    </div>

    <div class="description">
      A fitness app that focuses on muscle visualization for focused creation of training plans.
    </div>

    <div class="tools">
      <span class="badge">Ruby on Rails</span>
      <span class="badge">Hotwire</span>
    </div>

    <div class="tags">
      <span class="badge">ETL</span>


  <!-- ================= PROJECT ================= -->
  <div class="card" data-tags="ml data">
    <h3>Models in the ring</h3>

    <div class="gallery">
      <img src="assets/project2-1.png" alt="">
      <img src="assets/project2-2.png" alt="">
      <img src="assets/project2-3.png" alt="">
    </div>

    <div class="description">
      Side-by-side comparison of local Ollama models, as a prep for fine-tuning.
    </div>

    <div class="tools">
      <span class="badge">Python</span>
      <span class="badge">Streamlit</span>
    </div>

    <div class="tags">
      <span class="badge">ML</span>
      <span class="badge">Ollama</span>
