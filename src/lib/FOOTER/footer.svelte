<script>
  let showScrollButton = false;

  function scrollToTop() {
    window.scrollTo({
      top: 0,
      behavior: 'smooth'
    });
  }

  function handleScroll() {
    showScrollButton = window.scrollY > 300;
  }

  if (typeof window !== 'undefined') {
    window.addEventListener('scroll', handleScroll);
  }
</script>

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

  footer {
    background: var(--dark);
    color: #ccc;
    padding: 0rem 1rem;
    font-family: var(--font-body);
    position: relative;
  }

  .footer-container {
    max-width: 950px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 2rem;
  }

  h3 {
    color: white;
    margin-bottom: 2rem;
    margin-top: 70px;
    font-size: 1rem;
    text-transform: uppercase;
  }

  p {
    margin: 0rem 0;
  }

  .bottom-bar {
    border-top: 1px solid #333;
    margin-top: 2rem;
    padding-top: 1rem;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    font-size: 0.8rem;
  }

  .scroll-to-top {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    background: var(--red);
    color: white;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    transition: all 0.3s ease;
    opacity: 0;
    visibility: hidden;
    z-index: 999;
  }

  .scroll-to-top.show {
    opacity: 1;
    visibility: visible;
  }

  .scroll-to-top:hover {
    background: var(--gold);
    transform: translateY(-5px);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
  }

  .scroll-to-top:active {
    transform: translateY(-2px);
  }
</style>

<footer>
  <div class="footer-container">
    <div>
      <h3>Location</h3>
      <p>376 Van Brunt St.<br>Brooklyn, NY — 11231</p>
      <br>
    </div>

    <div>
      <h3>Hours</h3>
      <p>Monday – Thursday<br>5:30pm – 10:00pm</p>
      <br>
      <p>Friday & Saturday<br>5:30pm – 11:00pm</p>
      <br>
    </div>
  </div>

  <div class="bottom-bar">
    <p>Copyright 2025 © Handcrafted</p>
  </div>
</footer>

<button 
  class="scroll-to-top" 
  class:show={showScrollButton}
  on:click={scrollToTop}
  aria-label="Volver arriba"
>
  ↑
</button>