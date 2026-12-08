# Unicornia 🦄

Here's a complete, self-contained unicorn website — save it as `index.html` and open it in any browser. It includes animated sparkles, a twinkling starfield, magic facts, mythical unicorn lore, and an interactive "Magic Oracle":

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Unicornia — the most magical corner of the internet. All things unicorns: lore, facts, and magic.">
<title>Unicornia 🦄 | The Most Magical Corner of the Internet</title>
<style>
  :root {
    --bg1: #150726;
    --bg2: #2d1b4e;
    --purple: #9d4edd;
    --pink: #ff6ec7;
    --lavender: #c77dff;
    --sky: #7de2ff;
    --gold: #ffd700;
    --text: #f3eaff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    color: var(--text);
    background: linear-gradient(160deg, var(--bg1), var(--bg2) 60%, #3d1f63);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ---------- Starfield ---------- */
  .stars { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
  .stars span {
    position: absolute;
    width: var(--size, 2px);
    height: var(--size, 2px);
    background: #fff;
    border-radius: 50%;
    animation: twinkle 3s infinite ease-in-out;
  }
  @keyframes twinkle {
    0%, 100% { opacity: 0.15; }
    50% { opacity: 0.9; }
  }

  /* ---------- Nav ---------- */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    flex-wrap: wrap; gap: 0.5rem;
    padding: 0.8rem 1.5rem;
    background: rgba(21, 7, 38, 0.75);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid rgba(199, 125, 255, 0.25);
  }
  .logo { font-size: 1.4rem; font-weight: 800; letter-spacing: 1px; }
  .logo span {
    background: linear-gradient(90deg, var(--pink), var(--lavender), var(--sky));
    -webkit-background-clip: text; background-clip: text; color: transparent;
  }
  nav ul { display: flex; gap: 1.2rem; list-style: none; flex-wrap: wrap; }
  nav a { color: var(--text); text-decoration: none; font-weight: 600; transition: color .25s; }
  nav a:hover { color: var(--pink); }

  /* ---------- Hero ---------- */
  .hero {
    position: relative; z-index: 1;
    min-height: 100vh;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    text-align: center; padding: 6rem 1.5rem 3rem;
  }
  .hero-unicorn {
    font-size: clamp(5rem, 14vw, 9rem);
    filter: drop-shadow(0 0 25px rgba(255, 110, 199, 0.8));
    animation: float 4s ease-in-out infinite;
  }
  @keyframes float {
    0%, 100% { transform: translateY(0) rotate(-3deg); }
    50% { transform: translateY(-22px) rotate(3deg); }
  }
  h1 {
    font-size: clamp(2.6rem, 8vw, 5rem);
    font-weight: 900; letter-spacing: 2px; margin: 0.5rem 0;
    background: linear-gradient(90deg, var(--pink), var(--lavender), var(--sky), var(--pink));
    background-size: 300% auto;
    -webkit-background-clip: text; background-clip: text; color: transparent;
    animation: shimmer 6s linear infinite;
  }
  @keyframes shimmer { to { background-position: 300% center; } }
  .tagline { font-size: 1.25rem; color: var(--lavender); max-width: 600px; margin-bottom: 2rem; }

  .btn {
    display: inline-block; margin: 0.4rem; padding: 0.85rem 2rem;
    border-radius: 999px; font-weight: 700; font-size: 1rem;
    text-decoration: none; color: #fff; cursor: pointer; border: none;
    background: linear-gradient(90deg, var(--purple), var(--pink));
    box-shadow: 0 4px 20px rgba(157, 78, 221, 0.5);
    transition: transform .2s, box-shadow .2s;
  }
  .btn:hover { transform: translateY(-3px) scale(1.04); box-shadow: 0 8px 28px rgba(255, 110, 199, 0.6); }
  .btn-alt { background: linear-gradient(90deg, #1982c4, #06d6a0); }

  /* ---------- Sections ---------- */
  section { position: relative; z-index: 1; padding: 5rem 1.5rem; max-width: 1100px; margin: 0 auto; }
  h2 {
    text-align: center; font-size: 2.2rem; margin-bottom: 0.5rem;
    color: var(--gold); text-shadow: 0 0 18px rgba(255, 215, 0, 0.4);
  }
  .section-sub { text-align: center; color: var(--lavender); margin-bottom: 2.5rem; }
  .divider {
    height: 4px; border-radius: 4px; max-width: 1100px; margin: 0 auto;
    background: linear-gradient(90deg, #ff595e, #ff9f1c, #ffca3a, #8ac926, #06d6a0, #1982c4, #6a4c93);
  }

  .lore p { max-width: 780px; margin: 0 auto 1.2rem; line-height: 1.8; font-size: 1.05rem; }
  .lore em { color: var(--pink); }

  /* ---------- Cards ---------- */
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; }
  .card {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(199, 125, 255, 0.3);
    border-radius: 18px; padding: 1.8rem;
    transition: transform .3s, box-shadow .3s, border-color .3s;
  }
  .card:hover {
    transform: translateY(-8px);
    border-color: var(--pink);
    box-shadow: 0 12px 30px rgba(255, 110, 199, 0.25);
  }
  .card .icon { font-size: 2.2rem; margin-bottom: 0.8rem; display: block; }
  .card h3 { color: var(--sky); margin-bottom: 0.6rem; }
  .card p { line-height: 1.65; font-size: 0.98rem; }

  /* ---------- Oracle ---------- */
  .oracle-box {
    text-align: center;
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 215, 0, 0.4);
    border-radius: 22px; padding: 3rem 1.5rem;
  }
  #oracleText {
    display: block; min-height: 3.5rem; margin-top: 1.5rem;
    font-size: 1.3rem; font-style: italic; color: var(--gold);
  }
  .pop { animation: pop .5s ease; }
  @keyframes pop {
    0% { transform: scale(0.7); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  /* ---------- Footer ---------- */
  footer {
    position: relative; z-index: 1; text-align: center;
    padding: 2.5rem 1.5rem; color: var(--lavender);
    border-top: 1px solid rgba(199, 125, 255, 0.25);
  }
  footer p { margin: 0.3rem 0; }

  /* ---------- Sparkles & reveal ---------- */
  .sparkle {
    position: fixed; pointer-events: none; z-index: 9999;
    font-size: 1.2rem;
    animation: sparkleFloat 1s ease-out forwards;
  }
  @keyframes sparkleFloat {
    0%   { transform: translate(-50%, -50%) scale(0); opacity: 1; }
    100% { transform: translate(calc(-50% + var(--dx, 0px)), calc(-50% - 70px)) scale(1.4); opacity: 0; }
  }
  .reveal { opacity: 0; transform: translateY(30px); transition: opacity .7s, transform .7s; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    .reveal { opacity: 1; transform: none; }
  }
</style>
</head>
<body>

<div class="stars"></div>

<nav>
  <div class="logo">🦄 <span>Unicornia</span></div>
  <ul>
    <li><a href="#legend">The Legend</a></li>
    <li><a href="#facts">Fun Facts</a></li>
    <li><a href="#kinds">Kinds of Unicorns</a></li>
    <li><a href="#oracle">Magic Oracle</a></li>
  </ul>
</nav>

<header class="hero">
  <div class="hero-unicorn">🦄</div>
  <h1>Unicornia</h1>
  <p class="tagline">Welcome to the most magical corner of the internet — a shrine to horned horses, rainbows, and wonder.</p>
  <div>
    <a href="#legend" class="btn">Explore the Magic</a>
    <a href="#oracle" class="btn btn-alt">✨ Summon a Blessing</a>
  </div>
</header>

<div class="divider"></div>

<section id="legend" class="lore reveal">
  <h2>📜 The Legend</h2>
  <p class="section-sub">One horn. Two thousand years of mystery.</p>
  <p>Unicorns are among the oldest creatures in human imagination. Ancient Greek writers described
  one-horned beasts roaming the wilds of India as early as the <em>4th century BC</em>, and medieval
  bestiaries painted them as fierce, untamable creatures of pure white — so powerful that no hunter
  could catch one.</p>
  <p>Legend says only a <em>maiden</em> could tame a unicorn: the wild beast would lay its head in her
  lap, and only then would it surrender. That's why the unicorn became a symbol of purity, grace, and
  impossible things made real.</p>
  <p>From the royal coat of arms of Scotland to two breathtaking medieval tapestries that still survive
  today, the unicorn has galloped through history — and it's not slowing down.</p>
</section>

<div class="divider"></div>

<section id="facts" class="reveal">
  <h2>✨ Fun Facts</h2>
  <p class="section-sub">True magic, no glitter required.</p>
  <div class="grid">
    <div class="card"><span class="icon">🏴󠁧󠁢󠁳󠁣󠁴󠁿</span><h3>Scotland's National Animal</h3>
      <p>Scotland chose the unicorn as its national animal in the 15th century — a creature so pure and fierce it could never be tamed. It still stands beside the lion on the royal coat of arms.</p></div>
    <div class="card"><span class="icon">📜</span><h3>Very Old Gossip</h3>
      <p>The earliest written unicorn descriptions come from ancient Greek authors around 400 BC, describing one-horned wild asses said to live in distant India.</p></div>
    <div class="card"><span class="icon">🎉</span><h3>National Unicorn Day</h3>
      <p>April 9th is officially National Unicorn Day. Celebrate by believing one impossible thing.</p></div>
    <div class="card"><span class="icon">🧪</span><h3>The Great Horn Scam</h3>
      <p>Medieval kings paid fortunes for "alicorn" horns, believed to cure poison. Narwhal tusks were sold as genuine — the world's first great unicorn scam.</p></div>
    <div class="card"><span class="icon">🔤</span><h3>It's All in the Name</h3>
      <p>"Unicorn" comes from the Latin <em>unicornis</em>: <em>uni-</em> (one) + <em>cornu</em> (horn). Simple, elegant, one-horned.</p></div>
    <div class="card"><span class="icon">🧵</span><h3>Famous Tapestries</h3>
      <p>Two medieval unicorn tapestries survive: <em>The Lady and the Unicorn</em> in Paris and <em>The Unicorn Is in Captivity</em> in New York. Hunt for the hidden secrets woven into them.</p></div>
  </div>
</section>

<div class="divider"></div>

<section id="kinds" class="reveal">
  <h2>🌈 Kinds of Unicorns</h2>
  <p class="section-sub">A field guide to the horned family.</p>
  <div class="grid">
    <div class="card"><span class="icon">🦁</span><h3>Karkadann</h3>
      <p>The fierce unicorn of Persian legend — a swashbuckling beast said to challenge elephants and fear nothing. The "original" ancestor of many unicorn tales.</p></div>
    <div class="card"><span class="icon">🏛️</span><h3>Monoceros</h3>
      <p>Ancient Greece's "one-horned one," described by classical writers as a fast, aggressive wild beast of India. Science borrowed its name for a constellation.</p></div>
    <div class="card"><span class="icon">🐉</span><h3>Qilin (Kirin)</h3>
      <p>East Asia's gentle, horned sage, often translated as "unicorn." Said to appear only where peace is coming, and never to step on grass.</p></div>
    <div class="card"><span class="icon">🪽</span><h3>Alicorn</h3>
      <p>The modern favorite: unicorn meets pegasus. Wings <em>and</em> horn — because magic should never choose just one superpower.</p></div>
  </div>
</section>

<div class="divider"></div>

<section id="oracle" class="reveal">
  <h2>🔮 The Magic Oracle</h2>
  <p class="section-sub">Ask the unicorns for a blessing.</p>
  <div class="oracle-box">
    <button class="btn" onclick="summon()">✨ Summon Wisdom ✨</button>
    <span id="oracleText">The unicorns are listening...</span>
  </div>
</section>

<footer>
  <p>Made with ✨ and pure magic · Unicornia © 2025</p>
  <p>No unicorns were harmed in the making of this website. They wouldn't stay still long enough to check.</p>
</footer>

<script>
  /* ---------- Twinkling starfield ---------- */
  const starField = document.querySelector('.stars');
  for (let i = 0; i < 90; i++) {
    const star = document.createElement('span');
    star.style.left = Math.random() * 100 + '%';
    star.style.top = Math.random() * 100 + '%';
    star.style.animationDelay = (Math.random() * 3) + 's';
    star.style.setProperty('--size', (Math.random() * 2 + 1) + 'px');
    starField.appendChild(star);
  }

  /* ---------- Click sparkles ---------- */
  const sparkles = ['✨', '⭐', '💖', '🌟'];
  document.addEventListener('click', e => {
    for (let i = 0; i < 3; i++) {
      const s = document.createElement('div');
      s.className = 'sparkle';
      s.textContent = sparkles[Math.floor(Math.random() * sparkles.length)];
      s.style.left = e.clientX + 'px';
      s.style.top = e.clientY + 'px';
      s.style.setProperty('--dx', (Math.random() * 80 - 40) + 'px');
      s.style.animationDelay = (i * 0.08) + 's';
      document.body.appendChild(s);
      setTimeout(() => s.remove(), 1400);
    }
  });

  /* ---------- Magic Oracle ---------- */
  const oracles = [
    "A rainbow just arched over your path — good fortune follows. 🌈",
    "The unicorns say: drink water and be kind to yourself today. 💧",
    "Your inner sparkle is unstoppable. Keep shining. ✨",
    "A magical friend is closer than you think. 🦄",
    "Your lucky color today is lavender. Wear it proudly. 💜",
    "The horn of magic points toward adventure — say yes to something new. 🌟",
    "Somewhere, a unicorn is thinking about you. It's a good unicorn. 💖",
    "Believe in one impossible thing today. 🌠",
    "Trouble can't pass through you — you glow too brightly. ✨",
    "Today is a perfect day for riding rainbows. 🌈",
    "The moon noticed your kindness and took notes. 🌙",
    "Pure heart detected. Access to magic: granted. 🔓"
  ];

  function summon() {
    const box = document.getElementById('oracleText');
    box.classList.remove('pop');
    void box.offsetWidth; // restart animation
    box.textContent = oracles[Math.floor(Math.random() * oracles.length)];
    box.classList.add('pop');
  }

  /* ---------- Scroll reveal ---------- */
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) entry.target.classList.add('visible');
    });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>

</body>
</html>
```

**Features included:**
- 🌌 **Twinkling starfield** background generated with JavaScript
- ✨ **Click sparkles** — every click anywhere on the page bursts into sparkles
- 🦄 **Floating, glowing unicorn** with an animated gradient shimmer title
- 📜 **Lore & facts sections** with real unicorn history (Scotland's national animal, medieval bestiaries, the alicorn scam...)
- 🔮 **Magic Oracle** — a button that dispenses random unicorn blessings
- 📱 **Fully responsive** with scroll-reveal animations and `prefers-reduced-motion` support for accessibility

Want me to add anything — a gallery, a "create your own unicorn" generator, sound effects, or a dark/light "twilight" toggle?