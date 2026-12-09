<script setup>
const anio = new Date().getFullYear()

const redes = [
  { nombre: 'Instagram', url: 'https://www.instagram.com/' },
  { nombre: 'Facebook', url: 'https://www.facebook.com/' },
  { nombre: 'WhatsApp', url: 'https://wa.me/' },
]
</script>

<template>
  <footer class="bg-dark text-light py-4">
    <div class="container">
      <div class="row align-items-center gy-3 text-center text-md-start">
        <div class="col-12 col-md-6">
          <p class="fw-bold mb-1"><span aria-hidden="true">☕</span> Café del Barrio</p>
          <p class="small mb-0">Calle del Café, 12, 46001 Valencia · 960 00 00 00</p>
        </div>
        <div class="col-12 col-md-6 text-md-end">
          <ul class="list-inline mb-2">
            <li v-for="red in redes" :key="red.nombre" class="list-inline-item">
              <a class="link-light" :href="red.url" target="_blank" rel="noopener noreferrer">{{ red.nombre }}</a>
            </li>
          </ul>
          <p class="small mb-0">© {{ anio }} Café del Barrio. Todos los derechos reservados.</p>
        </div>
      </div>
    </div>
  </footer>
</template>
