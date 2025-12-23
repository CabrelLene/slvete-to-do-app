<script>
  import { createEventDispatcher } from 'svelte';

  const dispatch = createEventDispatcher();
  let text = '';

  function submit() {
    dispatch('add', text);
    text = '';
  }
</script>

<form class="row" on:submit|preventDefault={submit}>
  <input
    placeholder="Ajouter une tâche…"
    bind:value={text}
    maxlength="120"
    autocomplete="off"
  />
  <button type="submit" disabled={!text.trim()}>Ajouter</button>
</form>

<style>
  .row { display: flex; gap: 10px; margin: 16px 0; }
  input { flex: 1; padding: 12px 14px; border: 1px solid #ddd; border-radius: 10px; }
  button { padding: 12px 14px; border-radius: 10px; border: 1px solid #ddd; cursor: pointer; }
  button:disabled { opacity: 0.5; cursor: not-allowed; }
</style>
