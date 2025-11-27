<script>
  const heroImage = "/slogan2.jpg"; 

  // filtro: 'none' | 'black' | 'white'
  let filter = 'black'; // por defecto negro, puedes cambiar a 'white' o 'none'
</script>

<section class="recipes-hero">
  <div class="hero-overlay {filter}"></div>
  <img src={heroImage} alt="Artisan bread and kitchen scene" class="hero-image" />
  
  <div class="hero-content">
    <h2 class="hero-title-script">The Perfect</h2>
    <h3 class="hero-title-bold">BLADE</h3>
  </div>
</section>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&family=Great+Vibes&family=Lora:wght@400;500&display=swap');

  :global(html),
  :global(body) {
    margin: 0;
    padding: 0;
    overflow-x: hidden;
    box-sizing: border-box;
  }

  :global(*),
  :global(*::before),
  :global(*::after) {
    box-sizing: inherit;
  }

  :root {
    --dark: rgb(27, 26, 26);
    --gold: #d4af37;
    --red: #991b1b;
    --white: #ffffff;

    --font-title: 'Playfair Display', serif;
    --font-body: 'Montserrat', sans-serif;
  }

  .recipes-hero {
    position: relative;
    width: 100%;
    height: 100vh;
    min-height: 400px;
    max-height: 800px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .hero-image {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
    z-index: 1;
    display: block;
  }

  .hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 2;
    transition: background-color 0.3s ease;
  }

  .hero-overlay.black {
    background-color: rgba(0,0,0,0.7);
  }

  .hero-overlay.white {
    background-color: rgba(255,255,255,0.7);
  }

  .hero-overlay.none {
    background-color: transparent;
  }

  .hero-content {
    position: relative;
    z-index: 3;
    text-align: center;
    color: white;
    padding: 1rem;
    width: 100%;
    max-width: 1200px;
  }

  .hero-title-script {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(3rem, 8vw, 6rem);
    font-weight: 400;
    color: var(--gold);
    margin: 0 0 -1.5rem 0;
    padding-right: clamp(1rem, 8vw, 6rem);
    line-height: 1;
    text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
    letter-spacing: clamp(1px, 0.3vw, 3px);
  }

  .hero-title-bold {
    font-family: 'Montserrat', sans-serif;
    font-size: clamp(1.75rem, 5vw, 3.5rem);
    font-weight: 800;
    letter-spacing: clamp(0.2em, 0.5vw, 0.5em);
    color: var(--white);
    text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.7);
    margin: 0;
    padding: 0;
    padding-right: clamp(0.5rem, 5vw, 4rem);
  }

  /* Tablets en landscape */
  @media (min-width: 769px) and (max-width: 1024px) {
    .recipes-hero {
      height: 70vh;
      min-height: 500px;
    }
  }

  /* Tablets portrait y móviles landscape */
  @media (max-width: 768px) {
    .recipes-hero {
      height: 60vh;
      min-height: 400px;
      max-height: 600px;
    }

    .hero-title-script {
      margin-bottom: -1rem;
      padding-right: clamp(0.5rem, 5vw, 3rem);
    }

    .hero-title-bold {
      letter-spacing: clamp(0.15em, 0.4vw, 0.35em);
      padding-right: clamp(0.5rem, 4vw, 2.5rem);
    }
  }

  /* Móviles portrait */
  @media (max-width: 480px) {
    .recipes-hero {
      height: 50vh;
      min-height: 350px;
      max-height: 500px;
    }

    .hero-content {
      padding: 0.5rem;
    }

    .hero-title-script {
      margin-bottom: -0.75rem;
      padding-right: 0.5rem;
    }

    .hero-title-bold {
      letter-spacing: clamp(0.1em, 0.3vw, 0.25em);
      padding-right: 0.5rem;
    }
  }

  /* Móviles pequeños */
  @media (max-width: 375px) {
    .recipes-hero {
      min-height: 300px;
    }

    .hero-title-script {
      margin-bottom: -0.5rem;
    }
  }

  /* Pantallas muy grandes */
  @media (min-width: 1920px) {
    .recipes-hero {
      max-height: 900px;
    }
  }

  /* Orientación landscape en móviles */
  @media (max-height: 500px) and (orientation: landscape) {
    .recipes-hero {
      height: 100vh;
      min-height: 300px;
    }

    .hero-title-script {
      font-size: clamp(2rem, 6vh, 4rem);
      margin-bottom: -0.5rem;
    }

    .hero-title-bold {
      font-size: clamp(1.25rem, 4vh, 2.5rem);
    }
  }
</style>