<script setup>
import film from '../fiche.json'
defineProps({
  id: {
    type: String,
    required: true
  }
});
</script>

<template>
    <div class="body">
        <RouterLink class="home" to="/" v-if="$route.path !== '/'">Retour à l'accueil</RouterLink>
        <h2>Page du film</h2>
    <div v-for="films in film" :key="films.id">
        <div class="divCont" v-if="films.id === id">
            <img v-bind:src="films.image">
            <div class="divTxt">
                <div class="divGenre">
                    <p class="genre" v-for="genre in films.genre" :key="genre">{{ genre }}</p>
                </div>
                <h3>{{ films.nom }}</h3>
                <div class="divPre">
                    <span>Durée: {{ films.durée }}</span>
                    <span>Date de sortie: {{ films.date }}</span>
                    <span>Date de sortie: {{ films.réalisateur }}</span>
                </div>
                <div class="divRes">
                    <span> {{ films.résumé }} </span>
                </div>
            </div>
        </div>
    </div>
    </div>
</template>

<style scoped>
    img {
        width: 273px;
        height: 500px;
        object-fit: cover;
        border: solid 2px white;
        border-radius: 10px;
    }

    .body {
        margin-left: 30px;
        margin-right: 30px;
        color: rgb(224, 224, 224);
        font-family: 'albert sans';
    }

    .home{
        color: rgb(255, 122, 122);
        text-decoration: none;
        font-size: 20px;
        position: absolute;
        top: 40px;
        left: 150px;
        transition: 0.3s;
    }

    .home:hover{
        color: rgb(224, 224, 224);
        transition: 0.3s;
    }

    .divCont{
        display: flex;
        flex-direction: row;
        align-items: center;
    }

    .divGenre{
        display: flex;
        flex-direction: row;
    }

    .genre{
        margin-left: 40px;
    }

    h3{
        margin-left: 40px;
        font-size: 42px;
        margin-bottom: 0px;
    }

    .divPre{
        display: flex;
        flex-direction: column;
        margin-left: 40px;
    }

    span{
        font-weight: 400;
        margin-bottom: 10px;
    }

    .divRes{
        line-height: 140%;
        margin-top: 40px;
        margin-left: 40px;
        width: 800px;
    }

</style>