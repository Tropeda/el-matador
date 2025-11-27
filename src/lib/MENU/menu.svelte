<script>
  // Estado para mostrar/ocultar el menú completo
  let showFullMenu = false;

  // Imágenes del menú
  const menuImages = [
    { src: '/menu1.jpg', alt: "Plato de comida exótica" },
    { src: '/menu2.jpg', alt: "Ensalada fresca y colorida" },
    { src: '/menu3.jpg', alt: "Guarnición con arroz" },
    { src: '/menu4.jpg', alt: "Postre o aperitivo dulce" },
  ];

  // Contenido del menú completo - Comida Española
  const fullMenu = [
    { 
      category: "Starters", 
      items: [
        { name: "Patatas Bravas", description: "Crispy potatoes with spicy tomato sauce", price: "$10" },
        { name: "Jamón Ibérico", description: "Premium Spanish cured ham", price: "$15" },
        { name: "Croquetas", description: "Creamy béchamel fritters", price: "$9" },
        { name: "Pan con Tomate", description: "Toasted bread with tomato and olive oil", price: "$7" }
      ]
    },
    { 
      category: "Tapas", 
      items: [
        { name: "Gambas al Ajillo", description: "Garlic shrimp in olive oil", price: "$14" },
        { name: "Pulpo a la Gallega", description: "Galician-style octopus with paprika", price: "$16" },
        { name: "Pimientos de Padrón", description: "Fried green peppers with sea salt", price: "$8" },
        { name: "Albóndigas", description: "Spanish meatballs in tomato sauce", price: "$11" }
      ]
    },
    { 
      category: "Main Courses", 
      items: [
        { name: "Paella Valenciana", description: "Traditional rice with chicken and seafood", price: "$22" },
        { name: "Cochinillo Asado", description: "Roasted suckling pig", price: "$26" },
        { name: "Bacalao al Pil Pil", description: "Cod fish in garlic emulsion", price: "$20" },
        { name: "Rabo de Toro", description: "Braised oxtail in red wine", price: "$24" }
      ]
    },
    { 
      category: "Desserts", 
      items: [
        { name: "Churros con Chocolate", description: "Fried dough with hot chocolate", price: "$8" },
        { name: "Crema Catalana", description: "Caramelized custard cream", price: "$7" },
        { name: "Tarta de Santiago", description: "Almond cake from Galicia", price: "$9" },
        { name: "Flan", description: "Classic Spanish caramel custard", price: "$6" }
      ]
    },
    { 
      category: "Drinks", 
      items: [
        { name: "Sangría", description: "Red wine with fresh fruits", price: "$8" },
        { name: "Tinto de Verano", description: "Summer red wine with soda", price: "$6" },
        { name: "Café con Leche", description: "Spanish coffee with milk", price: "$4" },
        { name: "Horchata", description: "Traditional tiger nut drink", price: "$5" }
      ]
    },
    { 
      category: "Spanish Wines", 
      items: [
        { name: "Rioja Reserva", description: "Red wine from La Rioja region", price: "$35" },
        { name: "Albariño", description: "White wine from Galicia", price: "$28" },
        { name: "Cava Brut", description: "Spanish sparkling wine", price: "$25" },
        { name: "Ribera del Duero", description: "Full-bodied red wine", price: "$40" }
      ]
    }
  ];

  function toggleFullMenu() {
    showFullMenu = !showFullMenu;
    if(showFullMenu) {
      setTimeout(() => {
        document.querySelector('#full-menu')?.scrollIntoView({ behavior: 'smooth' });
      }, 100);
    }
  }
</script>

