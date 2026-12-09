<script setup>
import NavBar from './components/NavBar.vue'
import Carrusel from './components/Carrusel.vue'
import Carta from './components/Carta.vue'
import Horario from './components/Horario.vue'
import Contacto from './components/Contacto.vue'
import PieDePagina from './components/PieDePagina.vue'
</script>

<template>
  <NavBar />
  <main>
    <Carrusel />
    <Carta />
    <Horario />
    <Contacto />
  </main>
  <PieDePagina />
</template>
