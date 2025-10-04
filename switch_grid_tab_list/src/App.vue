<script setup>
import {ref, shallowRef} from 'vue'
import ListeView from './components/ListeView.vue';
import GrilleView from './components/GrilleView.vue';
import TableView from './components/TableView.vue';
const tabs=ref(["Cheval", "Chien", "Chat", "Mouton"])
const view= shallowRef(ListeView)
</script>

<template>
  <div>
    <p>
   <button @click="view=ListeView">Liste</button>
     <button @click="view=GrilleView">Grille</button> 
   <button @click="view=TableView">Tableau</button>
  </p> 

   
  <component :is="view" :list="tabs"></component>

 </div>
</template>

<style scoped>

 
</style>