<script setup>
const enlaces = [
  { href: '#inicio', texto: 'Inicio' },
  { href: '#carta', texto: 'Carta' },
  { href: '#horario', texto: 'Horario' },
  { href: '#contacto', texto: 'Contacto' },
]
</script>

<template>
  <header>
    <nav class="navbar navbar-expand-lg bg-body-tertiary fixed-top shadow-sm">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#inicio">
          <span aria-hidden="true">☕</span> Café del Barrio
        </a>
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#menu-principal"
          aria-controls="menu-principal"
          aria-expanded="false"
          aria-label="Mostrar u ocultar el menú"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="menu-principal">
          <ul class="navbar-nav ms-auto">
            <li v-for="enlace in enlaces" :key="enlace.href" class="nav-item">
              <a class="nav-link" :href="enlace.href">{{ enlace.texto }}</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </header>
</template>
