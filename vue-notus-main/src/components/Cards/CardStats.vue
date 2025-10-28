<template>
  <div class="relative flex flex-col min-w-0 break-words bg-white rounded mb-6 xl:mb-0 shadow-lg">
    <div class="flex-auto p-4">
      <div class="flex flex-wrap">
        <div class="relative w-full pr-4 max-w-full flex-grow flex-1">
          <h5 class="text-blueGray-400 uppercase font-bold text-xs">
            {{ titulo }}
          </h5>
          <span class="font-semibold text-xl text-blueGray-700">
            {{ cantidad }}
          </span>
        </div>
        <div class="relative w-auto pl-4 flex-initial">
          <div
            class="text-white p-3 text-center inline-flex items-center justify-center w-12 h-12 shadow-lg rounded-full"
            :class="colorFondoIcono"
          >
            <i :class="`${icono} ${colorIcono}`" class="text-lg"></i>

          </div>
        </div>
      </div>
      <p class="text-sm text-blueGray-400 mt-4">
        <span class="mr-2" :class="colorCambio">
          <i :class="`${icono} ${colorIcono}`" class="text-lg !important"></i>

          {{ cambioPorcentaje }}%
        </span>
        <span class="whitespace-nowrap">{{ descripcion }}</span>
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: "CardStats",
  props: {
    titulo: {
      type: String,
      default: "Incidencias"
    },
    cantidad: {
      type: [String, Number],
      default: "0"
    },
    icono: {
      type: String,
      default: "fas fa-exclamation-triangle"
    },
    colorFondoIcono: {
      type: String,
      default: "bg-red-500"
    },
    cambioPorcentaje: {
      type: String,
      default: "0.0"
    },
    direccion: {
      type: String,
      default: "up"
    },
    colorCambio: {
      type: String,
      default: "text-emerald-500"
    },
    descripcion: {
      type: String,
      default: "Comparado con el mes anterior"
    },
    colorIcono: {
  type: String,
  default: "text-white"
}

  }
};



</script>
