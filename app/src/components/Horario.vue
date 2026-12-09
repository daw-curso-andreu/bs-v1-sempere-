<script setup>
const horario = [
  { dia: 'Lunes', apertura: '07:30', cierre: '20:00' },
  { dia: 'Martes', apertura: '07:30', cierre: '20:00' },
  { dia: 'Miércoles', apertura: '07:30', cierre: '20:00' },
  { dia: 'Jueves', apertura: '07:30', cierre: '20:00' },
  { dia: 'Viernes', apertura: '07:30', cierre: '21:30' },
  { dia: 'Sábado', apertura: '09:00', cierre: '21:30' },
  { dia: 'Domingo', apertura: '09:00', cierre: '15:00' },
]
</script>

<template>
  <section id="horario" class="py-5 bg-body-tertiary">
    <div class="container">
      <h2 class="text-center fw-bold mb-4">Horario</h2>
      <div class="row justify-content-center">
        <div class="col-12 col-md-8 col-lg-6">
          <div class="table-responsive">
            <table class="table table-striped align-middle mb-0">
              <caption class="visually-hidden">Horario de apertura de la cafetería</caption>
              <thead>
                <tr>
                  <th scope="col">Día</th>
                  <th scope="col">Apertura</th>
                  <th scope="col">Cierre</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="fila in horario" :key="fila.dia">
                  <th scope="row">{{ fila.dia }}</th>
                  <td>{{ fila.apertura }}</td>
                  <td>{{ fila.cierre }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
