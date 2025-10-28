
<template>
  <div>
    <index-navbar />
    <main>
<section
  class="relative bg-cover bg-center min-h-screen flex items-center justify-center text-center"
  :style="`background-image: url(${Fondo})`"
>
  <!-- Superposición para contraste -->
  <div class="absolute inset-0 bg-black opacity-60 z-0"></div>

  <!-- Contenido con recuadro transparente -->
  <div class="z-10 px-4 max-w-3xl">
    <div class="bg-white/10 backdrop-blur-md rounded-xl p-8 shadow-lg">
      <h1 class="text-4xl md:text-5xl font-bold text-white mb-6">
        UrbiX: Tu ciudad, tu voz
      </h1>
      <p class="text-lg md:text-xl text-blueGray-100 mb-8">
        Reporta baches, luminarias fundidas, basura o fugas de agua y ayuda a mejorar tu comunidad.
      </p>

      <div class="flex flex-col md:flex-row gap-4 justify-center">
<button
  @click="scrollAlFormulario"
  class="bg-white text-emerald-700 font-bold px-6 py-3 rounded-full shadow hover:bg-blueGray-100"
>
  Reportar incidencia
</button>

        <router-link
          to="/profile"
          class="bg-blueGray-700 text-white font-bold px-6 py-3 rounded-full shadow hover:bg-blueGray-600"
        >
          Ver mapa de reportes
        </router-link>
      </div>
    </div>
  </div>
</section>







<section class="py-20 bg-gray-50">
  <div class="container mx-auto px-4">
    <h2 class="text-3xl md:text-4xl font-bold text-center mb-16 text-gray-800">
      ¿Por qué usar UrbiX?
    </h2>
    
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <!-- Tarjeta 1 -->
      <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
        <div class="p-6">
          <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4 mx-auto">
            <i class="fas fa-bullhorn text-green-600 text-2xl"></i>
          </div>
          <h3 class="text-xl font-bold text-center mb-3 text-gray-800">Tu voz cuenta</h3>
          <p class="text-gray-600 text-center">
            Reporta problemas en tu colonia y haz que las autoridades correspondientes los atiendan.
          </p>
        </div>
      </div>
      
      <!-- Tarjeta 2 -->
      <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
        <div class="p-6">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4 mx-auto">
            <i class="fas fa-map-marked-alt text-blue-600 text-2xl"></i>
          </div>
          <h3 class="text-xl font-bold text-center mb-3 text-gray-800">Reportes en tiempo real</h3>
          <p class="text-gray-600 text-center">
            Visualiza en un mapa todos los reportes de tu ciudad y su estado actual.
          </p>
        </div>
      </div>
      
      <!-- Tarjeta 3 -->
      <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
        <div class="p-6">
          <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mb-4 mx-auto">
            <i class="fas fa-users text-purple-600 text-2xl"></i>
          </div>
          <h3 class="text-xl font-bold text-center mb-3 text-gray-800">Comunidad activa</h3>
          <p class="text-gray-600 text-center">
            Únete a una comunidad comprometida con mejorar los espacios públicos.
          </p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="relative py-20 bg-white">
  <!-- Separador superior -->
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
        class="text-white fill-current"
        points="2560 0 2560 100 0 100"
      ></polygon>
    </svg>
  </div>

  <!-- Contenido -->
  <div class="container mx-auto px-4">
    <div class="items-center flex flex-wrap">
      <!-- Imagen -->
      <div class="w-full md:w-5/12 mb-12 md:mb-0">
        <img
          alt="Reporte ciudadano"
          class="max-w-full rounded-lg shadow-xl border border-gray-200"
          src="@/assets/img/reporte.png"
        />

      </div>

      <!-- Texto -->
      <div class="w-full md:w-5/12 ml-auto mr-auto px-4">
        <div class="md:pr-12">
          <div class="bg-purple-100 text-purple-700 w-16 h-16 mb-6 flex items-center justify-center rounded-full shadow-md">
            <i class="fas fa-exclamation-triangle text-2xl"></i>
          </div>
          <h3 class="text-3xl font-bold text-gray-800">Haz oír tu voz. Mejora tu ciudad.</h3>
          <p class="mt-4 text-lg leading-relaxed text-gray-600">
            En UrbiX puedes reportar baches, luminarias fundidas, basura acumulada y más. 
            Tu participación es esencial para construir una ciudad más segura, limpia y funcional.
          </p>
          <ul class="list-none mt-6 space-y-3">
            <li class="flex items-center">
              <span class="inline-block w-8 h-8 bg-purple-200 text-purple-700 rounded-full flex items-center justify-center mr-3">
                <i class="fas fa-camera"></i>
              </span>
              <span class="text-gray-700">Adjunta fotos como evidencia</span>
            </li>
            <li class="flex items-center">
              <span class="inline-block w-8 h-8 bg-purple-200 text-purple-700 rounded-full flex items-center justify-center mr-3">
                <i class="fas fa-map-marker-alt"></i>
              </span>
              <span class="text-gray-700">Geolocalización automática</span>
            </li>
            <li class="flex items-center">
              <span class="inline-block w-8 h-8 bg-purple-200 text-purple-700 rounded-full flex items-center justify-center mr-3">
                <i class="fas fa-check-circle"></i>
              </span>
              <span class="text-gray-700">Seguimiento de tu reporte</span>
            </li>
          </ul>
        <div class="mt-8 text-center">
            <button
            @click="scrollAlFormulario"
            class="inline-block px-6 py-3 rounded-full text-white font-bold shadow-md transform hover:scale-105 hover:shadow-lg transition-all duration-300"
            style="background-color: #7c3aed;"
          >
            📍 Reportar incidencia
          </button>
        </div> 
        </div>
      </div>
    </div>
  </div>
