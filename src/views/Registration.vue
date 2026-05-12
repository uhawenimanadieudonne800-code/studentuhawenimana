<template>
  <div class='container'>
    <h2>Room Registration</h2>

    <form @submit.prevent='submitForm'>
      <input type='text' v-model='name' placeholder='Customer Name' required />

      <input type='number' v-model='room' placeholder='Room Number' required />

      <input type='date' v-model='date' required />

      <button type='submit'>Register Room</button>
    </form>

    <p v-if='message'>{{ message }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const room = ref('')
const date = ref('')
const message = ref('')

const submitForm = () => {
  message.value = `Room ${room.value} registered successfully for ${name.value}`
}
</script>

<style>
form {
  display: flex;
  flex-direction: column;
  width: 300px;
}
input, button {
  margin: 10px 0;
  padding: 10px;
}
button {
  background: darkblue;
  color: white;
  border: none;
}
</style>