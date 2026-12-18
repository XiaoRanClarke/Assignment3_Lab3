<script>
  import { onMount } from 'svelte';

  let todoItem = $state('');
  let todoList = $state([]);
  let ready = $state(false);

  let remainingCount = $derived(
    todoList.filter((item) => !item.done).length
  );

  // Load saved tasks when the app opens
  onMount(() => {
    const savedTasks = localStorage.getItem('donetick-tasks');

    if (savedTasks) {
      try {
        todoList = JSON.parse(savedTasks);
      } catch {
        todoList = [];
      }
    }

    ready = true;
  });

  // Save tasks whenever they change
  $effect(() => {
    if (ready) {
      localStorage.setItem(
        'donetick-tasks',
        JSON.stringify(todoList)
      );
    }
  });

  function addItem(event) {
    event.preventDefault();

    const trimmed = todoItem.trim();
    if (!trimmed) return;

    todoList.push({
      id: crypto.randomUUID(),
      text: trimmed,
      done: false
    });

    todoItem = '';
  }

  function removeItem(id) {
    todoList = todoList.filter((item) => item.id !== id);
  }

  function clearCompleted() {
    todoList = todoList.filter((item) => !item.done);
  }
</script>


<main class="todo-app">
  <form onsubmit={addItem} class="add-form">
    <input
      type="text"
      name="todo-item"
      aria-label="New to-do item"
      placeholder="What needs to be done?"
      bind:value={todoItem}
    />
    <button type="submit" disabled={!todoItem.trim()}>Add</button>
  </form>

  {#if todoList.length > 0}
    <ul class="todo-list">
      {#each todoList as item (item.id)}
        <li class="todo-item">
          <label>
            <input type="checkbox" bind:checked={item.done} />
            <span class:done={item.done}>{item.text}</span>
          </label>
          <button
            type="button"
            class="delete-btn"
            aria-label={`Delete "${item.text}"`}
            onclick={() => removeItem(item.id)}
          >
            &times;
          </button>
        </li>
      {/each}
    </ul>

    <footer class="todo-footer">
      <span>{remainingCount} {remainingCount === 1 ? 'item' : 'items'} left</span>
      {#if todoList.some((item) => item.done)}
        <button type="button" class="clear-btn" onclick={clearCompleted}>
          Clear completed
        </button>
      {/if}
    </footer>
  {:else}
    <p class="empty-state">You haven't added any tasks</p>
  {/if}
</main>

<style>
  .todo-app {
    max-width: 400px;
    margin: 2px auto;
    font-family: Helvetica;
  }

  .add-form {
    display: flex;
    gap: 10px;
    margin-bottom: 10px;
  }

  input[type="text"] {
    flex: 1;
    padding: 10px 20px;
    border: 1px solid #525252;
    border-radius: 4px;
    font-size: 17px;
  }

  button {
    padding: 0.5px 1px;
    border-radius: 4px;
    border: none;
    background: #cfabe6;
    color: rgb(143, 117, 175);
    font-size: 20px;
    cursor: pointer;
  }

  button:disabled {
    background: #b0b0b0;
    cursor: not-allowed;
  }

  .todo-list {
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .todo-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.5px 0;
    border-bottom: 1px solid #7141a7;
  }

  .todo-item label {
    display: flex;
    align-items: center;
    gap: 0.5px;
    cursor: pointer;
    flex: 1;
  }

  .done {
    color: #7717ab;
    text-decoration: line-through;
  }

  .delete-btn {
    background: transparent;
    color: #7f1ad1;
    padding: 0.25rem 0.5rem;
    font-size: 25px;
    line-height: 1;
  }

  .delete-btn:hover {
    background: rgb(248, 238, 255);
  }

  .todo-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 1rem;
    font-size: 0.875rem;
    color: #5d1e76;
  }

  .clear-btn {
    background: transparent;
    color: #4e1e76;
    padding: 0.25rem 0.5rem;
    font-size: 0.875rem;
    text-decoration: underline;
  }

  .empty-state {
    text-align: center;
    color: #511e76;
    font-style: italic;
  }
</style>