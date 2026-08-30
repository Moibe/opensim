<script lang="ts">
  import Card from '$lib/Card.svelte';
</script>

<div class="hero">
  <h1>OpenSimCard</h1>
  <Card />
</div>

<style>
  .hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 2rem;
    min-height: 100%;
    padding: 3rem 1rem;
    text-align: center;
  }

  h1 {
    margin: 0;
    font-size: 2.4rem;
    letter-spacing: 0.01em;
    text-shadow:
      0 0 10px rgba(255, 255, 255, 0.28),
      0 0 24px rgba(255, 255, 255, 0.14);
  }
</style>
