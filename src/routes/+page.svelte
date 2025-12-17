<!-- src/routes/+page.svelte -->
<script>
  import { goto } from '$app/navigation';
  import { onMount, onDestroy } from 'svelte';
  import Textfield from '@smui/textfield';
  import IconButton from '@smui/icon-button';
  import Card from '@smui/card';

  let searchQuery = $state('');
  let currentStateIndex = $state(0);
  let interval;
  let touchStartX = 0;
  let touchEndX = 0;

  const logoUrl = 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/PP%20Logo.svg';

  const states = [
    { code: 'ca', name: 'California', svgUrl: 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/outline-ca.svg' },
    { code: 'ny', name: 'New York', svgUrl: 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/outline-ny.svg' },
    { code: 'tx', name: 'Texas', svgUrl: 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/outline-tx.svg' },
    { code: 'fl', name: 'Florida', svgUrl: 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/outline-fl.svg' },
    { code: 'dc', name: 'DC', svgUrl: 'https://pub-e046c9c0db1744fd96ceb26cb69378ad.r2.dev/outline-dc.svg' }
  ];

  onMount(() => {
    interval = setInterval(() => {
      nextState();
    }, 3000);
  });

  onDestroy(() => {
    if (interval) clearInterval(interval);
  });

  function nextState() {
    currentStateIndex = (currentStateIndex + 1) % states.length;
  }

  function prevState() {
    currentStateIndex = (currentStateIndex - 1 + states.length) % states.length;
  }

  function handleTouchStart(e) {
    touchStartX = e.touches[0].clientX;
  }

  function handleTouchEnd(e) {
    touchEndX = e.changedTouches[0].clientX;
    handleSwipe();
  }

  function handleSwipe() {
    const swipeThreshold = 50;
    const diff = touchStartX - touchEndX;
    
    if (Math.abs(diff) > swipeThreshold) {
      if (diff > 0) {
        nextState(); // Swipe left = next
      } else {
        prevState(); // Swipe right = prev
      }
    }
  }

  function handleSearch() {
    if (searchQuery.trim()) {
      goto(`/jobs?q=${encodeURIComponent(searchQuery)}`);
    }
  }

  function navigateToState(stateCode) {
    goto(`/jobs?state=${stateCode}`);
  }

  function handleKeydown(event) {
    if (event.key === 'Enter') handleSearch();
  }
</script>

<div class="container">
  <div class="hero">
    <img src={logoUrl} alt="PenPublic Logo" class="logo" />
    <div class="title-block">
      <h1>PenPublic</h1>
      <p class="tagline">Public Sector Jobs with a Pension</p>
    </div>
  </div>

  <div class="search-wrapper">
    <Textfield
      bind:value={searchQuery}
      label="Search Jobs"
      variant="outlined"
      style="width: 100%;"
      on:keydown={handleKeydown}
    />
    <IconButton class="material-icons" on:click={handleSearch}>search</IconButton>
  </div>

  <div 
    class="carousel"
    ontouchstart={handleTouchStart}
    ontouchend={handleTouchEnd}
  >
    <IconButton class="material-icons nav-arrow" on:click={prevState}>chevron_left</IconButton>
    
    <Card class="state-card" on:click={() => navigateToState(states[currentStateIndex].code)}>
      <div class="state-content">
        <img src={states[currentStateIndex].svgUrl} alt={states[currentStateIndex].name} class="state-svg" />
        <span class="state-code">{states[currentStateIndex].code.toUpperCase()}</span>
      </div>
    </Card>
    
    <IconButton class="material-icons nav-arrow" on:click={nextState}>chevron_right</IconButton>
  </div>

  <div class="dots">
    {#each states as state, i}
      <button 
        class="dot" 
        class:active={i === currentStateIndex}
        onclick={() => currentStateIndex = i}
        aria-label="Go to {state.name}"
      ></button>
    {/each}
  </div>

  <div class="contact">
    <a href="https://blog.penpublic.com/api/api-enterprise.html">API Intelligence Available</a>
    <br />
    Contact: <a href="mailto:info@penpublic.com">info@penpublic.com</a>
  </div>
</div>

<style>
  .container {
    max-width: 600px;
    margin: 0 auto;
    padding: 2rem;
    text-align: center;
    min-height: 100vh;
  }

  .hero {
    display: flex;
    align-items: flex-end;
    justify-content: center;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  .logo {
    height: 150px;
    width: auto;
  }

  .title-block {
    text-align: left;
  }

  h1 {
    font-size: 2.5rem;
    font-weight: bold;
    margin: 0;
  }

  .tagline {
    color: #888;
    margin: 0.5rem 0 0;
  }

  .search-wrapper {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 2rem;
  }

  .carousel {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    margin: 2rem 0 1rem;
    user-select: none;
  }

  .carousel :global(.nav-arrow) {
    font-size: 2rem;
  }

  .carousel :global(.state-card) {
    cursor: pointer;
    transition: transform 0.2s;
    min-width: 120px;
  }

  .carousel :global(.state-card:hover) {
    transform: translateY(-4px);
  }

  .state-content {
    padding: 1rem 2rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .state-svg {
    height: 60px;
    width: 60px;
    filter: drop-shadow(1px 1px 0 #333);
  }

  .state-code {
    font-weight: bold;
    color: #667eea;
    font-size: 1.2rem;
  }

  .dots {
    display: flex;
    justify-content: center;
    gap: 0.75rem;
  }

  .dot {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 2px solid #667eea;
    background: transparent;
    cursor: pointer;
    padding: 0;
    transition: background 0.2s;
  }

  .dot.active {
    background: #667eea;
  }

  .dot:hover {
    background: rgba(102, 126, 234, 0.5);
  }

  .contact {
    position: fixed;
    bottom: 2rem;
    left: 0;
    right: 0;
    text-align: center;
  }

  .contact a {
    color: #667eea;
    text-decoration: none;
  }

  .contact a:hover {
    text-decoration: underline;
  }
</style>