<script>
  let showReservationForm = false;

  // Datos del formulario
  let formData = {
    name: '',
    email: '',
    phone: '',
    guests: 2,
    date: '',
    time: '',
    area: '',
    specialEvent: ''
  };

  function openReservationForm() {
    showReservationForm = true;
    setTimeout(() => {
      document.querySelector('#reservation-form')?.scrollIntoView({ behavior: 'smooth' });
    }, 100);
  }

  function closeReservationForm() {
    showReservationForm = false;
  }

  function handleSubmit(e) {
    e.preventDefault();
    console.log('Reservation data:', formData);
    alert('Reservation submitted successfully! We will contact you shortly.');
    closeReservationForm();
    // Aquí puedes agregar lógica para enviar los datos a tu backend
  }
</script>

<!-- Sección principal de reservas -->
<section class="reservation-section">
  <div class="reservation-container">
    
    <!-- Contenido izquierdo -->
    <div class="content-left">
      <h2 class="culinary-title">Culinary</h2>
      <h3 class="delight-title">DELIGHT</h3>
      <div class="divider-small"></div>
      <p class="description">
        We promise an intimate and relaxed dining experience
        that offers something different to local and foreign
        palates and ensures you enjoy a memorable
        food experience every time.
      </p>
      <button class="reservation-button" on:click={openReservationForm}>
        MAKE A RESERVATION
      </button>
    </div>

    <!-- Imágenes derecha -->
    <div class="images-right">
      <img src="/reservation.jpg" alt="Delicious appetizer" class="food-image" />
      <img src="/reservation2.jpg" alt="Gourmet plating" class="food-image" />
    </div>

  </div>
</section>

