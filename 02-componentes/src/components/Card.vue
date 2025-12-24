/** * Single File Component (SFC) for a Card component in Vue.js */
<script>
import Grid from "./Grid.vue";

export default {
  props: {
    url: {
      String,
    },
    nombre: {
      String,
    },
  },
  components: {
    Grid,
  },
};
</script>

<template>
  <Grid>
    <img :src="url" :alt="nombre" />

    <h2>{{ nombre }}</h2>

    <a v-bind:href="url" target="_blank"> Download</a>
  </Grid>
</template>

<style scoped>
img {
  width: 8rem;
  padding: 0.5rem;
  height: 8rem;
}

a {
  text-decoration: none;
  color: #42b983;
  background-color: #301675;
  padding: 0.3rem;
  border-radius: 5px;
  border: 1px solid #42b983;
}
</style>
