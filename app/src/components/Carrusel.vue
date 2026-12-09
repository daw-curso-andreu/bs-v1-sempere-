<script setup>
import cafe from '../assets/cafe.svg'
import dulces from '../assets/dulces.svg'
import local from '../assets/local.svg'

const diapositivas = [
  { imagen: cafe, alt: 'Taza de café recién hecho', titulo: 'Café recién hecho', texto: 'Granos seleccionados, molidos al momento.' },
  { imagen: dulces, alt: 'Tarta casera', titulo: 'Dulces caseros', texto: 'Elaborados cada mañana en nuestro obrador.' },
  { imagen: local, alt: 'Interior del local', titulo: 'Un rincón para quedarse', texto: 'Un espacio acogedor en el corazón del barrio.' },
]
</script>

<template>
  <section id="inicio" class="pt-5 mt-5">
    <div class="container">
      <div id="carrusel-cafeteria" class="carousel slide" data-bs-ride="carousel">
        <div class="carousel-indicators">
          <button
            v-for="(diapositiva, i) in diapositivas"
            :key="diapositiva.titulo"
            type="button"
            data-bs-target="#carrusel-cafeteria"
            :data-bs-slide-to="i"
            :class="{ active: i === 0 }"
            :aria-current="i === 0 ? 'true' : null"
            :aria-label="`Diapositiva ${i + 1}`"
          ></button>
        </div>

        <div class="carousel-inner rounded">
          <div
            v-for="(diapositiva, i) in diapositivas"
            :key="diapositiva.titulo"
            class="carousel-item"
            :class="{ active: i === 0 }"
          >
            <img :src="diapositiva.imagen" class="d-block w-100" :alt="diapositiva.alt" />
            <div class="carousel-caption d-none d-md-block">
              <h2 class="h4">{{ diapositiva.titulo }}</h2>
              <p>{{ diapositiva.texto }}</p>
            </div>
          </div>
        </div>

        <button class="carousel-control-prev" type="button" data-bs-target="#carrusel-cafeteria" data-bs-slide="prev">
          <span class="carousel-control-prev-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Anterior</span>
        </button>
        <button class="carousel-control-next" type="button" data-bs-target="#carrusel-cafeteria" data-bs-slide="next">
          <span class="carousel-control-next-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Siguiente</span>
        </button>
      </div>
    </div>
  </section>
</template>