<!-- Formulario de reserva -->
{#if showReservationForm}
<section id="reservation-form" class="form-section">
  <div class="form-container">
    <button class="close-button" on:click={closeReservationForm}>✕</button>
    
    <h2 class="form-title">Make a Reservation</h2>
    <div class="form-divider"></div>
    
    <form on:submit={handleSubmit}>
      <div class="form-grid">
        
        <!-- Nombre -->
        <div class="form-group">
          <label for="name">Full Name *</label>
          <input 
            type="text" 
            id="name" 
            bind:value={formData.name}
            required
            placeholder="Enter your full name"
          />
        </div>

        <!-- Email -->
        <div class="form-group">
          <label for="email">Email *</label>
          <input 
            type="email" 
            id="email" 
            bind:value={formData.email}
            required
            placeholder="your@email.com"
          />
        </div>

        <!-- Teléfono -->
        <div class="form-group">
          <label for="phone">Phone Number *</label>
          <input 
            type="tel" 
            id="phone" 
            bind:value={formData.phone}
            required
            placeholder="+1 (555) 000-0000"
          />
        </div>

        <!-- Número de personas -->
        <div class="form-group">
          <label for="guests">Number of Guests *</label>
          <select id="guests" bind:value={formData.guests} required>
            <option value={1}>1 Guest</option>
            <option value={2}>2 Guests</option>
            <option value={3}>3 Guests</option>
            <option value={4}>4 Guests</option>
            <option value={5}>5 Guests</option>
            <option value={6}>6 Guests</option>
            <option value={7}>7 Guests</option>
            <option value={8}>8 Guests</option>
            <option value="9+">9+ Guests</option>
          </select>
        </div>

        <!-- Fecha -->
        <div class="form-group">
          <label for="date">Date *</label>
          <input 
            type="date" 
            id="date" 
            bind:value={formData.date}
            required
          />
        </div>

        <!-- Hora -->
        <div class="form-group">
          <label for="time">Time *</label>
          <input 
            type="time" 
            id="time" 
            bind:value={formData.time}
            required
          />
        </div>

        <!-- Área del restaurante -->
        <div class="form-group">
          <label for="area">Preferred Area *</label>
          <select id="area" bind:value={formData.area} required>
            <option value="">Select an area</option>
            <option value="salon1">Salon 1</option>
            <option value="salon2">Salon 2</option>
            <option value="terrace">Terrace</option>
          </select>
        </div>

        <!-- Evento especial -->
        <div class="form-group">
          <label for="event">Special Event</label>
          <select id="event" bind:value={formData.specialEvent}>
            <option value="">No special event</option>
            <option value="business">Business Dinner</option>
            <option value="birthday">Birthday</option>
            <option value="anniversary">Anniversary</option>
            <option value="proposal">Marriage Proposal</option>
            <option value="other">Other</option>
          </select>
        </div>

      </div>

      <!-- Botones -->
      <div class="form-actions">
        <button type="button" class="cancel-button" on:click={closeReservationForm}>
          Cancel
        </button>
        <button type="submit" class="submit-button">
          Confirm Reservation
        </button>
      </div>
    </form>
  </div>
</section>
{/if}

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@300;400;500;600&family=Allura&display=swap');

  :global(*),
  :global(*::before),
  :global(*::after) {
    box-sizing: border-box;
  }

  :root {
    --dark: rgb(27, 26, 26);
    --golden: #b88a44;
    --white: #ffffff;
    --bg-light: #fef9f2;
    
    --font-title: 'Playfair Display', serif;
    --font-body: 'Montserrat', sans-serif;
    --font-script: 'Allura', cursive;
  }

  /* Sección principal de reservas */
  .reservation-section {
    padding: clamp(40px, 8vw, 80px) clamp(15px, 5vw, 40px);
    background-color: var(--white);
  }

  .reservation-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: clamp(30px, 5vw, 60px);
    flex-wrap: wrap;
  }

  .content-left {
    flex: 1;
    min-width: min(100%, 350px);
  }

  .culinary-title {
    font-family: var(--font-script);
    font-size: clamp(3rem, 7vw, 4.5rem);
    color: var(--golden);
    margin: 0;
    line-height: 1;
    font-weight: 550;
  }

  .delight-title {
    font-family: var(--font-body);
    font-size: clamp(0.9rem, 2vw, 1.1rem);
    letter-spacing: clamp(3px, 1vw, 6px);
    color: #696969;
    margin-top: -5px;
    margin-left: clamp(20px, 5vw, 45px);
    font-weight: 400;
  }

  .divider-small {
    width: 30px;
    height: 1px;
    background-color: var(--golden);
    margin: 20px 0 20px clamp(30px, 10vw, 88px);
  }

  .description {
    font-family: var(--font-body);
    font-size: clamp(0.9rem, 1.8vw, 1rem);
    line-height: 1.7;
    color: #666;
    margin-bottom: clamp(25px, 4vw, 40px);
  }

  .reservation-button {
    font-family: var(--font-body);
    padding: clamp(12px, 2vw, 14px) clamp(25px, 4vw, 35px);
    border: 2px solid var(--golden);
    background-color: transparent;
    color: var(--golden);
    font-size: clamp(0.8rem, 1.5vw, 0.9rem);
    letter-spacing: clamp(1px, 0.3vw, 2px);
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
    width: 100%;
    max-width: 280px;
  }

  .reservation-button:hover {
    background-color: var(--golden);
    color: var(--white);
  }

  .images-right {
    flex: 1;
    display: flex;
    gap: clamp(10px, 2vw, 20px);
    min-width: min(100%, 300px);
  }

  .food-image {
    width: 50%;
    height: clamp(250px, 40vw, 400px);
    object-fit: cover;
    border-radius: 4px;
  }

  /* Formulario de reserva */
  .form-section {
    background-color: var(--bg-light);
    padding: clamp(40px, 6vw, 60px) clamp(15px, 3vw, 20px);
    animation: fadeIn 0.5s ease-in-out;
  }

  .form-container {
    max-width: 900px;
    margin: 0 auto;
    background-color: var(--white);
    padding: clamp(30px, 5vw, 50px);
    border-radius: 8px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    position: relative;
  }

  .close-button {
    position: absolute;
    top: clamp(10px, 2vw, 20px);
    right: clamp(10px, 2vw, 20px);
    background: none;
    border: none;
    font-size: clamp(1.5rem, 3vw, 2rem);
    color: var(--dark);
    cursor: pointer;
    width: clamp(30px, 5vw, 40px);
    height: clamp(30px, 5vw, 40px);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: color 0.3s ease;
    padding: 0;
  }

  .close-button:hover {
    color: var(--golden);
  }

  .form-title {
    font-family: var(--font-script);
    font-size: clamp(2.5rem, 6vw, 3.5rem);
    color: var(--golden);
    text-align: center;
    margin: 0 0 10px 0;
    font-weight: 400;
    padding-right: clamp(30px, 5vw, 40px);
  }

  .form-divider {
    width: clamp(40px, 8vw, 60px);
    height: 2px;
    background-color: var(--golden);
    margin: 0 auto clamp(25px, 4vw, 40px) auto;
  }

  .form-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr));
    gap: clamp(15px, 3vw, 25px);
    margin-bottom: clamp(20px, 4vw, 30px);
  }

  .form-group {
    display: flex;
    flex-direction: column;
  }

  .form-group label {
    font-family: var(--font-body);
    font-size: clamp(0.85rem, 1.5vw, 0.9rem);
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 8px;
    letter-spacing: 0.5px;
  }

  .form-group input,
  .form-group select {
    font-family: var(--font-body);
    padding: clamp(10px, 2vw, 12px) clamp(12px, 2vw, 15px);
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: clamp(0.9rem, 1.5vw, 1rem);
    color: var(--dark);
    transition: border-color 0.3s ease;
    width: 100%;
  }

  .form-group input:focus,
  .form-group select:focus {
    outline: none;
    border-color: var(--golden);
  }

  .form-group input::placeholder {
    color: #999;
  }

  .form-actions {
    display: flex;
    justify-content: center;
    gap: clamp(15px, 3vw, 20px);
    margin-top: clamp(25px, 5vw, 40px);
    flex-wrap: wrap;
  }

  .cancel-button,
  .submit-button {
    font-family: var(--font-body);
    padding: clamp(12px, 2vw, 14px) clamp(30px, 5vw, 40px);
    border: 2px solid var(--golden);
    border-radius: 4px;
    font-size: clamp(0.85rem, 1.5vw, 0.95rem);
    font-weight: 600;
    letter-spacing: 1px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
    flex: 1;
    min-width: min(100%, 150px);
  }

  .cancel-button {
    background-color: transparent;
    color: var(--golden);
  }

  .cancel-button:hover {
    background-color: #f5f5f5;
  }

  .submit-button {
    background-color: var(--golden);
    color: var(--white);
    border-color: var(--golden);
  }

  .submit-button:hover {
    background-color: #a07a3e;
    border-color: #a07a3e;
  }

  @keyframes fadeIn {
    from { 
      opacity: 0; 
      transform: translateY(-30px); 
    }
    to { 
      opacity: 1; 
      transform: translateY(0); 
    }
  }

  /* Tablet landscape */
  @media (min-width: 769px) and (max-width: 1024px) {
    .reservation-container {
      gap: 40px;
    }
  }

  /* Tablet portrait y móviles grandes */
  @media (max-width: 768px) {
    .reservation-container {
      flex-direction: column;
      gap: 30px;
    }

    .content-left {
      text-align: center;
      max-width: 100%;
    }

    .divider-small {
      margin: 20px auto;
    }

    .reservation-button {
      max-width: 100%;
    }

    .images-right {
      width: 100%;
      max-width: 500px;
      margin: 0 auto;
    }

    .form-grid {
      grid-template-columns: 1fr;
    }
  }

  /* Móviles */
  @media (max-width: 480px) {
    .food-image {
      height: clamp(200px, 50vw, 280px);
    }

    .form-actions {
      flex-direction: column;
    }

    .cancel-button,
    .submit-button {
      width: 100%;
      min-width: 100%;
    }
  }

  /* Móviles pequeños */
  @media (max-width: 375px) {
    .reservation-section {
      padding: 30px 15px;
    }

    .form-container {
      padding: 25px 15px;
    }
  }

  /* Pantallas muy grandes */
  @media (min-width: 1440px) {
    .reservation-container {
      max-width: 1400px;
    }

    .form-container {
      max-width: 1000px;
    }
  }
</style>