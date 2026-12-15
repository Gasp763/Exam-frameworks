<script setup>
import { useRouter } from 'vue-router'
import { ref } from 'vue'
const router = useRouter()
import film from '../fiche.json'
function goToFilm (films){
    router.push("/films/" + films.id);
    console.log(films.id);
}

const actifGenre = ref('');


function changeGenre(genre) {
    if (actifGenre.value === genre){
        actifGenre.value = '';
    } else {
        actifGenre.value = genre;
    }
    console.log(actifGenre);
}
</script>

<template>
    <div class="body">
        <div v-if="$route.path !== '/films'">
        <div class="divFiltre">
            <span class="filtre">Filtres:</span>
            <ul>
                <li @click="changeGenre('Action')" :class="{actif : actifGenre === 'Action'}">Action</li>
                <li @click="changeGenre('Animation')" :class="{actif : actifGenre === 'Animation'}">Animation</li>
                <li @click="changeGenre('Science-fiction')" :class="{actif : actifGenre === 'Science-fiction'}">Science-Fiction</li>
                <li @click="changeGenre('Comédie')" :class="{actif : actifGenre === 'Comédie'}">Comédie</li>
                <li @click="changeGenre('Horreur')" :class="{actif : actifGenre === 'Horreur'}">Horreur</li>
                <li @click="changeGenre('Romance')" :class="{actif : actifGenre === 'Romance'}">Romance</li>
                <li @click="changeGenre('Fantastique')" :class="{actif : actifGenre === 'Fantastique'}">Fantastique</li>
            </ul>
        </div>
    </div>
    <!--<h2>Top 5 de la semaine</h2>-->
    <!--<div></div>  Mettre le top 5 dans le div -->
    <h2>Catalogue des films:</h2>
    <ul class="divUl" :class="{actifUl : actifGenre !==''}">
        <li v-for="films in film" :key="films" @click="goToFilm(films)">
            <div class="divImg" v-if="actifGenre === '' || films.genre[0] === actifGenre || films.genre[1] === actifGenre">
                <img v-bind:src="films.image">
                <div class="divFilm"> <p class="filmName" >{{ films.nom }}</p> </div>
                <div class="genre"><p v-for="genre in films.genre" :key="genre">{{ genre }}</p></div>
            </div>
        </li>
    </ul>
    </div>
</template>

<style scoped>

@import url('https://fonts.googleapis.com/css2?family=Albert+Sans:ital,wght@0,100..900;1,100..900&family=Bowlby+One&display=swap');

:global(body){
    background-color: rgb(19, 19, 19);
}
.actif{
    border: 2px solid rgba(255, 0, 0, 0.629);
    border-radius: 10px;
    background-color: rgba(255, 0, 0, 0.136);
}
.body {
    margin-top: 10px;
    margin-left: 30px;
    margin-right: 30px;
    color: rgb(224, 224, 224);
}
.divUl {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    padding: 20px;
}
.actifUl{
    justify-content: flex-start;
}
.divUl li:empty {
    display: none;
}
.divFilm {
    display: flex;
    justify-content: center;
}

.filmName {
    font-size: 20px;
    margin-top: 10px;
    font-family: 'albert sans';
    font-weight: 600;
}

.divFiltre{
    display: flex;
    flex-direction: row;
    align-items: center;
}

.filtre{
    margin-right: 20px;
    font-size: 20px;
    font-weight: 700;
}
.genre{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    margin-top: -25px;
}

p {
    max-width: 20ch;
}

img {
    width: 204px;
    height: 330px;
    object-fit: cover;
    border: solid 2px white;
    border-radius: 10px;
}

ul {
    list-style: none;
    padding: 0;
    display: flex;
    align-items: center;
    gap: 35px;
    flex-wrap: wrap;
}
li{
    cursor: pointer;
    box-sizing: border-box;
    padding: 10px;
    font-weight: 500;
}

h2{
    margin-top: 80px;
    margin-bottom: 40px;
}


</style>