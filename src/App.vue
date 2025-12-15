<script setup>
import { ref, reactive, computed, watch } from 'vue';
import TodoItem from './components/TodoItem.vue';

const CLE_LOCALSTORAGE_TACHES = 'todolist:taches';
const CLE_LOCALSTORAGE_PROCHAIN_ID = 'todolist:prochainId';

const tachesInitiales = [
  { id: 1, texte: 'Apprendre Vue.js', terminee: true, ordre: 1 },
  { id: 2, texte: 'Créer la Todolist', terminee: false, ordre: 2 },
  { id: 3, texte: 'Ajouter le tri', terminee: false, ordre: 3 },
];

const taches = reactive(tachesInitiales);
watch(
  taches,
  (nouvellesTaches) => {
    localStorage.setItem(CLE_LOCALSTORAGE_TACHES, JSON.stringify(nouvellesTaches));
  },
  { deep: true }
);
const nouvelleTache = ref('');
const triCritere = ref('manuel');
const prochainId = ref(
  tachesInitiales.reduce((max, t) => (t.id > max ? t.id : max), 0) + 1
);
watch(prochainId, (nouvelleValeur) => {
  localStorage.setItem(CLE_LOCALSTORAGE_PROCHAIN_ID, String(nouvelleValeur));
});

const nombreTotalTaches = computed (() =>{
  const totalTaches = taches.length;
  return totalTaches;
});

const nombreTachesTerminees = computed (()=>{
  const totalTachesTerminee = taches.filter(t => t.terminee).length;
  return totalTachesTerminee;
})

const aDesTaches = computed (() =>{
 return taches.length === 0 ? true : false;
})

const  peutUtiliserTriManuel = computed (() => {
  return triCritere.value !== "manuel"? true : false;
})

const tachesTriees = computed(() => {

    const critere = triCritere.value;
    return taches.toSorted((a, b) => {
        switch (critere) {
            case 'manuel':
                return a.ordre - b.ordre;
            case 'creation':
                return a.id - b.id;
            case 'libelleAsc':
                return a.texte.localeCompare(b.texte);
            case 'libelleDesc':
                return b.texte.localeCompare(a.texte);
            case 'terminee':
                if (a.terminee !== b.terminee) {
                    return a.terminee - b.terminee;
                }
                return a.texte.localeCompare(b.texte);
            default:
                return a.ordre - b.ordre;
        }
    });
});

function chargerLocalStorage() {
  const tachesSauvegardees = localStorage.getItem(CLE_LOCALSTORAGE_TACHES);
  if (tachesSauvegardees) {
    const data = JSON.parse(tachesSauvegardees);

    taches.splice(0, taches.length, ...data);
  }

  const prochainIdSauvegarde = localStorage.getItem(CLE_LOCALSTORAGE_PROCHAIN_ID);
  if (prochainIdSauvegarde) {

    prochainId.value = parseInt(prochainIdSauvegarde);
  }

}

chargerLocalStorage();

function ajouterTache() {
  if (nouvelleTache.value.trim() === '') return;

  const nouvelleTacheObj = {
    id: prochainId.value,
    texte: nouvelleTache.value.trim(),
    terminee: false,
    ordre: prochainId.value,
  };

  taches.push(nouvelleTacheObj);

  prochainId.value++;
  nouvelleTache.value = '';
}

function basculerTerminee(id) {
  const tache = taches.find(t => t.id === id);
  if (tache) {
    tache.terminee = !tache.terminee;
     }
}

function supprimerTache(id) {
  const index = taches.findIndex(t => t.id === id);
  if (index !== -1) {
    taches.splice(index, 1);
  }
}

function echangerOrdre(taches, indexA, indexB) {
  const tempOrdre = taches[indexA].ordre;
  taches[indexA].ordre = taches[indexB].ordre;
  taches[indexB].ordre = tempOrdre;
}

function monter(id) {
  const index = taches.findIndex(t => t.id === id);
  if (index > 0) {
    echangerOrdre(taches, index, index - 1);
  }
}

function descendre(id) {
  const index = taches.findIndex(t => t.id === id);
  if (index < taches.length - 1) {
    echangerOrdre(taches, index, index + 1);
  }
}

</script>

<template>
  <div class="container">
    <h2>Todolist</h2>

    <form @submit.prevent="ajouterTache" class="form-add">
      <input
        type="text"
        v-model="nouvelleTache"
        placeholder="Nouvelle tâche..."
      />
      <button :disabled="nouvelleTache.trim() === ''">Ajouter</button>
    </form>

    <hr />

    <div class="compteurs">
      <p>Total : <strong>{{ nombreTotalTaches }}</strong></p>
      <p>Terminées : <strong>{{ nombreTachesTerminees }}</strong></p>
    </div>

    <div class="tri-controls">
      <label for="select-tri">Trier par :</label>
      <select id="select-tri" v-model="triCritere" >
        <option value="manuel">Ordre personnalisé</option>
        <option value="creation">Ordre de création</option>
        <option value="libelleAsc">Libellé A→Z</option>
        <option value="libelleDesc">Libellé Z→A</option>
        <option value="terminee">Non terminées d'abord</option>
      </select>
      <button @click="appliquerTri">Appliquer</button>
      <p class="info-tri">
        <small>Les flèches ⬆ et ⬇ sont actives uniquement en mode "Ordre personnalisé".</small>
      </p>
    </div>

    <hr />

    <p v-if="aDesTaches" class="empty-message">Aucune tâche à afficher</p>

    <ul v-else class="taches-list">
     <TodoItem
      v-for="tache in tachesTriees"
        :key="tache.id"
        :id="tache.id"
        :texte="tache.texte"
        :terminee="tache.terminee"
        :class="{ terminee: tache.terminee }"
        :peut-utiliser-tri-manuel="peutUtiliserTriManuel"
        @demanderSuppression="supprimerTache"
        @demanderChangementStatut="basculerTerminee"
        @demenderMonter="monter"
        @demenderDescendre="descendre"
         />
    </ul>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: sans-serif;
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

hr {
  border: 0;
  border-top: 1px solid #eee;
  margin: 20px 0;
}

.form-add, .tri-controls {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-bottom: 15px;
}

.form-add input {
  flex-grow: 1;
  padding: 8px;
  border: 1px solid #ccc;
}

.compteurs p {
    display: inline-block;
    margin-right: 15px;
}

.info-tri {
    font-style: italic;
    color: #666;
    margin-top: 5px;
}

.actions {
  display: flex;
  gap: 5px;
}

.taches-list {
  list-style: none;
  padding: 0;
}

.taches-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  margin-bottom: 8px;
  border: 1px solid #f0f0f0;
  border-radius: 4px;
  background-color: #fff;
  transition: all 0.3s;
}

.taches-list li.terminee {
  background-color: #f9f9f9;
}

.texte {
    flex-grow: 1;
    margin-right: 15px;
}

.taches-list li.terminee .texte {
  text-decoration: line-through;
  color: #a0a0a0;
}

button {
  padding: 5px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  background-color: #f5f5f5;
  transition: background-color 0.2s;
}

</style>
