<script setup>
    import { ref } from 'vue'
    const movie = ref('');
</script>
<template>
    <div class="body">
        <nav>
            <div class="divNav">
                <h1>Films</h1>
                <form v-if="$route.path !== '/films'">
                    <label for="searchMovie">Rechercher un film</label>
                    <input type="text" id="searchMovie" v-model="movie">
                    <button type="submit">Chercher</button>
                </form>
            </div>
        </nav>
    </div>
</template>

<style>

    @import url('https://fonts.googleapis.com/css2?family=Albert+Sans:ital,wght@0,100..900;1,100..900&family=Bowlby+One&display=swap');

    .body {
        margin-left: 30px;
        margin-right: 30px;
        color: rgb(224, 224, 224);
        font-family: 'albert sans';
    }

    .divNav{
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
        border-bottom: 2px solid white;
    }

    button{
        background-color: red;
        border: none;
        border-radius: 5px;
        margin-left: 20px;
        color: rgb(255, 255, 255);
        font-size: 16px;
        transition: 0.3s;
    }

    button:hover{
        color: red;
        background-color: rgb(255, 255, 255);
        transition: 0.3s;
    }

    label{
        margin-right: 10px;
    }

    h1{
        color: red;
    }
</style>