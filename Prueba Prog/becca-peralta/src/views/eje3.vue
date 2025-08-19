<script setup>
import { ref } from 'vue'
var presupuesto=ref("")

</script>

<template>
  <h1>ejercicio 3</h1>
  <div>
    <form>
      <h2>Presupuesto Total</h2>
      <input type="number" name="Presupuesto" id="" v-model="presupuesto">
      <br>
      <h2>Presupuesto Ginecología</h2>
      {{ presupuesto*0.4 }}
      <br>
      <h2>Presupuesto Traumatología</h2>
      {{ presupuesto*0.3 }}
      <br>
      <h2>Presupuesto Pediatría</h2>
      {{ presupuesto*0.3 }}
    </form>
    

    <h2>
      
    </h2>
  </div>
</template>
