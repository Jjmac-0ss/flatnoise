# flatnoise
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>flatnoise — music production</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,400;9..144,500&display=swap" rel="stylesheet">
<style>

  :root {
    box-sizing: border-box;
    padding-top: env(safe-area-inset-top, 0px);
    padding-bottom: env(safe-area-inset-bottom, 0px);

    --bg: #1b2027;
    --bg-panel: #212832;
    --text: #e8eaec;
    --text-dim: #9fabb5;
    --line: rgba(232, 234, 236, 0.12);
    --accent: #a7c1cc;

    --field-1: radial-gradient(circle at 30% 30%, #5a7180, #33404a 70%);
    --field-2: radial-gradient(circle at 60% 40%, #4d5f6b, #232b34 75%);
    --field-3: radial-gradient(circle at 40% 60%, #8299a3, #4a5c68 70%);
    --field-4: radial-gradient(circle at 50% 50%, #384552, #1c232b 75%);
  }

  html { scroll-padding-top: env(safe-area-inset-top, 0px); }
  *, *::before, *::after { box-sizing: border-box; }

  html, body {
    height: 100%;
    margin: 0;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    font-size: 16px;
    line-height: 1.65;
    -webkit-font-smoothing: antialiased;
  }

  h1, h2, h3, .wordmark {
    font-family: "Fraunces", Georgia, "Times New Roman", serif;
    font-weight: 400;
    letter-spacing: -0.01em;
    margin: 0;
  }

  a { color: inherit; }

  img, svg { max-width: 100%; }

  .wrap {
    max-width: 1080px;
    margin: 0 auto;
    padding: 0 clamp(20px, 5vw, 56px);
  }

  /* ---------- header ---------- */

  header {
    position: sticky;
    top: 0;
    top: env(safe-area-inset-top, 0px);
    z-index: 20;
    background: rgba(27, 32, 39, 0.86);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--line);
  }

  .header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-top: 18px;
    padding-bottom: 18px;
    gap: 24px;
    flex-wrap: wrap;
  }

  .wordmark {
    font-size: 1.35rem;
    text-decoration: none;
    cursor: pointer;
    background: none;
    border: none;
    color: inherit;
    padding: 0;
    font-family: "Fraunces", Georgia, "Times New Roman", serif;
  }

  nav {
    display: flex;
    gap: clamp(16px, 3vw, 32px);
    flex-wrap: wrap;
  }

  nav button {
    -webkit-appearance: none;
    appearance: none;
    background: none;
    border: none;
    font: inherit;
    text-decoration: none;
    font-size: 0.95rem;
    color: var(--text-dim);
    cursor: pointer;
    padding: 4px 2px;
    border-bottom: 1px solid transparent;
    transition: color 0.2s ease, border-color 0.2s ease;
  }

  nav button:hover, nav button:focus-visible { color: var(--text); }
  nav button.active { color: var(--text); border-bottom-color: var(--accent); }
  nav button:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }

  /* ---------- pages ---------- */

  main { display: block; }
  .page { display: none; }
  .page.active { display: block; animation: fade-in 0.5s ease both; }

  @keyframes fade-in {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (prefers-reduced-motion: reduce) {
    .page.active { animation: none; }
  }

  section.block {
    padding: clamp(48px, 8vw, 96px) 0;
    border-bottom: 1px solid var(--line);
  }

  section.block:last-of-type { border-bottom: none; }

  h2 {
    font-size: clamp(1.6rem, 3vw, 2.1rem);
    margin-bottom: 20px;
  }

  p { color: var(--text-dim); max-width: 62ch; }
  p + p { margin-top: 1em; }
  .lede { color: var(--text); font-size: 1.1rem; max-width: 58ch; }

  /* ---------- ambient background (site-wide) ---------- */

  .ambient-bg {
    position: fixed;
    inset: 0;
    z-index: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .field {
    position: absolute;
    filter: blur(90px);
    border-radius: 50%;
    opacity: 0.55;
    mix-blend-mode: screen;
    will-change: transform;
  }

  .field-a { background: var(--field-1); width: 65%; height: 60%; top: -12%; left: -12%; animation: drift-a 46s ease-in-out infinite; }
  .field-b { background: var(--field-3); width: 55%; height: 50%; top: 8%; right: -14%; animation: drift-b 55s ease-in-out infinite; }
  .field-c { background: var(--field-2); width: 55%; height: 50%; bottom: 4%; left: 16%; animation: drift-c 60s ease-in-out infinite; }
  .field-d { background: var(--field-4); width: 65%; height: 55%; bottom: -18%; right: 2%; animation: drift-b 50s ease-in-out infinite reverse; }

  @keyframes drift-a { 0%,100% { transform: translate(0,0); } 50% { transform: translate(3%, 4%); } }
  @keyframes drift-b { 0%,100% { transform: translate(0,0); } 50% { transform: translate(-4%, -3%); } }
  @keyframes drift-c { 0%,100% { transform: translate(0,0); } 50% { transform: translate(2%, -5%); } }

  @media (prefers-reduced-motion: reduce) {
    .field { animation: none; }
  }

  main, footer { position: relative; z-index: 1; }

  /* ---------- hero (home) ---------- */

  .hero {
    position: relative;
    min-height: min(72vh, 620px);
    display: flex;
    align-items: flex-end;
    overflow: hidden;
  }

  .hero-content {
    position: relative;
    z-index: 2;
    padding: clamp(32px, 6vw, 64px) clamp(20px, 5vw, 56px) clamp(40px, 7vw, 72px);
    width: 100%;
    background: linear-gradient(to top, rgba(27,32,39,0.88), rgba(27,32,39,0));
  }

  .hero h1 {
    font-size: clamp(2.4rem, 7vw, 4.2rem);
    max-width: 14ch;
  }

  .hero .lede { margin-top: 18px; }

  /* ---------- lists ---------- */

  .services-list {
    display: grid;
    gap: 40px;
    margin-top: 8px;
  }

  .service {
    border-top: 1px solid var(--line);
    padding-top: 28px;
  }

  .service h3 {
    font-size: 1.25rem;
    font-weight: 400;
    margin-bottom: 10px;
  }

  .process {
    margin-top: 48px;
  }

  .process ol {
    list-style: none;
    margin: 20px 0 0;
    padding: 0;
    display: grid;
    gap: 14px;
  }

  .process li {
    display: grid;
    grid-template-columns: 28px 1fr;
    gap: 14px;
    color: var(--text-dim);
    align-items: baseline;
  }

  .process li span.n {
    color: var(--accent);
    font-family: "Fraunces", serif;
    font-size: 1.05rem;
  }

  /* ---------- contact ---------- */

  .contact-card {
    margin-top: 28px;
    display: grid;
    gap: 24px;
  }

  .contact-item {
    border: 1px solid var(--line);
    border-radius: 3px;
    padding: 22px 24px;
    background: var(--bg-panel);
  }

  .contact-item .role {
    color: var(--text-dim);
    font-size: 0.9rem;
    margin-bottom: 6px;
  }

  .contact-item a {
    font-family: "Fraunces", serif;
    font-size: 1.3rem;
    text-decoration: none;
    border-bottom: 1px solid var(--line);
  }

  .contact-item a:hover, .contact-item a:focus-visible { border-bottom-color: var(--accent); }

  /* ---------- footer ---------- */

  footer {
    padding: 28px clamp(20px, 5vw, 56px) calc(28px + env(safe-area-inset-bottom, 0px));
    color: var(--text-dim);
    font-size: 0.85rem;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    max-width: 1080px;
    margin: 0 auto;
  }

</style>
</head>
<body>

<div class="ambient-bg" aria-hidden="true">
  <div class="field field-a"></div>
  <div class="field field-b"></div>
  <div class="field field-c"></div>
  <div class="field field-d"></div>
</div>

<header>
  <div class="wrap header-inner">
    <button class="wordmark" data-route="home" type="button">flatnoise</button>
    <nav>
      <button data-route="home" type="button">Home</button>
      <button data-route="services" type="button">Services</button>
      <button data-route="about" type="button">About</button>
      <button data-route="contact" type="button">Contact</button>
    </nav>
  </div>
</header>

<main>

  <!-- HOME -->
  <div class="page" data-page="home">
    <div class="hero">
      <div class="hero-content wrap">
        <h1>Records built<br>from silence up.</h1>
        <p class="lede">flatnoise is a production and mixing studio working with artists who'd rather leave space in a record than fill it. We produce, mix, master, and occasionally release our own work.</p>
      </div>
    </div>

    <section class="block wrap">
      <h2>How we work</h2>
      <p>Most of what we do starts with subtraction. A session usually gets better once something leaves it — a layer, a fill, an idea that was only there out of habit. We spend a lot of time listening before we touch anything.</p>
      <p>That approach comes from two places we keep coming back to: Rothko's idea that a few large, patient fields of colour can hold more feeling than a busy canvas, and Eno's idea that a studio is an instrument in its own right, not just a place to document one. Neither of those is a genre. They're just a reminder to leave room in the mix for the take to breathe.</p>
    </section>
  </div>

  <!-- SERVICES -->
  <div class="page" data-page="services">
    <section class="block wrap" style="padding-top: clamp(64px, 10vw, 120px);">
      <h2>Services</h2>
      <p class="lede">Production, mixing, and mastering, taken on individually or as one continuous process from first sketch to final master.</p>

      <div class="services-list">
        <div class="service">
          <h3>Production</h3>
          <p>Arrangement, instrumentation, and sound selection from a demo or a bare idea. We work closely with the artist rather than around them — production here means shaping what's already true about a song, not replacing it.</p>
        </div>
        <div class="service">
          <h3>Mixing &amp; mastering</h3>
          <p>Mixes built for headphones and small speakers first, so they hold up everywhere else. Mastering is treated as the last small adjustment, not a fix for problems that should have been solved earlier.</p>
        </div>
        <div class="service">
          <h3>Sound design &amp; consulting</h3>
          <p>Custom textures, drones, and processed source material for artists, scores, and installations, plus session or gear consulting for studios setting up a similar way of working.</p>
        </div>
      </div>

      <div class="process">
        <h3 style="font-size:1.1rem; font-weight:400; color: var(--text-dim);">A typical project runs in this order</h3>
        <ol>
          <li><span class="n">1</span><span>Listening session — we sit with the demo or reference material with no gear running.</span></li>
          <li><span class="n">2</span><span>Tracking &amp; production — building or refining the arrangement.</span></li>
          <li><span class="n">3</span><span>Mixing — usually two to three passes, with notes from the artist between each.</span></li>
          <li><span class="n">4</span><span>Mastering — a final, deliberately light pass for playback consistency.</span></li>
        </ol>
      </div>
    </section>
  </div>

  <!-- ABOUT -->
  <div class="page" data-page="about">
    <section class="block wrap" style="padding-top: clamp(64px, 10vw, 120px);">
      <h2>About</h2>
      <p class="lede">flatnoise was started by producer and engineer J. Mac, out of a frustration with records that mistake density for depth.</p>
      <p>The name is meant literally: noise flattened down to something you can sit inside rather than react to. Every project that comes through the studio gets asked the same question first — what does this song actually need, and what's just decoration left over from a reference track?</p>
      <p>We work with independent artists, small labels, and the occasional film or installation project that needs sound rather than music. If that sounds like your project, get in touch — we'd rather have a short call than a long brief.</p>
    </section>
  </div>

  <!-- CONTACT -->
  <div class="page" data-page="contact">
    <section class="block wrap" style="padding-top: clamp(64px, 10vw, 120px);">
      <h2>Contact</h2>
      <p class="lede">Get in touch about a project, a mix, or just to talk shop.</p>

      <div class="contact-card">
        <div class="contact-item">
          <div class="role">General enquiries</div>
          <a href="mailto:info@flatnoise.uk">info@flatnoise.uk</a>
        </div>
        <div class="contact-item">
          <div class="role">J. Mac, direct</div>
          <a href="mailto:jmac@flatnoise.uk">jmac@flatnoise.uk</a>
        </div>
      </div>
    </section>
  </div>

</main>

<footer>
  <span>flatnoise</span>
  <span>&copy; 2026</span>
</footer>

<script>
  (function () {
    var pages = document.querySelectorAll('.page');
    var navButtons = document.querySelectorAll('nav button, .wordmark');
    var valid = Array.prototype.map.call(pages, function (p) { return p.getAttribute('data-page'); });

    function showPage(name) {
      if (valid.indexOf(name) === -1) name = 'home';

      pages.forEach(function (p) {
        p.classList.toggle('active', p.getAttribute('data-page') === name);
      });
      navButtons.forEach(function (b) {
        b.classList.toggle('active', b.getAttribute('data-route') === name);
      });
      window.scrollTo(0, 0);
    }

    navButtons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var name = btn.getAttribute('data-route');
        showPage(name);
        try {
          history.pushState(null, '', '#' + name);
        } catch (e) {
          window.location.hash = name;
        }
      });
    });

    window.addEventListener('popstate', function () {
      var hash = (window.location.hash || '#home').replace('#', '');
      showPage(hash);
    });

    window.addEventListener('hashchange', function () {
      var hash = (window.location.hash || '#home').replace('#', '');
      showPage(hash);
    });

    // initial load: honor a direct link like #services
    showPage((window.location.hash || '#home').replace('#', ''));
  })();
</script>

</body>
</html>
