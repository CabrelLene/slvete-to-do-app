<script>
  import TodoItem from './TodoItem.svelte';
  export let todos = [];
</script>

<ul class="list">
  {#each todos as todo (todo.id)}
    <li>
      <TodoItem {todo} />
    </li>
  {/each}
</ul>

<style>
  .list { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
  li { margin: 0; }
</style>
