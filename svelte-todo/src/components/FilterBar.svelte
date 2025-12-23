<script>
  import { createEventDispatcher } from 'svelte';
  export let filter = 'all';

  const dispatch = createEventDispatcher();

  const options = [
    { value: 'all', label: 'Tous' },
    { value: 'active', label: 'Actifs' },
    { value: 'done', label: 'Terminés' },
  ];

  function setFilter(value) {
    dispatch('change', value);
  }
</script>

<div class="bar" role="tablist" aria-label="Filtres">
  {#each options as opt (opt.value)}
    <button
      type="button"
      class:selected={filter === opt.value}
      on:click={() => setFilter(opt.value)}
    >
      {opt.label}
    </button>
  {/each}
</div>

<style>
  .bar { display: flex; gap: 8px; margin-bottom: 12px; }
  button { padding: 10px 12px; border: 1px solid #ddd; border-radius: 999px; cursor: pointer; }
  .selected { border-color: #111; font-weight: 700; }
</style>
