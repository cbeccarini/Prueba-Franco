<script setup>
import { ref } from 'vue'
var not1=ref("")
var not2=ref("")
var not3=ref("")
</script>

<template>
  <h1>ejercicio 1</h1>
  <div>
    <form>
      <h2>Nota 1</h2>
      <input type="number" name="Nota 1" id="" v-model="not1">
      <br>
      <h2>Nota 2</h2>
      <input type="number" name="Nota 2" id="" v-model="not2">
      <br>
      <h2>Nota 3</h2>
      <input type="number" name="Nota 3" id="" v-model="not3">
      <br>
      <h2>Promedio</h2>
      {{ (not1+not2+not3)/3 }}
    </form>
    <p v-if="((not1+not2+not3)/3)<4">
      desaprobado
    </p>
    <p v-else-if="((not1+not2+not3)/3)>=4 && ((not1+not2+not3)/3)<7">
      regular
    </p>
    <p v-else-if="((not1+not2+not3)/3)>=7">
      promocionado
    </p>
    <h2>Nota Mayor</h2>
    <p v-if="not1>not2&&not1>not3">
      {{not1}}
    </p>
    <p v-else-if="not2>not1&&not2>not3">
      {{not2}}
    </p>
    <p v-else-if="not3>not2&&not3>not1">
      {{not3}}
    </p>
  </div>
</template>
