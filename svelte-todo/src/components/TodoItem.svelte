<script>
  import { createEventDispatcher } from 'svelte';
  export let todo;

  const dispatch = createEventDispatcher();

  const toggle = () => dispatch('toggle', todo.id);
  const del = () => dispatch('delete', todo.id);
</script>

<div class="item">
  <label class="left">
    <input type="checkbox" checked={todo.done} on:change={toggle} />
    <span class:done={todo.done}>{todo.text}</span>
  </label>

  <button class="danger" type="button" on:click={del} aria-label="Supprimer">
    ✕
  </button>
</div>

<style>
  .item { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 12px 14px; border: 1px solid #eee; border-radius: 14px; }
  .left { display: flex; align-items: center; gap: 10px; cursor: pointer; }
  .done { text-decoration: line-through; opacity: 0.6; }
  .danger { border: 1px solid #eee; border-radius: 10px; padding: 8px 10px; cursor: pointer; }
</style>
