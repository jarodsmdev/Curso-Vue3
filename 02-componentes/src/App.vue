<template>
  <h1>Componentes</h1>
  <hr />

  <!-- Usando el componente Card.vue -->
  <Card
    url="https://www.svgrepo.com/show/303494/vue-9-logo.svg"
    nombre="Vue.js"
  />

  <Card
    url="https://www.svgrepo.com/show/452156/angular.svg"
    nombre="Angular"
  />

  <Card
    url="https://www.svgrepo.com/show/493719/react-javascript-js-framework-facebook.svg"
    nombre="React"
  />
</template>

<script>
/* Importando el componente Card.vue */
import Card from "./components/Card.vue";

/* Registrando el componente Card */
export default {
  components: {
    Card,
  },
};
</script>
