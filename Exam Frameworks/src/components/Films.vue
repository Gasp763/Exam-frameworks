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
    <h2>PAGE DES FILMS</h2>
    <div v-for="films in film" :key="films.id">
        <div v-if="films.id === id">
            <img v-bind:src="films.image">
            <div>
                <p v-for="genre in films.genre" :key="genre">{{ genre }}</p>
                <h3>{{ films.nom }}</h3>
            </div>
            <div>
                <span>Durée: {{ films.durée }}</span>
                <span>Date de sortie: {{ films.date }}</span>
                <span>Date de sortie: {{ films.réalisateur }}</span>
            </div>
            <div>
                <span> {{ films.résumé }} </span>
            </div>
        </div>
    </div>
</template>

<style scoped>
    img {
    width: 174px;
    height: 300px;
    object-fit: cover;
}
</style>