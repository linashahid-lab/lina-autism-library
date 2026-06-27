<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Lina's Autism & Inclusion Library</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <header class="topbar">
    <nav class="nav">
      <a class="brand" href="index.html"><span>∞</span>Lina's Autism Library</a>
      <div class="links">
        <a href="#library">Essays</a>
        <a href="about.html">About</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-inner">
      <div>
        <h1>Autism, inclusion & special education resources</h1>
        <p>A colourful public library sharing university research, teaching ideas and practical reflections about autism, disability, inclusion, sensory needs, dyslexia and educational support.</p>
        <div class="cta">
          <a class="btn" href="#library">Browse essays</a>
          <a class="btn secondary" href="about.html">About Lina</a>
        </div>
      </div>
      <div class="rainbow-card">
        <div class="rainbow">🌈</div>
        <h2>Essay Library</h2>
        <p>Explore articles adapted from university assignments, organised for teachers, parents, support workers and students.</p>
      </div>
    </div>
  </section>

  <main>
    <section class="wrap">
      <h2 class="section-title">Popular topics</h2>
      <p class="sub">The library focuses on inclusive education and practical autism, dyslexia and learning support strategies.</p>
      <div class="grid">
        <div class="card">
          <div class="emoji">🧩</div>
          <h3>Autism support</h3>
          <p>Communication, anxiety, sensory needs, routines and social interaction.</p>
        </div>
        <div class="card">
          <div class="emoji">🏫</div>
          <h3>Inclusive classrooms</h3>
          <p>Flexible classrooms, differentiation, curriculum access and belonging.</p>
        </div>
        <div class="card">
          <div class="emoji">🤝</div>
          <h3>Allied health</h3>
          <p>Working with speech therapists, occupational therapists, families and schools.</p>
        </div>
      </div>
    </section>

    <section class="wrap" id="library">
      <h2 class="section-title">Essay library</h2>
      <p class="sub">Search the essays below.</p>
      <input id="search" class="searchbox" placeholder="Search autism, dyslexia, sensory, inclusion, behaviour, IEP...">

      <div class="essay-list" id="essayList">
        <a class="essay-row" data-title="case study autism contemporary practices support needs anxiety sensory strategies inclusive teaching approaches" href="essays/case-study-autism-contemporary-practices.html">
          <h3>Case Study: Autism Contemporary Practices</h3>
          <p>Support needs, anxiety, sensory strategies and inclusive teaching approaches.</p>
          <span class="tag">Read essay</span>
        </a>

        <a class="essay-row" data-title="educational experiences autism reflection key issues pedagogy practice supporting autistic learners" href="essays/educational-experiences-autism.html">
          <h3>Educational Experiences and Autism</h3>
          <p>A reflection on key issues, pedagogy and practice for supporting autistic learners.</p>
          <span class="tag">Read essay</span>
        </a>

        <a class="essay-row" data-title="inclusive classrooms best practice accessibility allied health whole school support" href="essays/inclusive-classrooms-best-practice.html">
          <h3>Inclusive Classrooms and Best Practice</h3>
          <p>Accessibility, allied health, inclusive classrooms and whole-school support.</p>
          <span class="tag">Read essay</span>
        </a>

        <a class="essay-row" data-title="dyslexia person first approach inclusive practices learning differences literacy support educational adjustments" href="essays/dyslexia-support-strategies.html">
          <h3>Dyslexia: Person First Approach and Inclusive Practices</h3>
          <p>Supporting learners with dyslexia through inclusive teaching, literacy support and educational adjustments.</p>
          <span class="tag">Read essay</span>
        </a>
      </div>
    </section>

    <section class="wrap" id="contact">
      <div class="card">
        <h2>Contact / future page</h2>
        <p>This can later become your contact page, tutoring page, or professional profile page.</p>
        <p class="small">Before publishing publicly, check that essays do not include student numbers, lecturer comments, private case details, school names, or anything you do not want online.</p>
      </div>
    </section>
  </main>

  <footer class="footer">© Lina Shahid • Built as a static website ready for free hosting</footer>

  <script>
    const s = document.getElementById('search');
    const rows = [...document.querySelectorAll('.essay-row')];
    s.addEventListener('input', () => {
      const q = s.value.toLowerCase();
      rows.forEach(r => r.style.display = r.dataset.title.includes(q) ? 'block' : 'none');
    });
  </script>
</body>
</html>
