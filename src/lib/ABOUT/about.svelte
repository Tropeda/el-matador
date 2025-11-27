<script>
  import { goto } from '$app/navigation';
  
  let showAbout = false;
  
  const storyText = "El Matador is a restaurant, bar and coffee roastery located on a busy corner site in Farringdon's Exmouth Market, with glazed frontage on two sides of the building, overlooking the market and a bustling London intersection.";
  const imagePath = "/History (2).jpg";
  
  function toggleAbout() {
    showAbout = !showAbout;
    
    if (showAbout) {
      setTimeout(() => {
        document.querySelector('.about2-container')?.scrollIntoView({ 
          behavior: 'smooth',
          block: 'start'
        });
      }, 100);
    }
  }
</script>

<section class="story-container">
  <div class="story-text-block">
    <h2 class="title-display">Discover</h2>
    <h3 class="title-uppercase">OUR STORY</h3>
    <div class="divider"></div>
    <p class="story-paragraph">
      {storyText}
    </p>
    <button on:click={toggleAbout} class="about-button">{showAbout ? 'CLOSE' : 'ABOUT US'}</button>
  </div>

  <div class="story-image-block">
    <img src={imagePath} alt="Restaurant exterior view" />
  </div>
</section>

{#if showAbout}
<section class="historia-section">
  <div class="historia-container">
    <div class="historia-header">
      <h2 class="subtitle-script">Our History</h2>
      <h3 class="title-historia">A TRADITION THAT ENDURES</h3>
      <div class="divider-lines">
        <span class="line"></span>
        <span class="ornament">✦</span>
        <span class="line"></span>
      </div>
    </div>

    <div class="historia-content">
      <div class="historia-text">
        <p class="paragraph-first">
          In the heart of the city, where cobblestone streets keep century-old secrets, 
          <strong>El Matador</strong> was born in 1987. It all began with Don Rafael Mendoza, a 
          visionary chef who dreamed of recreating the authentic flavors of his childhood in Andalusia, 
          but with a contemporary touch that would win over palates from around the world.
        </p>

        <p class="paragraph">
          The inspiration came during his travels through Spain, where he discovered forgotten recipes 
          in remote villages and ancestral techniques that grandmothers jealously guarded. Rafael 
          understood that true cuisine not only feeds the body, but also nourishes the soul.
        </p>

        <p class="paragraph">
          With just a wooden table recovered from an old bullring and the unconditional support 
          of his wife Carmen, they opened the doors of what would become a culinary legend. 
          Each dish told a story, each ingredient was selected with the devotion of an artist 
          choosing their colors.
        </p>

        <p class="paragraph-last">
          Today, nearly four decades later, <strong>El Matador</strong> continues that legacy under 
          the direction of the third generation of the Mendoza family. We continue to honor 
          Don Rafael's original recipes while exploring new gastronomic frontiers, 
          because we believe that tradition and innovation are not enemies, but travel companions.
        </p>
      </div>

      <div class="historia-quote">
        <div class="quote-content">
          <span class="quote-mark">"</span>
          <p class="quote-text">
            Cooking is the art of transforming simple ingredients into unforgettable memories. 
            Each dish must tell a story that endures beyond the last bite.
          </p>
          <p class="quote-author">— Don Íñigo Montoya, Founder</p>
        </div>
      </div>
    </div>

    <div class="historia-stats">
      <div class="stat-item">
        <span class="stat-number">1987</span>
        <span class="stat-label">Year Founded</span>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item">
        <span class="stat-number">3</span>
        <span class="stat-label">Generations</span>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item">
        <span class="stat-number">37+</span>
        <span class="stat-label">Years of Tradition</span>
      </div>
    </div>
  </div>
</section>
{/if}

<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&family=Great+Vibes&family=Lora:wght@400;500&display=swap');

  :root {
    /* principals colors */
    --dark: rgb(27, 26, 26);
    --gold: #d4af37;
    --red: #991b1b;
    --white: #ffffff;
     --golden: #b88a44;
    
    /* Tipography */
    --font-title: 'Playfair Display', serif;
    --font-body: 'Montserrat', sans-serif;
  }

  .story-container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding: 80px 40px;
    max-width: 1200px;
    margin: 0 auto;
    gap: 50px;
  }

  @media (max-width: 768px) {
    .story-container {
      flex-direction: column;
      align-items: center;
      padding: 40px 20px;
    }
  }

  .story-text-block {
    flex: 1;
    max-width: 450px;
    text-align: center;
  }

  .story-image-block {
    flex: 1;
    max-width: 450px;
  }

  .story-image-block img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 4px;
  }

  .story-text-block .title-display {
    font-family: 'Great Vibes', cursive;
    font-size: 4rem;
    color: #b88a44;
    line-height: 0.8;
    margin: 0;
  }

  .story-text-block .title-uppercase {
    font-family: 'Montserrat', sans-serif;
    font-size: 1.2rem;
    letter-spacing: 0.3em;
    font-weight: 500;
    margin-top: 5px;
    margin-bottom: 20px;
    color: #333;
  }

  .story-text-block .divider {
    width: 15px;
    height: 1px;
    background-color: var(--golden);
    margin: 10px auto 30px;
  }

  .story-paragraph {
    font-family: var(--font-body);
    font-size: 1rem;
    line-height: 1.6;
    color: var(--dark);
    margin-bottom: 30px;
  }

  .about-button {
    font-family: 'Montserrat', sans-serif;
    font-size: 0.8rem;
    letter-spacing: 0.2em;
    font-weight: 500;
    text-decoration: none;
    color: #b88a44;
    border: 1px solid #b88a44;
    padding: 10px 20px;
    display: inline-block;
    transition: background-color 0.3s, color 0.3s;
    background: transparent;
    cursor: pointer;
  }

  .about-button:hover {
    background-color: #b88a44;
    color: white;
  }

  /* Estilos de la sección Historia */
  .historia-section {
    width: 100%;
    margin: 0;
    padding: 80px 0;
    background: linear-gradient(to bottom, #f8f6f0 0%, #ffffff 100%);
    box-sizing: border-box;
    animation: fadeInUp 1s ease-out;
  }

  .historia-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
    box-sizing: border-box;
  }

  /* Header */
  .historia-header {
    text-align: center;
    margin-bottom: 60px;
  }

  .subtitle-script {
    font-family: 'Great Vibes', cursive;
    font-size: 3.5rem;
    font-weight: 400;
    color: #d4af37;
    margin: 0 0 10px 0;
    line-height: 1;
  }

  .title-historia {
    font-family: var(--font-title);
    font-size: 2.5rem;
    font-weight: 700;
    letter-spacing: 0.2em;
    color: rgb(27, 26, 26);
    margin: 0 0 30px 0;
  }

  .divider-lines {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    margin: 0;
  }

  .divider-lines .line {
    width: 100px;
    height: 1px;
    background-color: #d4af37;
  }

  .ornament {
    color: #d4af37;
    font-size: 1.2rem;
  }

  /* Content */
  .historia-content {
    display: grid;
    grid-template-columns: 1fr;
    gap: 50px;
    margin-bottom: 60px;
  }

  .historia-text {
    color: rgb(27, 26, 26);
  }

  .paragraph-first,
  .paragraph,
  .paragraph-last {
    font-family: var(--font-body);
    font-size: 1.1rem;
    line-height: 1.8;
    margin: 0 0 25px 0;
    color: rgba(27, 26, 26, 0.85);
  }

  .paragraph-first {
    font-size: 1.15rem;
    color: rgb(27, 26, 26);
  }

  .paragraph-first strong,
  .paragraph-last strong {
    color: #991b1b;
    font-weight: 600;
  }

  /* Quote */
  .historia-quote {
    background: rgb(27, 26, 26);
    padding: 50px 40px;
    border-left: 4px solid #d4af37;
    position: relative;
    box-sizing: border-box;
  }

  .quote-content {
    position: relative;
  }

  .quote-mark {
    font-family: 'Playfair Display', serif;
    font-size: 6rem;
    color: #d4af37;
    opacity: 0.3;
    position: absolute;
    top: -40px;
    left: -10px;
    line-height: 1;
  }

  .quote-text {
    font-family: 'Lora', serif;
    font-size: 1.3rem;
    line-height: 1.7;
    color: #ffffff;
    margin: 0 0 20px 0;
    font-style: italic;
    position: relative;
    z-index: 1;
  }

  .quote-author {
    font-family: var(--font-body);
    font-size: 0.95rem;
    color: #d4af37;
    margin: 0;
    text-align: right;
    letter-spacing: 0.05em;
  }

  /* Stats */
  .historia-stats {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 60px;
    padding: 40px 20px;
    background: linear-gradient(to bottom, #f8f6f0 0%, #ffffff 100%);
    border-top: 1px solid rgba(212, 175, 55, 0.3);
    border-bottom: 1px solid rgba(212, 175, 55, 0.3);
  }

  .stat-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }

  .stat-number {
    font-family: var(--font-title);
    font-size: 3rem;
    font-weight: 700;
    color: #991b1b;
    line-height: 1;
  }

  .stat-label {
    font-family: var(--font-body);
    font-size: 0.9rem;
    font-weight: 400;
    color: rgb(27, 26, 26);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .stat-divider {
    width: 1px;
    height: 60px;
    background: rgba(212, 175, 55, 0.4);
  }

  /* Responsive */
  @media (max-width: 1024px) {
    .historia-section {
      padding: 60px 0;
    }

    .subtitle-script {
      font-size: 3rem;
    }

    .title-historia {
      font-size: 2rem;
    }
  }

  @media (max-width: 768px) {
    .historia-section {
      padding: 50px 0;
    }

    .historia-container {
      padding: 0 20px;
    }

    .subtitle-script {
      font-size: 2.5rem;
    }

    .title-historia {
      font-size: 1.5rem;
      letter-spacing: 0.15em;
    }

    .divider-lines .line {
      width: 60px;
    }

    .paragraph-first,
    .paragraph,
    .paragraph-last {
      font-size: 1rem;
    }

    .quote-text {
      font-size: 1.1rem;
    }

    .historia-quote {
      padding: 40px 30px;
    }

    .historia-stats {
      flex-direction: column;
      gap: 30px;
    }

    .stat-divider {
      width: 60px;
      height: 1px;
    }

    .stat-number {
      font-size: 2.5rem;
    }
  }

  @media (max-width: 480px) {
    .historia-section {
      padding: 40px 0;
    }

    .subtitle-script {
      font-size: 2rem;
    }

    .title-historia {
      font-size: 1.3rem;
    }

    .paragraph-first,
    .paragraph,
    .paragraph-last {
      font-size: 0.95rem;
      line-height: 1.7;
    }

    .quote-text {
      font-size: 1rem;
    }

    .historia-quote {
      padding: 30px 20px;
    }

    .stat-number {
      font-size: 2rem;
    }

    .stat-label {
      font-size: 0.8rem;
    }
  }
</style>