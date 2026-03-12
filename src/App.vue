<!-- Single File Component -->
<template>
  <!-- acá va el Html -->
  <main>
    <h1>Hola Vue</h1>
    <h2>El contador está en: <span>{{ contador }}</span> </h2>
    <button v-on:click="aumentar">Aumentar</button>
  </main>
</template>

<script>
// acá va la lógica
export default {
  name: 'App',
  // lo que haya dentro de data serán variables reactivas. Vue escuchará cambios y los mostrará en el template automáticamente
  data() {
    return {
      contador: 0
    }
  },
  methods: {
    aumentar() {
      this.contador++
    }
  }
}
</script>

<style>
/* acá van los estilos */
button {
  background-color: lightcoral;
  padding: 8px 10px;
  border: none;
  border-radius: 5px;
}

button:hover {
  background-color: rgb(127, 67, 67);
}
</style>