</section>


<section class="pt-20 pb-32 bg-white">
  <div class="container mx-auto px-4">
    <div class="text-center mb-12">
      <h2 class="text-4xl font-bold text-gray-800">Incidencias registradas</h2>
      <p class="text-lg text-gray-500 mt-2">
        Consulta el estado actual de los reportes ciudadanos organizados por categoría.
      </p>
    </div>

    <!-- Filtros por categoría -->
    <div class="flex flex-wrap justify-center gap-3 mb-6">
      <button
        v-for="categoria in categorias"
        :key="categoria.id"
        @click="categoriaSeleccionada = categoria.id"
:class="[
  'px-4 py-2 rounded-full font-semibold transition border',
  categoriaSeleccionada === categoria.id
    ? 'bg-white text-purple-700 border-purple-600'
    : 'bg-gray-200 text-gray-700 border-gray-300'
]"

      >
        {{ categoria.nombre || categoria }}
      </button>
    </div>

    <!-- Tabla de reportes -->
    <div class="overflow-x-auto">
      <table class="min-w-full bg-white border border-gray-200 rounded-lg shadow">
        <thead>
          <tr class="bg-gray-100 text-left text-sm uppercase font-semibold text-gray-600">
            <th class="px-6 py-3">Título</th>
            <th class="px-6 py-3">Ubicación</th>
            <th class="px-6 py-3">Estado</th>
            <th class="px-6 py-3">Fecha</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="reporte in reportesFiltrados"
            :key="reporte.id"
            class="hover:bg-gray-50 border-b"
          >
            <td class="px-6 py-4 font-medium text-gray-800">{{ reporte.titulo }}</td>
            <td class="px-6 py-4 text-gray-600">{{ reporte.ubicacion }}</td>
            <td class="px-6 py-4">
              <span
                :class="{
                  'text-yellow-600 font-bold': reporte.estado === 'pendiente',
                  'text-blue-600 font-bold': reporte.estado === 'en proceso',
                  'text-green-600 font-bold': reporte.estado === 'resuelto'
                }"
              >
                {{ reporte.estado }}
              </span>
            </td>
            <td class="px-6 py-4 text-gray-500">{{ formatearFecha(reporte.fecha_creacion) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</section>


<section class="pb-20 relative block bg-blueGray-800">
  <!-- Separador superior -->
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
        class="text-blueGray-800 fill-current"
        points="2560 0 2560 100 0 100"
      ></polygon>
    </svg>
  </div>

  <!-- Contenido -->
  <div class="container mx-auto px-4 lg:pt-24 lg:pb-32">
    <div class="flex flex-wrap text-center justify-center">
      <div class="w-full lg:w-7/12 px-4">
        <h2 class="text-4xl font-bold text-white">Lo que puedes lograr con UrbiX</h2>
        <p class="text-lg leading-relaxed mt-4 mb-4 text-blueGray-300">
          Más que una app, UrbiX es una herramienta para transformar tu ciudad.
          Juntos podemos lograr que nuestras calles sean más seguras, limpias y funcionales.
        </p>
      </div>
    </div>

    <div class="flex flex-wrap mt-12 justify-center gap-6">
      <!-- Tarjeta 1 -->
      <div class="w-full md:w-1/3 px-4 text-center">
        <div
          class="bg-white text-purple-600 p-4 w-14 h-14 mx-auto rounded-full shadow-lg flex items-center justify-center"
        >
          <i class="fas fa-bullhorn text-xl"></i>
        </div>
        <h5 class="text-xl mt-4 font-semibold text-white">Haz tu voz visible</h5>
        <p class="mt-2 mb-4 text-blueGray-300">
          Cada reporte ayuda a visibilizar problemas ignorados por años. Tu participación sí cuenta.
        </p>
      </div>

      <!-- Tarjeta 2 -->
      <div class="w-full md:w-1/3 px-4 text-center">
        <div
          class="bg-white text-green-600 p-4 w-14 h-14 mx-auto rounded-full shadow-lg flex items-center justify-center"
        >
          <i class="fas fa-users text-xl"></i>
        </div>
        <h5 class="text-xl mt-4 font-semibold text-white">Impacta en comunidad</h5>
        <p class="mt-2 mb-4 text-blueGray-300">
          Los reportes de muchos hacen la diferencia. Juntos cambiamos el entorno que compartimos.
        </p>
      </div>

      <!-- Tarjeta 3 -->
      <div class="w-full md:w-1/3 px-4 text-center">
        <div
          class="bg-white text-yellow-600 p-4 w-14 h-14 mx-auto rounded-full shadow-lg flex items-center justify-center"
        >
          <i class="fas fa-lightbulb text-xl"></i>
        </div>
        <h5 class="text-xl mt-4 font-semibold text-white">Decisiones inteligentes</h5>
        <p class="mt-2 mb-4 text-blueGray-300">
          La data que generas ayuda a tomar mejores decisiones para una ciudad más eficiente.
        </p>
      </div>
    </div>
  </div>
</section>



      <section class="relative block py-24 lg:pt-0 bg-blueGray-800">
        <div class="container mx-auto px-4">
          <div class="flex flex-wrap justify-center lg:-mt-64 -mt-48">
            <div class="w-full lg:w-6/12 px-4">
              <section id="formulario-incidencia" class="pt-20 pb-48"> </section>
              <div
                class="relative flex flex-col min-w-0 break-words w-full mb-6 shadow-lg rounded-lg bg-blueGray-200"
              >
                <div class="flex-auto p-5 lg:p-10">

<h4 class="text-2xl font-semibold">Registrar una incidencia</h4>
<p class="leading-relaxed mt-1 mb-4 text-blueGray-500">
  Completa este formulario para registrar un reporte ciudadano.
</p>

<div class="relative w-full mb-3">
  <label class="block uppercase text-blueGray-600 text-xs font-bold mb-2">Categoría</label>
<select v-model="id_categoria" class="input">
  <option disabled value="">Selecciona una categoría</option>
  <option v-for="cat in categorias" :key="cat.id" :value="cat.id">
    {{ cat.nombre }}
  </option>
</select>

</div>



<div class="relative w-full mb-3 mt-8">
  <label class="block uppercase text-blueGray-600 text-xs font-bold mb-2">Que problema se presento</label>
  <input v-model="titulo" type="text" class="input" placeholder="Ej. Fuga de agua" />
</div>

<div class="relative w-full mb-3">
  <label class="block uppercase text-blueGray-600 text-xs font-bold mb-2">Descripción</label>
  <textarea v-model="descripcion" class="input" rows="3" placeholder="Describe lo que ocurre..." />
</div>

<div class="relative w-full mb-3">
  <label class="block uppercase text-blueGray-600 text-xs font-bold mb-2">
    Ubicación
    <button 
      @click="obtenerUbicacion" 
      type="button"
      class="ml-2 text-xs bg-blueGray-100 hover:bg-blueGray-200 px-2 py-1 rounded"
      :disabled="geolocalizando"
    >
      <span v-if="!geolocalizando">
        <i class="fas fa-location-arrow"></i> Usar mi ubicación
      </span>
      <span v-else>
        <i class="fas fa-spinner fa-spin"></i> Detectando...
      </span>
    </button>
  </label>
  
  <input 
    v-model="ubicacion" 
    type="text" 
    class="input" 
    placeholder="Calle y referencia o haz clic en 'Usar mi ubicación'"
    :readonly="false"
  />
  <div class="text-blueGray-500 text-xs italic mt-1">
  Ubicación detectada automáticamente. Si no es correcta, edítala manualmente.
</div>
</div>


<div class="relative w-full mb-3">
  <label class="block uppercase text-blueGray-600 text-xs font-bold mb-2">Foto</label>
  <input type="file" @change="handleFile" class="input bg-white" accept="image/*" />
</div>

<div class="text-center mt-6">
  <button
    @click="registrarReporte"
    class="bg-blueGray-800 text-white text-sm font-bold uppercase px-6 py-3 rounded shadow hover:shadow-lg"
  >
    Enviar reporte
  </button>
</div>

<p v-if="error" class="text-red-500 mt-3 text-sm text-center">{{ error }}</p>
<p v-if="mensaje" class="text-green-500 mt-3 text-sm text-center">{{ mensaje }}</p>

                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>
   <footer-component />
  </div>
</template>
<script>
import axios from "axios";
import Fondo from "@/assets/img/urbix-fondo-alt-bg.jpg";
import IndexNavbar from "@/components/Navbars/IndexNavbar.vue";
import FooterComponent from "@/components/Footers/Footer.vue";

export default {
  data() {
    return {
      Fondo,
      titulo: "",
      descripcion: "",
      ubicacion: "",
      id_categoria: "",       // 👈 categoría elegida
      categorias: [        // 👈 categorías disponibles
      "Baches",
      "Alumbrado público",
      "Basura",
      "Seguridad",
      "Vandalismo",
      "Agua potable",
      "Otro"
    ],
      foto: null,
      latitud: null,
      longitud: null,
      codigoPostal: "",
      geolocalizando: false,
      error: "",
      mensaje: "",
      usuarioLogeado: null,
      alcaldia: "",
      reportes: [],             // todos los reportes
      categoriaSeleccionada: null, // id de la categoría activa
      // ...
    };
  },
   components: {
    IndexNavbar,
    FooterComponent,
  },
  mounted() {
    this.obtenerUbicacion();
    this.obtenerCategorias();
    this.cargarReportes();
  },

  //para filtrar por categoría seleccionada:
computed: {
  reportesFiltrados() {
    if (!this.categoriaSeleccionada) return this.reportes;
    return this.reportes.filter(
      r => r.id_categoria === this.categoriaSeleccionada
    );
  }
},

 methods: {
  scrollAlFormulario() {
    const formulario = document.getElementById("formulario-incidencia");
    if (formulario) {
      formulario.scrollIntoView({ behavior: "smooth" });
    }
  },

  //Funcion para para poder obtener todos los reportes, lo usaremos para la tabla de acceso público
  async cargarReportes() {
  try {
    const res = await axios.get("http://localhost:3000/reportes");
    this.reportes = res.data;
  } catch (err) {
    console.error("Error al obtener reportes:", err);
    this.error = "No se pudieron cargar los reportes.";
  }
},

  formatearFecha(fecha) {
  return new Date(fecha).toLocaleDateString("es-MX", {
    day: "2-digit",
    month: "short",
    year: "numeric"
  });
},


  async obtenerDireccionDesdeCoordenadas(lat, lng) {
    try {
      const response = await axios.get(
        `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}`
      );
      if (response.data.address) {
        const addr = response.data.address;
        this.ubicacion = `${addr.road || ''} ${addr.house_number || ''}, ${addr.city || ''}`;
      }
    } catch (error) {
      console.error("Error al obtener dirección:", error);
    }
  },

  

  async buscarPorCP(codigoPostal) {
  try {
    const response = await axios.get(`https://api-sepomex.hckdrk.mx/query/info_cp/${codigoPostal}`);
    if (response.data && response.data.length > 0) {
      const datos = response.data[0];
      this.ubicacion = `${datos.asentamiento}, ${datos.municipio}, ${datos.estado}`;
      // También podrías asignar lat/long si la API las proporciona
    }
  } catch (error) {
    console.error("Error al buscar CP:", error);
    this.error = "No se encontró información para ese código postal";
  }
},
 async obtenerUbicacion() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      async position => {
        this.latitud = position.coords.latitude;
        this.longitud = position.coords.longitude;

        // Llama a la API de Geocoder con tu token
        try {
          const url = `https://api.opencagedata.com/geocode/v1/json?q=${this.latitud}+${this.longitud}&key=f0a699c42d5541158426520ed3eed097&language=es&pretty=1`;
          const response = await fetch(url);
          const data = await response.json();
          const result = data.results[0]
         const comp = result.components;


         this.alcaldia =
          comp.borough || 
          comp.state_district ||  // más confiable en CDMX
          comp.city_district ||
          comp.municipality ||
          comp.county ||
          comp.suburb ||
          '';
        
         if (this.alcaldia) 
         {
          this.alcaldia = this.alcaldia.charAt(0).toUpperCase() + this.alcaldia.slice(1).toLowerCase();
         }
          
         console.log("Datos de OpenCage:", comp);


          // Obtiene la dirección más representativa
          this.ubicacion = data.results[0]?.formatted || "Ubicación aproximada";
        } catch (e) {
          console.error("Error al obtener dirección:", e);
          this.error = "No se pudo traducir la ubicación a dirección.";
        }
    },
      error => {
        console.warn("Ubicación denegada o falló:", error);
        this.error = "No se pudo obtener tu ubicación automáticamente. Por favor ingrésala manualmente.";
      },
      {
        enableHighAccuracy: true,
        timeout: 10000,           // 10 segundos
        maximumAge: 0             // No usar caché
      }
    );
  } else {
    this.error = "Tu navegador no soporta geolocalización.";
  }
},

    obtenerCategorias() {
  axios.get("http://localhost:3000/reportes/categorias") // 👈 ahora sí
    .then(res => {
      this.categorias = res.data;
    })
    .catch(err => {
      console.error("Error al obtener categorías:", err);
      this.error = "No se pudieron cargar las categorías.";
    });
},

    handleFile(event) {
      this.foto = event.target.files[0];
    },
    
    async registrarReporte() {
  if (!this.titulo || !this.descripcion) {
    this.error = "Título y descripción son obligatorios";
    return;
  }

  if (!this.ubicacion) {
    this.error = "Por favor proporciona una ubicación";
    return;
  }

  if (!this.latitud || !this.longitud) {
    if (confirm("No tenemos coordenadas exactas. ¿Deseas continuar?")) {
      this.latitud = 0;
      this.longitud = 0;
    } else {
      return;
    }
  }


      try {
       const formData = new FormData();
      formData.append('id_usuario', this.usuarioLogeado?.id || ''); // o null si no está logeado
      formData.append('titulo', this.titulo);
      formData.append('descripcion', this.descripcion);
      formData.append('ubicacion', this.ubicacion);
      formData.append('latitud', this.latitud);
      formData.append('longitud', this.longitud);
      formData.append('foto', this.foto); // imagen seleccionada
      formData.append('id_categoria', this.id_categoria);
      formData.append('alcaldia', this.alcaldia)


      

        await axios.post("http://localhost:3000/reportes", formData, {
          headers: {
            "Content-Type": "multipart/form-data"
          }
        });

        this.mensaje = "Reporte enviado correctamente";
        this.titulo = this.descripcion = this.ubicacion = "";
        this.foto = null;
      } catch (err) {
        console.error(err);
        this.error = err.response?.data?.error || "Error al enviar el reporte.";
      }
    }
  }
};

</script>
