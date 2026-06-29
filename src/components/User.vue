<template>

<div class="section">

<h2>User Information</h2>

<p><strong>Name:</strong> {{ user.name }}</p>

<p><strong>Age:</strong> {{ user.age }}</p>

<p><strong>Email:</strong> {{ user.email }}</p>

<input v-model="name" placeholder="Enter name">

<input
type="number"
v-model="age"
placeholder="Enter age">

<input
v-model="email"
placeholder="Enter email">

<button @click="updateUser">

Update User

</button>

</div>

</template>

<script setup>

import { ref } from "vue";
import { useUserStore } from "../stores/userStore";

const user = useUserStore();

const name = ref(user.name);
const age = ref(user.age);
const email = ref(user.email);

function updateUser(){

user.updateName(name.value);
user.updateAge(age.value);
user.updateEmail(email.value);

}

</script>