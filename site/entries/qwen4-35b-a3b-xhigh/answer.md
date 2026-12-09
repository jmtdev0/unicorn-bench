I'll create a magical unicorn website for you!

**unicorn-website.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Unicornia — All Things Unicorns 🦄</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Quicksand:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --pink: #ff6ec7;
    --purple: #a78bfa;
    --blue: #7dd3fc;
    --mint: #6ee7b7;
    --yellow: #fde047;
    --peach: #fdba74;
    --dark: #3b2d5e;
    --bg: #fdf7ff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Quicksand', sans-serif;
    background: var(--bg);
    color: var(--dark);
    overflow-x: hidden;
  }

  h1, h2, h3 { font-family: 'Baloo 2', cursive; }

  /* ---------- Nav ---------- */
  nav {
    position: sticky;
    top: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 6vw;
    background: rgba(253, 247, 255, 0.85);
    backdrop-filter: blur(10px);
    border-bottom: 2px solid #f3e8ff;
  }

  .logo {
    font-family: 'Baloo 2', cursive;
    font-size: 1.6rem;
    font-weight: 800;
    background: linear-gradient(90deg, var(--pink), var(--purple), var(--blue));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    text-decoration: none;
  }

  nav ul {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  nav a {
    text-decoration: none;
    color: var(--dark);
    font-weight: 600;
    transition: color 0.2s;
  }

  nav a:hover { color: var(--pink); }

  /* ---------- Hero ---------- */
  .hero {
    position: relative;
    text-align: center;
    padding: 7rem 6vw 8rem;
    background: linear-gradient(160deg, #fdf2ff 0%, #ede9fe 40%, #e0f2fe 100%);
    overflow: hidden;
  }

  .hero h1 {
    font-size: clamp(2.8rem, 7vw, 5rem);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 1.2rem;
  }

  .rainbow-text {
    background: linear-gradient(90deg, var(--pink), var(--yellow), var(--mint), var(--blue), var(--purple));
    background-size: 300% auto;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    animation: shimmer 6s linear infinite;
  }

  @keyframes shimmer {
    to { background-position: 300% center; }
  }

  .hero p {
    font-size: 1.25rem;
    max-width: 560px;
    margin: 0 auto 2.5rem;
    color: #5b4a86;
  }

  .hero-emoji {
    font-size: clamp(4rem, 10vw, 7rem);
    display: inline-block;
    animation: float 4s ease-in-out infinite;
    margin-bottom: 1rem;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0) rotate(-4deg); }
    50% { transform: translateY(-18px) rotate(4deg); }
  }

  .btn {
    display: inline-block;
    padding: 0.9rem 2.2rem;
    border-radius: 999px;
    font-family: 'Baloo 2', cursive;
    font-size: 1.1rem;
    font-weight: 700;
    text-decoration: none;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
    border: none;
  }

  .btn-primary {
    background: linear-gradient(90deg, var(--pink), var(--purple));
    color: white;
    box-shadow: 0 6px 20px rgba(167, 139, 250, 0.4);
  }

  .btn-primary:hover { transform: translateY(-3px) scale(1.03); box-shadow: 0 10px 28px rgba(255, 110, 199, 0.45); }

  .btn-secondary {
    background: white;
    color: var(--purple);
    border: 2px solid var(--purple);
    margin-left: 1rem;
  }

  .btn-secondary:hover { transform: translateY(-3px); background: #f5f0ff; }

  /* Sparkles */
  .sparkle {
    position: absolute;
    pointer-events: none;
    animation: twinkle 2.5s ease-in-out infinite;
  }

  @keyframes twinkle {
    0%, 100% { opacity: 0.1; transform: scale(0.6); }
    50% { opacity: 1; transform: scale(1.2); }
  }

  /* ---------- Sections ---------- */
  section { padding: 5rem 6vw; }

  .section-title {
    text-align: center;
    font-size: 2.4rem;
    margin-bottom: 0.5rem;
  }

  .section-sub {
    text-align: center;
    color: #7a6aa8;
    margin-bottom: 3rem;
    font-size: 1.1rem;
  }

  /* ---------- Lore cards ---------- */
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.8rem;
    max-width: 1100px;
    margin: 0 auto;
  }

  .card {
    background: white;
    border-radius: 24px;
    padding: 2rem;
    box-shadow: 0 8px 30px rgba(167, 139, 250, 0.12);
    border: 2px solid transparent;
    transition: transform 0.25s, border-color 0.25s, box-shadow 0.25s;
  }

  .card:hover {
    transform: translateY(-8px);
    border-color: var(--pink);
    box-shadow: 0 14px 40px rgba(255, 110, 199, 0.2);
  }

  .card .icon { font-size: 2.6rem; margin-bottom: 1rem; display: block; }

  .card h3 { font-size: 1.35rem; margin-bottom: 0.6rem; }

  .card p { color: #5b4a86; line-height: 1.6; }

  /* ---------- Rainbow banner ---------- */
  .banner {
    background: linear-gradient(90deg, var(--pink), var(--peach), var(--yellow), var(--mint), var(--blue), var(--purple));
    background-size: 400% auto;
    animation: shimmer 10s linear infinite;
    text-align: center;
    padding: 3.5rem 6vw;
    color: white;
  }

  .banner h2 { font-size: 2rem; text-shadow: 0 2px 12px rgba(0,0,0,0.15); }

  /* ---------- Facts ---------- */
  .facts { background: linear-gradient(180deg, #fff, #f7f2ff); }

  .fact-list {
    max-width: 720px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  .fact {
    display: flex;
    gap: 1.2rem;
    align-items: flex-start;
    background: white;
    border-radius: 18px;
    padding: 1.4rem 1.8rem;
    box-shadow: 0 4px 18px rgba(167, 139, 250, 0.1);
  }

  .fact-num {
    flex-shrink: 0;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--purple), var(--pink));
    color: white;
    font-family: 'Baloo 2', cursive;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .fact p { line-height: 1.6; padding-top: 0.4rem; }

  /* ---------- Signup ---------- */
  .signup {
    text-align: center;
    background: linear-gradient(160deg, #ede9fe, #fce7f3);
  }

  .signup-form {
    display: flex;
    gap: 0.8rem;
    max-width: 460px;
    margin: 0 auto;
    flex-wrap: wrap;
    justify-content: center;
  }

  .signup-form input {
    flex: 1;
    min-width: 220px;
    padding: 0.9rem 1.4rem;
    border-radius: 999px;
    border: 2px solid var(--purple);
    font-family: inherit;
    font-size: 1rem;
    outline: none;
  }

  .signup-form input:focus { border-color: var(--pink); }

  #signup-msg { margin-top: 1rem; font-weight: 600; color: var(--purple); min-height: 1.5em; }

  /* ---------- Footer ---------- */
  footer {
    text-align: center;
    padding: 2.5rem 6vw;
    background: var(--dark);
    color: #d8ccf5;
  }

  footer .rainbow-bar {
    height: 6px;
    background: linear-gradient(90deg, var(--pink), var(--peach), var(--yellow), var(--mint), var(--blue), var(--purple));
    border-radius: 3px;
    margin-bottom: 1.8rem;
  }

  @media (max-width: 640px) {
    nav ul { gap: 1rem; font-size: 0.9rem; }
    .btn-secondary { margin-left: 0; margin-top: 0.8rem; }
  }
</style>
</head>
<body>

<nav>
  <a href="#" class="logo">🦄 Unicornia</a>
  <ul>
    <li><a href="#lore">Lore</a></li>
    <li><a href="#species">Species</a></li>
    <li><a href="#facts">Facts</a></li>
    <li><a href="#signup">Join</a></li>
  </ul>
</nav>

<header class="hero" id="hero">
  <span class="hero-emoji">🦄</span>
  <h1>Welcome to the World of <span class="rainbow-text">Unicorns</span></h1>
  <p>Majestic, mythical, and endlessly sparkly. Discover the legends, lore, and light-hearted wonder of the world's most famous magical creature.</p>
  <a href="#lore" class="btn btn-primary">Explore the Magic</a>
  <a href="#facts" class="btn btn-secondary">Fun Facts</a>
</header>

<section id="lore">
  <h2 class="section-title">✨ Legend & Lore</h2>
  <p class="section-sub">Thousands of years of sparkle across every culture on Earth</p>
  <div class="card-grid">
    <div class="card">
      <span class="icon">📜</span>
      <h3>Ancient Roots</h3>
      <p>Unicorn-like creatures appear in ancient texts, from Greek natural histories to the earliest surviving cuneiform writings — making them one of mythology's oldest residents.</p>
    </div>
    <div class="card">
      <span class="icon">🏰</span>
      <h3>Medieval Tales</h3>
      <p>In medievalEurope, the unicorn was a symbol of purity and grace, said to be tameable only by maidens and to gallop fearlessly through thorny forests.</p>
    </div>
    <div class="card">
      <span class="icon">🌈</span>
      <h3>The Rainbow Legend</h3>
      <p>According to legend, unicorns paint the sky with rainbows — brushing their manes across the heavens at dawn to scatter colors over the world.</p>
    </div>
  </div>
</section>

<div class="banner">
  <h2>"Believe in magic, and magic believes in you." 🌟</h2>
</div>

<section id="species">
  <h2 class="section-title">🗺️ Unicorn Cousins Around the World</h2>
  <p class="section-sub">The unicorn family tree is bigger than you think</p>
  <div class="card-grid">
    <div class="card">
      <span class="icon">🦄</span>
      <h3>European Unicorn</h3>
      <p>The classic single-horned white stallion of European folklore, symbolizing purity, innocence, and power.</p>
    </div>
    <div class="card">
      <span class="icon">🐉</span>
      <h3>Qilin (China)</h3>
      <p>A gentle, scaly horned beast that walks without stepping on grass, appearing only in times of peace and prosperity.</p>
    </div>
    <div class="card">
      <span class="icon">🦌</span>
      <h3>Kirin (Japan)</h3>
      <p>A sacred creature of wind and lightning, said to appear before the birth of great and noble figures.</p>
    </div>
    <div class="card">
      <span class="icon">🐐</span>
      <h3>Monoceros</h3>
      <p>The "one-horned" beast described by ancient Greek writers — part unicorn, part sea-goat, all mystery.</p>
    </div>
  </div>
</section>

<section class="facts" id="facts">
  <h2 class="section-title">💫 Sparkling Fun Facts</h2>
  <p class="section-sub">Because every unicorn deserves a little trivia</p>
  <div class="fact-list">
    <div class="fact"><div class="fact-num">1</div><p>Unicorns have been on coins and national emblems for centuries — including Scotland's royal coat of arms, where the unicorn serves as the supporter on the left.</p></div>
    <div class="fact"><div class="fact-num">2</div><p>The word "unicorn" comes from the Latin <em>unicornis</em>, meaning "one-horn."</p></div>
    <div class="fact"><div class="fact-num">3</div><p>Narwhal tusks were sold in medieval times as "unicorn horns" — sometimes for prices fit for royalty.</p></div>
    <div class="fact"><div class="fact-num">4</div><p>Legend says a unicorn's horn, or "alicorn," was said to purify water and neutralize poison.</p></div>
    <div class="fact"><div class="fact-num">5</div><p>In modern times, National Unicorn Day is celebrated every April 9th. Mark your calendars! 📅</p></div>
  </div>
</section>

<section class="signup" id="signup">
  <h2 class="section-title">🌈 Join the Herd</h2>
  <p class="section-sub">Get weekly doses of unicorn wonder, delivered straight to your inbox</p>
  <form class="signup-form" onsubmit="return handleSignup(event)">
    <input type="email" placeholder="you@rainbowmail.com" required>
    <button type="submit" class="btn btn-primary">Galaxy Go! ✨</button>
  </form>
  <p id="signup-msg"></p>
</section>

<footer>
  <div class="rainbow-bar"></div>
  <p>Made with 💜 and a sprinkle of stardust · Unicornia © 2025</p>
  <p style="margin-top:0.5rem; font-size:0.9rem;">No unicorns were harmed in the making of this website.</p>
</footer>

<script>
  // Scatter twinkling sparkles across the hero
  const hero = document.getElementById('hero');
  const symbols = ['✨', '⭐', '💫', '🌟'];
  for (let i = 0; i < 18; i++) {
    const s = document.createElement('span');
    s.className = 'sparkle';
    s.textContent = symbols[Math.floor(Math.random() * symbols.length)];
    s.style.left = Math.random() * 100 + '%';
    s.style.top = Math.random() * 100 + '%';
    s.style.fontSize = (12 + Math.random() * 22) + 'px';
    s.style.animationDelay = (Math.random() * 2.5) + 's';
    hero.appendChild(s);
  }

  // Fake newsletter handler with a magical confirmation
  function handleSignup(e) {
    e.preventDefault();
    const msg = document.getElementById('signup-msg');
    msg.textContent = '🦄 Welcome to the herd! Check your inbox for a rainbow.';
    e.target.reset();
    return false;
  }
</script>

</body>
</html>
```

Here's what makes this site shine:

- **Animated rainbow hero** — a shimmering gradient headline with a floating, bobbing unicorn and JS-generated twinkling sparkles scattered across the sky
- **Lore section** — cards covering the unicorn's history from ancient texts to medieval tales
- **Species gallery** — unicorn cousins from world folklore (the qilin, kirin, and monoceros)
- **Fun facts list** — including the true story about narwhal tusks and National Unicorn Day (April 9th!)
- **Playful "Join the Herd" signup** with a magical confirmation message
- **Fully responsive** design with a sticky blur nav, hover effects, and a rainbow footer divider

Just save it as an `.html` file and open it in any browser — no dependencies beyond the Google Fonts. Want me to add anything, like a photo gallery, a unicorn "quiz," or dark mode? 🌈