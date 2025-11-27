<script>
  let heroImage = "/portada.avif";
</script>

<section class="welcome-matador">
  <div class="hero-background"></div>

  <div class="hero-content">
    <h2 class="title-script">Welcome</h2>
    <h1 class="title-main">EL MATADOR</h1>
    <div class="divider-lines">
      <span class="line"></span>
      <span class="line"></span>
    </div>
    <p class="subtitle">FOOD TO DIE FOR</p>
  </div>
</section>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&family=Great+Vibes&family=Lora:wght@400;500&display=swap');

  :root {
    --dark: rgb(27, 26, 26);
    --gold: #d4af37;
    --red: #991b1b;
    --white: #ffffff;

    --font-title: 'Playfair Display', serif;
    --font-body: 'Montserrat', sans-serif;
  }

  /* Body y html sin márgenes ni padding */
  :global(body) {
    margin: 0;
    padding: 0;
    height: 100%;
    width: 100%;
    overflow-x: hidden;
  }

  :global(html) {
    margin: 0;
    padding: 0;
    overflow-x: hidden;
  }

  /* Contenedor hero fullscreen sin padding */
  .welcome-matador {
    position: relative;
    width: 100%;
    height: 100vh; 
    margin: 0;
    padding: 0;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
  }

  .hero-background {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
    background-image: url("/portada.avif");
    background-size: cover; 
    background-position: center;
    background-repeat: no-repeat;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Overlay oscuro */
  .hero-background::after {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.7);
  }

  .hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    color: var(--white);
    width: 100%;
    max-width: 800px;
    padding: 0;
    margin: 0;
  }

  .title-script {
    font-family: 'Great Vibes', cursive;
    font-size: 5.5rem;
    font-weight: 400;
    color: var(--gold);
    margin: 0;
    padding: 0;
    line-height: 1;
    text-shadow: 2px 2px 10px rgba(0,0,0,0.6);
  }

  .title-main {
    font-family: var(--font-title);
    font-size: 4rem;
    font-weight: 800;
    letter-spacing: 0.3em;
    color: var(--white);
    margin: -10px 0 20px 0;
    padding: 0;
    text-shadow: 2px 2px 12px rgba(0,0,0,0.8);
  }

  .divider-lines {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
    margin: 25px 0;
    padding: 0;
  }

  .line {
    width: 80px;
    height: 1px;
    background-color: rgba(255,255,255,0.6);
  }

  .subtitle {
    font-family: var(--font-body);
    font-size: 1rem;
    font-weight: 300;
    letter-spacing: 0.4em;
    color: rgba(255,255,255,0.9);
    margin: 0;
    padding: 0;
    text-shadow: 1px 1px 6px rgba(0,0,0,0.6);
  }

  /* Responsive */
  @media (max-width: 1024px) {
    .title-script { font-size: 4.5rem; }
    .title-main { font-size: 3rem; letter-spacing: 0.25em; }
  }
  @media (max-width: 768px) {
    .title-script { font-size: 4rem; }
    .title-main { font-size: 2.5rem; letter-spacing: 0.2em; }
    .subtitle { font-size: 0.85rem; letter-spacing: 0.3em; }
    .line { width: 60px; }
  }
  @media (max-width: 480px) {
    .title-script { font-size: 3rem; }
    .title-main { font-size: 2rem; letter-spacing: 0.15em; }
    .subtitle { font-size: 0.75rem; letter-spacing: 0.25em; }
    .line { width: 40px; }
  }
</style>