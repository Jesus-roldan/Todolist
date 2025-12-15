<script setup>
    const props = defineProps({
        id: { type: Number, required: true },
        texte: { type: String, required: true },
        terminee: { type: Boolean, required: true },
        ordre: {type: Number, required: true},
        peutUtiliserTriManuel: { type: Boolean, required: true }
    })

    const emit = defineEmits([
        'demanderSuppression',
        'demanderChangementStatut',
        'demenderMonter',
        'demenderDescendre',
    ]);

    const demanderSuppression = () =>
  {
      emit('demanderSuppression', props.id);
  };
  const demanderChangementStatut = () =>
  {
      emit('demanderChangementStatut', props.id);
  };
  const demenderMonter = () =>
  {
      emit('demenderMonter', props.id);
  };
  const demenderDescendre = () =>
  {
      emit('demenderDescendre', props.id);
  };


</script>

<template>
    <li>
        <span class="texte">{{texte}}</span>

        <div class="actions">
          <button
            @click="demenderMonter"
            :disabled="peutUtiliserTriManuel"
          >
            ⬆
          </button>
          <button
            @click="demenderDescendre"
            :disabled="peutUtiliserTriManuel"
          >
            ⬇
          </button>

          <button @click="demanderChangementStatut" class="btn-toggle">
            {{ props.terminee ? '↻' : '✔' }}
          </button>

          <button @click="demanderSuppression" class="btn-delete">
            🗑 Supprimer
          </button>
        </div>
      </li>

</template>

<style scoped>

.actions {
  display: flex;
  gap: 5px;
}

button:hover:not([disabled]) {
  background-color: #e0e0e0;
}

button[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-toggle {
    background-color: #d4edda;
    border-color: #c3e6cb;
    color: #155724;
}

.btn-delete {
    background-color: #f8d7da;
    border-color: #f5c6cb;
    color: #721c24;
}

</style>
