<script setup>


</script>

<template>
    <header>
<h1 class="text-gradient">SMOLGRAM</h1>
</header>
<main>
    <!-- here slot renders data from App.vue..that are within the  <layout> tag -->
    <slot/>
</main>
<footer>
    <small>Created by</small>
    <a href="https://www.github.com/jamezmca/" target="_blank">
         <img alt="pfp" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYuuViB2RqMbyf-VxzPNyWv3g1NtKY8KEKbw&s"/>
         <p>jamezmca</p>
         <i class="fa-brands fa-github"></i>
    </a>
</footer>
</template>

<style scoped>
     header, footer, main {
        padding: 1rem;
        width: 100%;
        max-width: 600px;
        margin: 0 auto;
    }

    main{
        flex:1;
    }
     footer {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        align-items: center;
        padding: 2rem 0;
        padding-bottom: 3rem;
    }

    footer a{
        display:flex;
        align-items: center;
        gap:0.5rem;
        padding: 0.3rem;
        padding-right: 0.5rem;
        background: var(--background-muted);
        border-radius: 4rem;
        border: 1px solid transparent;
        transition-duration: 200ms;
        text-decoration: none;
    }


    footer a:hover {
        border-color: var(--color-link);
    }

    footer a img {
        max-width: 30px;
        aspect-ratio: 1 / 1;
        border-radius: 100%;
    }


</style>