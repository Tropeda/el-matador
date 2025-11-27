<script lang="ts">
  import Navbar from "$lib/NAVBAR/navbar.svelte";
  import Cover from "$lib/COVER/cover.svelte";
  import About from "$lib/ABOUT/about.svelte";
  import Slogan from "$lib/SLOGAN/slogan.svelte";
  import Menu from "$lib/MENU/menu.svelte";  
  import Slogan2 from "$lib/SLOGAN2/slogan2.svelte";
  import Reservation from "$lib/RESERVATION/reservation.svelte";
  import Footer from "$lib/FOOTER/footer.svelte";
</script>

<Navbar />
<Cover />

<section id="about">
  <About />
</section>

<Slogan />

<section id="menu">
  <Menu />
</section>

<Slogan2 />

<section id="reservations">
  <Reservation />
</section>

<footer id="footer">
  <Footer />
</footer>

<style>
  :global(html) {
    scroll-behavior: smooth;
  }

  :global(body) {
    margin: 0;
    padding: 0;
  }

  section, footer {
    scroll-margin-top: 6rem;
  }
</style>