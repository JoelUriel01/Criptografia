<template>
  <div class="min-h-screen flex items-center justify-center bg-emerald-600 text-white text-center px-4">
    <div>
      <h1 class="text-5xl font-bold mb-4">UrbiX: Tu ciudad, tu voz</h1>
      <p class="text-lg mb-6">
        Reporta baches, luminarias fundidas, basura o fugas de agua y ayuda a mejorar tu comunidad.
      </p>
      <div class="flex gap-4 flex-col md:flex-row justify-center">
        <router-link
          to="/landing"
          class="bg-white text-emerald-700 px-6 py-3 rounded-full font-bold shadow hover:bg-blue-100 transition"
        >
          Reportar incidencia
        </router-link>
        <router-link
          to="/profile"
          class="bg-blue-900 text-white px-6 py-3 rounded-full font-bold shadow hover:bg-blue-700 transition"
        >
          Ver mapa de reportes
        </router-link>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "MainView",
};
</script>
