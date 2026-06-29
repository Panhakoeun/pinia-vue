<template>
<div class="section">

<h2>Counter Store</h2>

<h3>Current Count: {{ counter.count }}</h3>

<h3>Double Count: {{ counter.doubleCount }}</h3>

<button @click="counter.increment()">Increment</button>

<button @click="counter.decrement()">Decrement</button>

<button class="reset" @click="counter.reset()">Reset</button>

</div>
</template>

<script setup>

import { useCounterStore } from "../stores/counterStore";

const counter = useCounterStore();

</script>