<template>
  <footer class="relative bg-blueGray-200 pt-8 pb-6">
    <!-- SVG decorativo superior -->
    <div
      class="bottom-auto top-0 left-0 right-0 w-full absolute pointer-events-none overflow-hidden -mt-20 h-20"
      style="transform: translateZ(0);"
    >
      <svg
        class="absolute bottom-0 overflow-hidden"
        xmlns="http://www.w3.org/2000/svg"
        preserveAspectRatio="none"
        version="1.1"
        viewBox="0 0 2560 100"
        x="0"
        y="0"
      >
        <polygon
          class="text-blueGray-200 fill-current"
          points="2560 0 2560 100 0 100"
        ></polygon>
      </svg>
    </div>

    <!-- Contenido principal -->
    <div class="container mx-auto px-4">
      <div class="flex flex-wrap text-center lg:text-left">
        <!-- Información personal -->
        <div class="w-full lg:w-6/12 px-4">
          <h4 class="text-3xl font-semibold text-emerald-600">Joel Uriel Ramales Márquez</h4>
          <h5 class="text-lg mt-0 mb-2 text-blueGray-600">
            Página personal de presentación profesional.
          </h5>
          <p class="mt-4 text-sm text-blueGray-500">
            Desarrollado con ❤️ y muchas horas de código.
          </p>
        </div>

        <!-- Contacto -->
        <div class="w-full lg:w-6/12 px-4 mt-6 lg:mt-0">
          <div class="flex flex-wrap items-top">
            <div class="w-full lg:w-6/12 px-4 ml-auto">
              <span class="block uppercase text-blueGray-500 text-sm font-semibold mb-2">
                Contacto
              </span>
              <ul class="list-unstyled">
                <li>
                  <a
                    class="text-blueGray-600 hover:text-blueGray-800 font-semibold block pb-2 text-sm"
                    href="mailto:joeluriel01@gmail.com"
                  >
                    joeluriel01@gmail.com
                  </a>
                </li>
                <li>
                  <p class="text-blueGray-500 text-sm">Ciudad de México, México</p>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <!-- Línea divisora -->
      <hr class="my-6 border-blueGray-300" />

      <!-- Derechos -->
      <div class="flex flex-wrap items-center md:justify-between justify-center">
        <div class="w-full md:w-6/12 px-4 mx-auto text-center">
          <div class="text-sm text-blueGray-500 font-semibold py-1">
            © {{ date }} Joel Uriel Ramales Márquez. Todos los derechos reservados.
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  data() {
    return {
      date: new Date().getFullYear(),
    };
  },
};
</script>
