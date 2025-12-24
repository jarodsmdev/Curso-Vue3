<script>
  export default {
    data: () => ({
      contador: 10
    }),
    methods: {
      incrementar() {
        this.contador++;
      },
      decrementar() {
        this.contador--;
      },
      reset(){
        this.contador = 10;
      }
    }
  }
</script>

<template>
  <div class="container">
    <img src="../src/assets/logo.png" alt="logo vue" width="125" height="125" />
    <small>
      <h1>Hola mundo desde Vue.js 3</h1>
    </small>
    <hr />
    <h2>Contador: {{ contador }}</h2>
    <button @click="incrementar">+1</button>
    <button @click="decrementar">-1</button>
    <button @click="reset">Reset</button>
  </div>
</template>

<style scoped>

.container {
  text-align: center;
}

h1 {
  font-weight: bold;
}

img {
  margin-top: 40px;
  border-radius: 50%;
}

small {
  color: #666;
}

h2 {
  font-size: 2.5rem;
}

button {
  font-size: 2rem;
  margin: 0px 6px;
  padding: 10px 20px;
}

button:hover {
  cursor: pointer;
}
</style>
