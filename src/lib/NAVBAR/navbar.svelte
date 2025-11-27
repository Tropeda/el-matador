<script>
  let isMenuOpen = false;

  const menuItems = [
    { name: 'About Us', href: '#about' },
    { name: 'Menu', href: '#menu' },
    { name: 'Reservations', href: '#reservations' },
    { name: 'Location', href: '#footer' }
  ];
</script>

<nav class="navbar">
  <div class="navbar-container">
    <div class="navbar-content">
      <div class="logo-section">
        <div class="logo-wrapper">
          <img src="/logo.png" alt="El Matador Logo" class="logo" />
        </div>
        <div class="logo-text">
          <h1>El Matador</h1>
        </div>
      </div>

      <div class="desktop-menu">
        <div class="menu-items">
          {#each menuItems as item}
            <a href={item.href} class="menu-link">{item.name}</a>
          {/each}
        </div>
      </div>

      <div class="mobile-menu-button">
        <button on:click={() => isMenuOpen = !isMenuOpen} class="menu-toggle">
          {#if isMenuOpen}
            ✕
          {:else}
            ☰
          {/if}
        </button>
      </div>
    </div>
  </div>

  {#if isMenuOpen}
    <div class="mobile-menu">
      <div class="mobile-menu-items">
        {#each menuItems as item}
          <a 
            href={item.href} 
            class="mobile-menu-link" 
            on:click={() => isMenuOpen = false}
          >
            {item.name}
          </a>
        {/each}
      </div>
    </div>
  {/if}
</nav>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&display=swap');

  :root {
    /* principals colors */
    --dark: rgb(27, 26, 26);
    --gold: #d4af37;
    --red: #991b1b;
    --white: #ffffff;

    /* Tipography */
    --font-title: 'Playfair Display', serif; /* Titles */
    --font-body: 'Montserrat', sans-serif; /* Body text */
  }

  .navbar {
    background-color: rgb(27, 26, 26);
    color: white;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    width: 100%;
    z-index: 1000;
  }

  .navbar-container {
    max-width: 100%;
    margin: 0;
    padding: 0 2rem;
  }

  .navbar-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 5rem;
  }

  .logo-section {
    display: flex;
    align-items: center;
  }

  .logo-wrapper {
    flex-shrink: 0;
  }

  .logo {
    width: 4rem;
    height: 4rem;
    object-fit: contain;
  }

  .logo-text {
    margin-left: 1rem;
  }

  .logo-text h1 {
    font-size: 1.5rem;
    font-weight: bold;
    color: white;
    margin: 0;
    font-family: var(--font-title);
  }

  .desktop-menu {
    display: none;
  }

  .menu-items {
    margin-left: 2.5rem;
    display: flex;
    align-items: baseline;
    gap: 2rem;
  }

  .menu-link {
    color: white;
    padding: 0.5rem 0.75rem;
    border-radius: 0.375rem;
    font-size: 0.875rem;
    font-weight: 500;
    text-decoration: none;
    transition: all 0.2s;
    font-family: var(--font-body);
  }

  .menu-link:hover {
    background-color: #991b1b;
    color: white;
  }

  .mobile-menu-button {
    display: block;
  }

  .menu-toggle {
    color: white;
    padding: 0.5rem;
    background: none;
    border: none;
    font-size: 1.75rem;
    cursor: pointer;
    transition: color 0.2s;
  }

  .menu-toggle:hover {
    color: white;
  }

  .mobile-menu {
    background-color: #991b1b;
  }

  .mobile-menu-items {
    padding: 0.5rem 0.5rem 0.75rem;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .mobile-menu-link {
    color: white;
    display: block;
    padding: 0.5rem 0.75rem;
    border-radius: 0.375rem;
    font-size: 1rem;
    font-weight: 500;
    text-decoration: none;
    transition: all 0.2s;
  }

  .mobile-menu-link:hover {
    background-color: #7f1d1d;
    color: white;
  }

  @media (min-width: 768px) {
    .desktop-menu {
      display: block;
    }

    .mobile-menu-button {
      display: none;
    }
  }
</style>