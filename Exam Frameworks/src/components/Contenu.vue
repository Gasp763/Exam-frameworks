<script setup>
import { useRouter } from 'vue-router'
import { ref } from 'vue'
const router = useRouter()
import film from '../fiche.json'

function goToFilm (films){
    router.push("/films/" + films.id);
    console.log(films.id);
}

const actifGenre = ref('')

function changeGenre(genre) {
    if (actifGenre.value === genre){
        actifGenre.value = '';
    } else {
        actifGenre.value = genre;
    }
    console.log(actifGenre.value);
}

</script>

<template>
    <div v-if="$route.path !== '/films'">
        <div>
            <span>Filtres:</span>
            <ul >
                <li @click="changeGenre('Action')">Action</li>
                <li @click="changeGenre('Animation')">Animation</li>
                <li @click="changeGenre('Science-Fiction')">Science-Fiction</li>
                <li @click="changeGenre('Comédie')">Comédie</li>
                <li @click="changeGenre('Horreur')">Horreur</li>
                <li @click="changeGenre('Romance')">Romance</li>
                <li @click="changeGenre('Fantastique')">Fantastique</li>
            </ul>
        </div>
    </div>
    <!--<h2>Top 5 de la semaine</h2>-->
    <!--<div></div>  Mettre le top 5 dans le div -->
    <h2>Films</h2>
    <ul>
        <li v-for="films in film" :key="films" @click="goToFilm(films)">
            <div v-if="actifGenre === '' || films.genre[0] === actifGenre || films.genre[1] === actifGenre">
                <img v-bind:src="films.image">
                <div class="divFilm"> <p class="filmName" >{{ films.nom }}</p> </div>
                <p v-for="genre in films.genre" :key="genre">{{ genre }}</p>
            </div>
        </li>
    </ul>
</template>

<style scoped>

.filmName {
    font-size: 20px;
}

p {
    max-width: 20ch;
}

img {
    width: 174px;
    height: 300px;
    object-fit: cover;
}

ul {
    list-style: none;
    padding: 0;
    display: flex;
    gap: 35px;
}
li{
    cursor: pointer;
}


</style>