<script setup>
const contacto = {
  direccion: 'Calle del Café, 12, 46001 Valencia',
  telefono: '960 00 00 00',
  email: 'hola@cafedelbarrio.example',
}

// Mapa de OpenStreetMap incrustado (zona de ejemplo)
const mapa =
  'https://www.openstreetmap.org/export/embed.html?bbox=-0.3830%2C39.4660%2C-0.3690%2C39.4740&layer=mapnik&marker=39.4699%2C-0.3763'
</script>

<template>
  <section id="contacto" class="py-5">
    <div class="container">
      <h2 class="text-center fw-bold mb-4">Dónde estamos</h2>
      <div class="row g-4 align-items-center">
        <div class="col-12 col-lg-5">
          <ul class="list-unstyled fs-5 mb-0">
            <li class="mb-3"><strong>Dirección:</strong><br />{{ contacto.direccion }}</li>
            <li class="mb-3">
              <strong>Teléfono:</strong><br />
              <a :href="`tel:${contacto.telefono.replaceAll(' ', '')}`">{{ contacto.telefono }}</a>
            </li>
            <li>
              <strong>Email:</strong><br />
              <a :href="`mailto:${contacto.email}`">{{ contacto.email }}</a>
            </li>
          </ul>
        </div>
        <div class="col-12 col-lg-7">
          <div class="ratio ratio-16x9 rounded overflow-hidden shadow-sm">
            <iframe :src="mapa" title="Mapa con la ubicación de la cafetería" loading="lazy"></iframe>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
