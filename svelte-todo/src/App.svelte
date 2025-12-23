<script>
  import TodoForm from './components/TodoForm.svelte';
  import FilterBar from './components/FilterBar.svelte';
  import TodoList from './components/TodoList.svelte';

  /** @type {{id: string, text: string, done: boolean}[]} */
  let todos = [
    { id: crypto.randomUUID(), text: 'Apprendre Svelte', done: false },
    { id: crypto.randomUUID(), text: 'Faire un mini-projet', done: true },
  ];

  /** @type {'all'|'active'|'done'} */
  let filter = 'all';

  function addTodo(text) {
    const trimmed = text.trim();
    if (!trimmed) return;
    todos = [{ id: crypto.randomUUID(), text: trimmed, done: false }, ...todos];
  }

  function deleteTodo(id) {
    todos = todos.filter(t => t.id !== id);
  }

  function toggleTodo(id) {
    todos = todos.map(t => (t.id === id ? { ...t, done: !t.done } : t));
  }

  $: filteredTodos =
    filter === 'all'
      ? todos
      : filter === 'active'
      ? todos.filter(t => !t.done)
      : todos.filter(t => t.done);

  $: remaining = todos.filter(t => !t.done).length;
</script>

<main class="wrap">
  <header class="head">
    <h1>Todo</h1>
    <p class="sub">{remaining} restante(s)</p>
  </header>

  <TodoForm on:add={(e) => addTodo(e.detail)} />

  <FilterBar {filter} on:change={(e) => (filter = e.detail)} />

  {#if todos.length === 0}
    <p class="empty">Aucune tâche. Ajoute-en une 👇</p>
  {:else}
    <TodoList
      todos={filteredTodos}
      on:toggle={(e) => toggleTodo(e.detail)}
      on:delete={(e) => deleteTodo(e.detail)}
    />
  {/if}
</main>

<style>
  .wrap { max-width: 680px; margin: 40px auto; padding: 0 16px; font-family: system-ui, Arial; }
  .head { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; }
  h1 { margin: 0; font-size: 32px; }
  .sub { margin: 0; opacity: 0.7; }
  .empty { margin-top: 18px; opacity: 0.75; }
</style>
