<script setup>
import Producto from './Producto.vue'
import espresso from '../assets/espresso.svg'
import capuchino from '../assets/capuchino.svg'
import te from '../assets/te.svg'
import zumo from '../assets/zumo.svg'
import croissant from '../assets/croissant.svg'
import tarta from '../assets/tarta.svg'
import tostada from '../assets/tostada.svg'
import bocadillo from '../assets/bocadillo.svg'

const productos = [
  { id: 1, nombre: 'Espresso', descripcion: 'Café corto e intenso de tueste natural.', precio: 1.5, imagen: espresso, nuevo: false, vegano: true },
  { id: 2, nombre: 'Capuchino', descripcion: 'Espresso con leche cremosa y espuma.', precio: 2.2, imagen: capuchino, nuevo: false, vegano: false },
  { id: 3, nombre: 'Té matcha latte', descripcion: 'Té verde matcha con bebida de avena.', precio: 3.2, imagen: te, nuevo: true, vegano: true },
  { id: 4, nombre: 'Zumo de naranja', descripcion: 'Naranjas exprimidas al momento.', precio: 2.8, imagen: zumo, nuevo: false, vegano: true },
  { id: 5, nombre: 'Croissant de mantequilla', descripcion: 'Hojaldrado, recién horneado cada mañana.', precio: 1.9, imagen: croissant, nuevo: false, vegano: false },
  { id: 6, nombre: 'Tarta de zanahoria', descripcion: 'Con nueces y crema de queso.', precio: 3.8, imagen: tarta, nuevo: true, vegano: false },
  { id: 7, nombre: 'Tostada de aguacate', descripcion: 'Pan de masa madre, aguacate y semillas.', precio: 4.5, imagen: tostada, nuevo: false, vegano: true },
  { id: 8, nombre: 'Bocadillo de jamón', descripcion: 'Jamón serrano y tomate rallado.', precio: 4.2, imagen: bocadillo, nuevo: false, vegano: false },
]
</script>

<template>
  <section id="carta" class="py-5">
    <div class="container">
      <h2 class="text-center fw-bold mb-4">Nuestra carta</h2>
      <div class="row g-4">
        <Producto v-for="producto in productos" :key="producto.id" :producto="producto" />
      </div>
    </div>
  </section>
</template>