<!-- Sección principal -->
<section class="menu-section">
  <div class="container">
    <div class="menu-content">

      <!-- Galería de imágenes -->
      <div class="gallery">
        {#each menuImages as image}
          <div class="gallery-item">
            <img src={image.src} alt={image.alt} loading="lazy" />
          </div>
        {/each}
      </div>

      <!-- Texto y botón -->
      <div class="text-content">
        <h2 class="discover-title">Discover</h2>
        <h3 class="menu-title">MENU</h3>
        <span class="divider"></span>
        <p class="description">
          For those with pure food indulgence in mind, come next door
          and sate your desires with our ever-changing internationally
          and seasonally inspired small plates. We love food, lots of
          different food, just like you.
        </p>
        <button class="view-menu-button" on:click={toggleFullMenu}>
          {showFullMenu ? "CLOSE MENU" : "VIEW THE FULL MENU"}
        </button>
      </div>

    </div>
  </div>
</section>

<!-- Menú completo -->
{#if showFullMenu}
<section id="full-menu" class="full-menu-section">
  <div class="menu-container">
    <div class="main-title-wrapper">
      <h2 class="full-menu-title">Our Full Menu</h2>
      <div class="title-underline"></div>
    </div>

    <div class="menu-grid">
      {#each fullMenu as category}
        <div class="menu-category">
          <h3 class="category-title">{category.category}</h3>
          <ul class="category-items">
            {#each category.items as item}
              {#if typeof item === 'string'}
                <li class="menu-item-simple">{item}</li>
              {:else}
                <li class="menu-item">
                  <div class="item-header">
                    <strong class="item-name">{item.name}</strong>
                    <span class="item-price">{item.price}</span>
                  </div>
                  <p class="item-description">{item.description}</p>
                </li>
              {/if}
            {/each}
          </ul>
        </div>
      {/each}
    </div>
  </div>
</section>
{/if}

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&family=Great+Vibes&family=Allura&display=swap');

  :root {
    --dark: rgb(27, 26, 26);
    --gold: #d4af37;
    --red: #991b1b;
    --white: #ffffff;
    --golden: #b88a44;
    --fondo: #fef9f2;
    
    --font-title: 'Playfair Display', serif;
    --font-body: 'Montserrat', sans-serif;
    --font-script: 'Allura', cursive;
  }

  html, body {
    margin: 0;
    padding: 0;
    overflow-x: hidden;
    box-sizing: border-box;
    font-family: 'Montserrat', sans-serif;
  }

  /* Sección principal */
  .menu-section {
    padding: 80px 0;
    background-color: #ffffff;
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
  }

  .menu-content {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 40px;
  }

  /* Galería de imágenes */
  .gallery {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    flex: 1 1 500px;
    min-width: 300px;
  }

  .gallery-item {
    aspect-ratio: 1 / 1;
    overflow: hidden;
  }

  .gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.3s ease;
  }

  .gallery-item img:hover {
    transform: scale(1.05);
  }

  /* Texto y botón */
  .text-content {
    flex: 1 1 350px;
    min-width: 300px; 
    text-align: center;
    padding: 0 20px;
  }

  .discover-title {
    font-family: 'Great Vibes', cursive;
    font-size: 4em; 
    color: var(--golden);
    margin-bottom: -20px; 
    font-weight: 600;
    line-height: 1.2;
  }

  .menu-title {
    font-family: var(--font-body);
    font-size: 1.3em;
    letter-spacing: 6px;
    color: var(--dark);
    font-weight: 400;
    margin-top: 10px;
    margin-bottom: 20px;
  }

  .divider {
    display: block;
    width: 15px; 
    height: 1px;
    background-color: var(--golden);
    margin: 0 auto 30px auto; 
  }

  .description {
    font-size: 1rem;
    line-height: 1.6;
    color: var(--dark);
    margin-bottom: 40px;
    font-family: var(--font-body);
  }

  .view-menu-button {
    display: inline-block;
    padding: 12px 30px;
    border: 1px solid var(--golden);
    color: var(--golden);
    text-decoration: none;
    font-size: 0.9em;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: all 0.3s ease;
    cursor: pointer;
    background: transparent;
  }

  .view-menu-button:hover {
    background-color: var(--golden);
    color: #fff;
  }

  /* Menú completo */
  .full-menu-section {
    background-color: var(--fondo);
    padding: 60px 20px;
    animation: fadeIn 0.5s ease-in-out;
  }

  .menu-container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 20px;
  }

  .main-title-wrapper {
    text-align: center;
    margin-bottom: 50px;
  }

  .full-menu-title {
    font-family: var(--font-script);
    font-size: 4.5rem;
    color: var(--golden);
    font-weight: 599;
    margin: 0 0 15px 0;
    line-height: 1;
  }

 .title-underline {
    width: 0;
    height: 1.5px;
    background-color: var(--golden);
    margin: 0 auto;
    animation: expandLineSmooth 1.2s ease-in-out forwards;
  }

  @keyframes expandLineSmooth {
    0% {
      width: 0;
      opacity: 0;
    }
    50% {
      opacity: 1;
    }
    100% {
      width: 60px;
      opacity: 1;
    }
  }

  .menu-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 50px 60px;
    text-align: left;
  }

  .menu-category {
    padding: 20px;
    border: 2.5px solid #e5d5b7;
    background-color: #ffffff;
  }

  .category-title {
    font-family: var(--font-script);
    font-size: 3rem;
    color: var(--golden);
    margin: 0 0 20px 0;
    font-weight: 599;
    line-height: 1;
    text-align: center;
  }

  .category-items {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .menu-item {
    margin-bottom: 20px;
    padding-bottom: 15px;
    border-bottom: 1px solid #f0e6d2;
  }

  .menu-item:last-child {
    border-bottom: none;
    margin-bottom: 0;
    padding-bottom: 0;
  }

  .item-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-bottom: 5px;
  }

  .item-name {
    font-family: var(--font-body);
    font-size: 1.05rem;
    color: var(--dark);
    font-weight: 600;
  }

  .item-price {
    font-family: var(--font-body);
    font-weight: 600;
    color: var(--golden);
    font-size: 1rem;
  }

  .item-description {
    font-family: var(--font-body);
    font-size: 0.9rem;
    color: #545454;
    margin: 0;
    line-height: 1.4;
  }

  .menu-item-simple {
    font-family: var(--font-body);
    margin-bottom: 10px;
    color: var(--dark);
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Responsive */
  @media (max-width: 900px) {
    .menu-content {
      flex-direction: column;
      gap: 50px;
    }
    
    .text-content {
      order: -1;
    }

    .menu-grid {
      grid-template-columns: 1fr;
      gap: 30px;
    }
  }

  @media (max-width: 500px) {
    .gallery {
      grid-template-columns: 1fr;
      gap: 10px;
    }
    
    .discover-title {
      font-size: 3.5em;
    }
    
    .menu-title {
      font-size: 0.9em;
      letter-spacing: 6px;
    }
    
    .menu-section {
      padding: 60px 0;
    }

    .full-menu-title {
      font-size: 3.5rem;
    }

    .title-underline {
      width: 50px;
    }

    .category-title {
      font-size: 2.2rem;
    }

    .menu-category {
      padding: 15px;
    }
  }
</style>