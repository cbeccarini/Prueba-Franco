<script setup>
import { ref } from 'vue'
var pesos=ref("")
var pes = ref(0)
var dolares=ref("")
var dolcomp=ref("")
var pesven=ref("")
var dolar=ref(0)
function comprar(){
  var  preciodolar=1300
  pes.value = pesos.value
  dolcomp.value=pes.value/preciodolar
}
function vender(){
  var  preciodolar=1300
  dolar.value = dolares.value
  pesven.value=dolar.value*preciodolar
}
</script>

<template>
  <h1>ejercicio 2</h1>
  <div>
    <form>
      <h2>Pesos en propiedad</h2>
      <input type="number" name="Nota 1" id="" v-model="pesos">
      <br>
      <h2>Dólares en propiedad</h2>
      <input type="number" name="Nota 2" id="" v-model="dolares">
      <br>
      <h2>Precio del Dólar</h2>
      {{ preciodolar }}
      <br>
      <h2>Desea Comprar o Vender?</h2>
      <input type="button" value="Comprar" @click="comprar()">
      <input type="button" value="Vender" @click="vender()">
    </form>
    <h2>
      Dólares Comprados:
      {{ dolcomp }}
      <br>
      Pesos Obtenidos por vender:
      {{ pesven }}
    </h2>
  </div>
</template>
