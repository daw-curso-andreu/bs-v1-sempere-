<script setup>
defineProps({
  producto: { type: Object, required: true },
})

const formatoEuros = new Intl.NumberFormat('es-ES', { style: 'currency', currency: 'EUR' })
</script>

<template>
  <div class="col-12 col-md-6 col-lg-4 col-xl-3">
    <div class="card h-100 shadow-sm">
      <img :src="producto.imagen" class="card-img-top" :alt="producto.nombre" />
      <div class="card-body d-flex flex-column">
        <h3 class="card-title h5">
          {{ producto.nombre }}
          <span v-if="producto.nuevo" class="badge text-bg-warning ms-1">Nuevo</span>
          <span v-if="producto.vegano" class="badge text-bg-success ms-1">Vegano</span>
        </h3>
        <p class="card-text">{{ producto.descripcion }}</p>
        <p class="fw-bold fs-5 mt-auto mb-0">{{ formatoEuros.format(producto.precio) }}</p>
      </div>
    </div>
  </div>
</template>
