<template>
  <section class="max-w-6xl mx-auto bg-text/80 lg:rounded-xl mt-32 p-16 text-bg">
    <div class="text-center">
      <h1 class="text-3xl font-bold text-center">Peťovy Točky 3.0</h1>
      <p class="text-lg font-semibold -mt-2">Nejlepší řešení pro vaši závislost na gamble stránkách!</p>
      <p>{{ counterStore.count }}</p>
      <p>{{ counterStore.doubleCount }}</p>
      <button @click="counterStore.increment()">Increment</button>
    </div>
  </section>
</template>

<script setup>
import { useCounterStore } from './stores/counter';


const counterStore = useCounterStore()

</script>