<script setup>
import { onBeforeUnmount, ref } from 'vue'

const count = ref(0)
let resetTimer

function addOne() {
  count.value += 1
}



function startReset() {
  clearTimeout(resetTimer)
  resetTimer = setTimeout(() => {
    count.value = 0
    resetTimer = undefined
  }, 1000)
}

function cancelReset() {
  clearTimeout(resetTimer)
  resetTimer = undefined
}

onBeforeUnmount(cancelReset)
</script>

<template>
  <main class="counter">
    <h1>Счётчик со сбросом</h1>
    <button class="number" type="button" :aria-label="`Счётчик: ${count}`" @mouseenter="startReset" @mouseleave="cancelReset">
      {{ count }}
    </button>
    <button class="add" type="button" aria-label="Прибавить один" @click="addOne">
      <img src="/1.png" alt="" />
    </button>
    <button @click="count--">-</button>
  </main>
</template>
//