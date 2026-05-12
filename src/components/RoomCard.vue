<template>
  <div class='room-card'>
    <img :src='image' alt='Room Image' class='room-image' />

    <div class='room-content'>
      <h3>{{ title }}</h3>
      <p>{{ description }}</p>
      <h4>{{ price }}</h4>

      <button @click='bookRoom'>Book Now</button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
  price: String,
  image: String
})

const bookRoom = () => {
  alert('Room booked successfully!')
}
</script>

<style scoped>
.room-card {
  width: 320px;
  border: 1px solid #ddd;
  border-radius: 10px;
  overflow: hidden;
  margin: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  transition: 0.3s;
  background: white;
}

.room-card:hover {
  transform: scale(1.03);
}

.room-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.room-content {
  padding: 15px;
}

.room-content h3 {
  margin: 0;
  color: darkblue;
}

.room-content p {
  color: #555;
  margin: 10px 0;
}

.room-content h4 {
  color: green;
}

button {
  background: darkblue;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: navy;
}
</style>