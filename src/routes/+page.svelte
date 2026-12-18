<script>
    import TodoApp from './TodoApp.svelte';
</script>

<svelte:head>
    <title>Donetick | Your Daily Tasks</title>
    <meta name="theme-color" content="#efd8ff" />
</svelte:head>

<header class="page-header">
    <h1>Donetick</h1>
    <p>Your day, organized beautifully.</p>
</header>

<TodoApp />

<style>
    .page-header {
        text-align: center;
        margin-bottom: 35px;
    }

    .page-header h1 {
        font-size: 42px;
        color: #7141a7;
        margin-bottom: 5px;
    }

    .page-header p {
        color: #765b87;
        font-size: 16px;
    }
</style>
