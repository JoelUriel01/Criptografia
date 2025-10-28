<template>
  <div>

    <!-- Tabla de Incidencias -->
    <div class="relative flex flex-col w-full shadow-lg rounded bg-white mt-10">
      <div class="px-4 py-3 border-b border-gray-200">
        <h3 class="text-lg font-semibold text-gray-700">Incidencias Registradas</h3>
      </div>

      <div v-for="(incidencias, categoria) in incidenciasPorCategoria" :key="categoria" class="mb-4">
        <details class="bg-gray-100 rounded-md">
          <summary class="cursor-pointer px-4 py-2 font-semibold text-gray-800">
            Categoría: {{ categoria }}
          </summary>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left text-gray-500">
              <thead class="bg-gray-50 text-gray-700 uppercase text-xs">
                <tr>
                  <th class="px-6 py-3">Título</th>
                  <th class="px-6 py-3">Descripción</th>
                  <th class="px-6 py-3">Ubicación</th>
                  <th class="px-6 py-3">Estado</th>
                  <th class="px-6 py-3 text-right">Acciones</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="inc in incidencias" :key="inc.id" class="bg-white border-b">
                  <td class="px-6 py-4">{{ inc.titulo }}</td>
                  <td class="px-6 py-4">{{ inc.descripcion }}</td>
                  <td class="px-6 py-4">{{ inc.ubicacion }}</td>
                  <td class="px-6 py-4 capitalize">{{ inc.estado }}</td>
                  <td class="px-6 py-4 text-right">
                    <button @click="abrirModal(inc)" class="text-indigo-600 hover:underline">Ver / Editar</button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </details>
      </div>
    </div>

    <!-- Modal -->
    <div v-if="mostrarModal" class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-60">
      <div class="bg-white rounded-xl shadow-2xl w-[90%] max-w-4xl p-8 max-h-[90vh] overflow-auto">
        <h2 class="text-2xl font-bold text-gray-800 mb-4">Editar Incidencia</h2>

        <div class="mb-4">
          <p class="text-sm text-gray-700"><strong>Título:</strong> {{ incidenciaSeleccionada.titulo }}</p>
          <p class="text-sm text-gray-700"><strong>Descripción:</strong> {{ incidenciaSeleccionada.descripcion }}</p>
        </div>

        <textarea v-model="comentario" rows="4" class="w-full p-3 border border-gray-300 rounded-lg mb-4"
          placeholder="Agrega un comentario..."></textarea>

        <select v-model="nuevoEstado" class="w-full p-3 border border-gray-300 rounded-lg">
          <option disabled value="">Selecciona estado</option>
          <option>pendiente</option>
          <option>en proceso</option>
          <option>resuelto</option>
        </select>

        <div class="flex justify-end mt-6 space-x-3">
          <button @click="cerrarModal" class="text-gray-600 hover:underline">Cancelar</button>
          <button @click="guardarCambios" class="bg-emerald-600 text-white px-6 py-2 rounded-lg hover:bg-emerald-700">
            Guardar
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

export default {
  components: {
  
  },
  data() {
    return {
      total: 0,
      pendientes: 0,
      enProceso: 0,
      resueltas: 0,
      incidenciasPorCategoria: {},
      mostrarModal: false,
      incidenciaSeleccionada: {},
      comentario: "",
      nuevoEstado: ""
    };
  },
  mounted() {
    this.obtenerIncidencias();
  },
  methods: {
    async obtenerIncidencias() {
      const res = await fetch("http://localhost:3000/reportes");
      const datos = await res.json();

      this.total = datos.length;
      this.pendientes = datos.filter(inc => inc.estado === "pendiente").length;
      this.enProceso = datos.filter(inc => inc.estado === "en proceso").length;
      this.resueltas = datos.filter(inc => inc.estado === "resuelto").length;

      this.incidenciasPorCategoria = datos.reduce((acc, inc) => {
        const cat = inc.id_categoria || "Sin categoría";
        if (!acc[cat]) acc[cat] = [];
        acc[cat].push(inc);
        return acc;
      }, {});
    },
    abrirModal(inc) {
      this.incidenciaSeleccionada = { ...inc };
      this.mostrarModal = true;
    },
    cerrarModal() {
      this.mostrarModal = false;
      this.comentario = "";
      this.nuevoEstado = "";
    },
    async guardarCambios() {
      if (!this.nuevoEstado) {
        alert("Selecciona un estado válido");
        return;
      }
      try {
        await fetch(`http://localhost:3000/reportes/${this.incidenciaSeleccionada.id}`, {
          method: "PUT",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ estado: this.nuevoEstado })
        });
        this.incidenciaSeleccionada.estado = this.nuevoEstado;
        this.cerrarModal();
        this.obtenerIncidencias();
      } catch (err) {
        alert("Error al guardar cambios.");
        console.error(err);
      }
    }
  }
};
</script>
