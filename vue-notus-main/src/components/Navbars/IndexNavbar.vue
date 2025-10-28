<template>
  <nav class="top-0 fixed z-50 w-full flex flex-wrap items-center justify-between px-2 py-3 navbar-expand-lg bg-white shadow">
    <div class="container px-4 mx-auto flex flex-wrap items-center justify-between">
      <div class="w-full relative flex justify-between lg:w-auto lg:static lg:block lg:justify-start">
        <router-link to="/">
          <span class="text-emerald-600 text-xl font-bold leading-relaxed inline-block mr-4 py-2 whitespace-nowrap uppercase">
            Joel Uriel Ramales Marquez
          </span>
        </router-link>
        <button
          class="cursor-pointer text-xl leading-none px-3 py-1 border border-solid border-transparent rounded bg-transparent block lg:hidden outline-none focus:outline-none"
          type="button"
          @click="setNavbarOpen"
        >
          <i class="fas fa-bars"></i>
        </button>
      </div>

      <div :class="[navbarOpen ? 'block' : 'hidden']" class="lg:flex flex-grow items-center" id="example-navbar-warning">
        <ul class="flex flex-col lg:flex-row list-none mr-auto">
          <li class="flex items-center">
            <index-dropdown />
          </li>
        </ul>
      </div>

      <!-- Íconos de redes sociales -->
<!-- Tamaño controlado -->
<div class="flex items-center space-x-3">
  <a href="https://github.com/joeluriel" target="_blank" class="text-blueGray-700 hover:text-emerald-600">
    <i class="fab fa-github text-sm md:text-base lg:text-lg"></i>
  </a>
  <a href="https://linkedin.com/in/joeluriel" target="_blank" class="text-blueGray-700 hover:text-emerald-600">
    <i class="fab fa-linkedin text-sm md:text-base lg:text-lg"></i>
  </a>
  <a href="mailto:joeluriel01@gmail.com" class="text-blueGray-700 hover:text-emerald-600">
    <i class="fas fa-envelope text-sm md:text-base lg:text-lg"></i>
  </a>
</div>


    </div>
  </nav>
</template>

<script>
import IndexDropdown from "@/components/Dropdowns/IndexDropdown.vue";

export default {
  data() {
    return {
      navbarOpen: false,
    };
  },
  methods: {
    setNavbarOpen() {
      this.navbarOpen = !this.navbarOpen;
    },
  },
  components: {
    IndexDropdown,
  },
};
</script>
