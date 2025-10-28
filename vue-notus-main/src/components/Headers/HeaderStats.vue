<template>
  <!-- Header -->
  <div class="relative bg-emerald-600 md:pt-32 pb-32 pt-12">
    <div class="px-4 md:px-10 mx-auto w-full">
      <div>
        <!-- Card stats personalizadas -->
        <div class="flex flex-wrap">
          <div class="w-full lg:w-3/12 px-4">
            <CardStats
              titulo="Incidencias Totales"
              cantidad="4"
              icono="fas fa-exclamation-triangle"
              colorFondoIcono="bg-red-500"
              cambioPorcentaje="5.2"
              direccion="up"
              colorCambio="text-emerald-500"
              descripcion="Últimos 30 días"
            />
          </div>
          <div class="w-full lg:w-3/12 px-4">
            <CardStats
              titulo="Pendientes"
              cantidad="3"
              icono="fas fa-hourglass-half"
              colorFondoIcono="bg-yellow-500"
              cambioPorcentaje="2.1"
              direccion="down"
              colorCambio="text-red-500"
              descripcion="Semana pasada"
            />
          </div>
          <div class="w-full lg:w-3/12 px-4">
            <CardStats
              titulo="En Proceso"
              cantidad="0"
              icono="fas fa-cogs"
              colorFondoIcono="bg-blue-500"
              colorIcono="text-white"
              cambioPorcentaje="1.3"
              direccion="up"
              colorCambio="text-emerald-500"
              descripcion="Mes pasado"
            />
          </div>
          <div class="w-full lg:w-3/12 px-4">
            <CardStats
              titulo="Resueltas"
              cantidad="1"
              icono="fas fa-check"
              colorFondoIcono="bg-green-500"
              colorIcono="text-white"
              cambioPorcentaje="3.7"
              direccion="up"
              colorCambio="text-emerald-500"
              descripcion="Últimos 30 días"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import CardStats from "@/components/Cards/CardStats.vue";

export default {
  components: {
    CardStats,
  },
};
</script>
