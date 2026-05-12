<template>
  <header>
    <img src='D:\studentuhawenimana\src\assets\loGO.jpg' width='20%' height='10%'/>
    <h1>UBUMWE Hotel</h1>
    <nav>
      <router-link to='/'>Home</router-link>
      <router-link to='/about'>About</router-link>
      <router-link to='/contact'>Contact</router-link>
      <router-link to='/registration'>Registration</router-link>
    </nav>
  </header>
</template>

<style>
header {
  background: darkblue;
  color: white;
  padding: 15px;
}
nav a {
  color: white;
  margin: 10px;
  text-decoration: none;
  text-align:center;
  padding-left:10px;
}
nav{
  text-align:right;
}
img{
  border-radius: 15px;
}
</style>