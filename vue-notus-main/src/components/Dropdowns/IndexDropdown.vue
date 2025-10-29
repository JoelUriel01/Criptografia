<template>
  <div class="relative inline-block">
    <!-- Botón de menú -->
    <a
      href="#"
      class="hover:text-blueGray-500 text-blueGray-700 px-3 py-2 flex items-center text-xs uppercase font-bold"
      ref="btnDropdownRef"
      @click.prevent="toggleDropdown"
    >
      Menú
    </a>

    <!-- Dropdown -->
    <div
      ref="popoverDropdownRef"
      class="absolute bg-white z-50 py-2 list-none text-left rounded shadow-lg min-w-48 transition-all duration-150"
      :class="dropdownPopoverShow ? 'block' : 'hidden'"
    >
      <!-- Navegación -->
      <span class="text-sm pt-2 pb-0 px-4 font-bold block text-blueGray-400">
        Navegación
      </span>
      <router-link
        to="/"
        class="text-sm py-2 px-4 block text-blueGray-700 hover:bg-blueGray-100"
      >
        Inicio
      </router-link>
      <router-link
        to="/projects"
        class="text-sm py-2 px-4 block text-blueGray-700 hover:bg-blueGray-100"
      >
        Proyectos
      </router-link>

      <!-- Separador -->
      <div class="h-0 mx-4 my-2 border border-solid border-blueGray-100" />

      <!-- Contacto -->
      <span class="text-sm pt-2 pb-0 px-4 font-bold block text-blueGray-400">
        Contacto
      </span>
      <router-link
        to="/contact"
        class="text-sm py-2 px-4 block text-blueGray-700 hover:bg-blueGray-100"
      >
        Escríbeme
      </router-link>
      <a
        href="#"
        class="text-sm py-2 px-4 block text-blueGray-700 hover:bg-blueGray-100"
        @click.prevent="notReadyAlert"
      >
        Llave pública
      </a>
    </div>
  </div>
</template>

<script>
import { createPopper } from "@popperjs/core";

export default {
  data() {
    return {
      dropdownPopoverShow: false,
    };
  },
  mounted() {
    document.addEventListener("click", this.handleClickOutside);
  },
  beforeDestroy() {
    document.removeEventListener("click", this.handleClickOutside);
  },
  methods: {
    toggleDropdown() {
      this.dropdownPopoverShow = !this.dropdownPopoverShow;

      if (this.dropdownPopoverShow) {
        createPopper(
          this.$refs.btnDropdownRef,
          this.$refs.popoverDropdownRef,
          {
            placement: "bottom-start",
          }
        );
      }
    },
    handleClickOutside(event) {
      const dropdown = this.$refs.popoverDropdownRef;
      const button = this.$refs.btnDropdownRef;

      if (
        dropdown &&
        !dropdown.contains(event.target) &&
        button &&
        !button.contains(event.target)
      ) {
        this.dropdownPopoverShow = false;
      }
    },
    notReadyAlert() {
      alert("Esta función aún no está disponible.");
    },
  },
};
</script>
