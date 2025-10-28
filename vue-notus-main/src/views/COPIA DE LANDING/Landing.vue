<script setup>
//import fondo from '@/assets/img/component-btn.png'
</script>


<template>
  <div>
    <Navbar />
    <main>
<section
  class="relative min-h-screen w-full bg-cover bg-center flex flex-col justify-center items-center text-white px-4"
  style="background-image: url('https://source.unsplash.com/1600x900/?mexico,city');"
>
  <div class="absolute inset-0 bg-black bg-opacity-60 backdrop-blur-sm"></div>

  <div class="bg-black bg-opacity-50 p-4 rounded-lg">
    <h1 class="text-white text-4xl font-bold">
      UrbiX: Tu ciudad, tu voz
    </h1>
    <p class="text-white">
      Reporta baches, luminarias fundidas, basura o fugas de agua y ayuda a mejorar tu comunidad.
    </p>

    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <button
        @click="scrollAlFormulario"
        class="bg-blue-600 text-white font-semibold px-6 py-2 rounded-full shadow-md hover:bg-blue-700"
      >
        <i class="fas fa-bullhorn mr-2"></i> Reportar problema
      </button>

      <router-link
        to="/mapa"
        class="border-2 border-white text-white py-3 px-6 rounded-full hover:bg-white hover:text-blue-800 transition"
      >
        <i class="fas fa-map-marked-alt mr-2"></i> Ver reportes
      </router-link>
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

      <section class="relative py-20">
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

        <div class="container mx-auto px-4">
          <div class="items-center flex flex-wrap">
            <div class="w-full md:w-4/12 ml-auto mr-auto px-4">
              <img
                alt="..."
                class="max-w-full rounded-lg shadow-lg"
                src="https://images.unsplash.com/photo-1555212697-194d092e3b8f?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=634&q=80"
              />
            </div>
            <div class="w-full md:w-5/12 ml-auto mr-auto px-4">
              <div class="md:pr-12">
                <div
                  class="text-emerald-600 p-3 text-center inline-flex items-center justify-center w-16 h-16 mb-6 shadow-lg rounded-full bg-emerald-300"
                >
                  <i class="fas fa-rocket text-xl"></i>
                </div>
                <h3 class="text-3xl font-semibold">A growing company</h3>
                <p class="mt-4 text-lg leading-relaxed text-blueGray-500">
                  The extension comes with three pre-built pages to help you get
                  started faster. You can change the text and images and you're
                  good to go.
                </p>
                <ul class="list-none mt-6">
                  <li class="py-2">
                    <div class="flex items-center">
                      <div>
                        <span
                          class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-emerald-600 bg-emerald-200 mr-3"
                        >
                          <i class="fas fa-fingerprint"></i>
                        </span>
                      </div>
                      <div>
                        <h4 class="text-blueGray-500">
                          Carefully crafted components
                        </h4>
                      </div>
                    </div>
                  </li>
                  <li class="py-2">
                    <div class="flex items-center">
                      <div>
                        <span
                          class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-emerald-600 bg-emerald-200 mr-3"
                        >
                          <i class="fab fa-html5"></i>
                        </span>
                      </div>
                      <div>
                        <h4 class="text-blueGray-500">
                          Amazing page examples
                        </h4>
                      </div>
                    </div>
                  </li>
                  <li class="py-2">
                    <div class="flex items-center">
                      <div>
                        <span
                          class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-emerald-600 bg-emerald-200 mr-3"
                        >
                          <i class="far fa-paper-plane"></i>
                        </span>
                      </div>
                      <div>
                        <h4 class="text-blueGray-500">Dynamic components</h4>
                      </div>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="pt-20 pb-48">
        <div class="container mx-auto px-4">
          <div class="flex flex-wrap justify-center text-center mb-24">
            <div class="w-full lg:w-6/12 px-4">
              <h2 class="text-4xl font-semibold">Here are our heroes</h2>
              <p class="text-lg leading-relaxed m-4 text-blueGray-500">
                According to the National Oceanic and Atmospheric
                Administration, Ted, Scambos, NSIDClead scentist, puts the
                potentially record maximum.
              </p>
            </div>
          </div>
          <div class="flex flex-wrap">
            <div class="w-full md:w-6/12 lg:w-3/12 lg:mb-0 mb-12 px-4">
              <div class="px-6">
                <img
                  alt="..."
                  :src="team1"
                  class="shadow-lg rounded-full mx-auto max-w-120-px"
                />
                <div class="pt-6 text-center">
                  <h5 class="text-xl font-bold">Ryan Tompson</h5>
                  <p
                    class="mt-1 text-sm text-blueGray-400 uppercase font-semibold"
                  >
                    Web Developer
                  </p>
                  <div class="mt-6">
                    <button
                      class="bg-lightBlue-400 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-twitter"></i>
                    </button>
                    <button
                      class="bg-lightBlue-600 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-facebook-f"></i>
                    </button>
                    <button
                      class="bg-pink-500 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-dribbble"></i>
                    </button>
                  </div>
                </div>
              </div>
            </div>
            <div class="w-full md:w-6/12 lg:w-3/12 lg:mb-0 mb-12 px-4">
              <div class="px-6">
                <img
                  alt="..."
                  :src="team2"
                  class="shadow-lg rounded-full mx-auto max-w-120-px"
                />
                <div class="pt-6 text-center">
                  <h5 class="text-xl font-bold">Romina Hadid</h5>
                  <p
                    class="mt-1 text-sm text-blueGray-400 uppercase font-semibold"
                  >
                    Marketing Specialist
                  </p>
                  <div class="mt-6">
                    <button
                      class="bg-red-600 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-google"></i>
                    </button>
                    <button
                      class="bg-lightBlue-600 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-facebook-f"></i>
                    </button>
                  </div>
                </div>
              </div>
            </div>
            <div class="w-full md:w-6/12 lg:w-3/12 lg:mb-0 mb-12 px-4">
              <div class="px-6">
                <img
                  alt="..."
                  :src="team3"
                  class="shadow-lg rounded-full mx-auto max-w-120-px"
                />
                <div class="pt-6 text-center">
                  <h5 class="text-xl font-bold">Alexa Smith</h5>
                  <p
                    class="mt-1 text-sm text-blueGray-400 uppercase font-semibold"
                  >
                    UI/UX Designer
                  </p>
                  <div class="mt-6">
                    <button
                      class="bg-red-600 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-google"></i>
                    </button>
                    <button
                      class="bg-lightBlue-400 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-twitter"></i>
                    </button>
                    <button
                      class="bg-blueGray-700 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-instagram"></i>
                    </button>
                  </div>
                </div>
              </div>
            </div>
            <div class="w-full md:w-6/12 lg:w-3/12 lg:mb-0 mb-12 px-4">
              <div class="px-6">
                <img
                  alt="..."
                  :src="team4"
                  class="shadow-lg rounded-full mx-auto max-w-120-px"
                />
                <div class="pt-6 text-center">
                  <h5 class="text-xl font-bold">Jenna Kardi</h5>
                  <p
                    class="mt-1 text-sm text-blueGray-400 uppercase font-semibold"
                  >
                    Founder and CEO
                  </p>
                  <div class="mt-6">
                    <button
                      class="bg-pink-500 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-dribbble"></i>
                    </button>
                    <button
                      class="bg-red-600 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-google"></i>
                    </button>
                    <button
                      class="bg-lightBlue-400 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-twitter"></i>
                    </button>
                    <button
                      class="bg-blueGray-700 text-white w-8 h-8 rounded-full outline-none focus:outline-none mr-1 mb-1"
                      type="button"
                    >
                      <i class="fab fa-instagram"></i>
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="pb-20 relative block bg-blueGray-800">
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

        <div class="container mx-auto px-4 lg:pt-24 lg:pb-64">
          <div class="flex flex-wrap text-center justify-center">
            <div class="w-full lg:w-6/12 px-4">
              <h2 class="text-4xl font-semibold text-white">
                Build something
              </h2>
              <p class="text-lg leading-relaxed mt-4 mb-4 text-blueGray-400">
                Put the potentially record low maximum sea ice extent tihs year
                down to low ice. According to the National Oceanic and
                Atmospheric Administration, Ted, Scambos.
              </p>
            </div>
          </div>
          <div class="flex flex-wrap mt-12 justify-center">
            <div class="w-full lg:w-3/12 px-4 text-center">
              <div
                class="text-blueGray-800 p-3 w-12 h-12 shadow-lg rounded-full bg-white inline-flex items-center justify-center"
              >
                <i class="fas fa-medal text-xl"></i>
              </div>
              <h6 class="text-xl mt-5 font-semibold text-white">
                Excelent Services
              </h6>
              <p class="mt-2 mb-4 text-blueGray-400">
                Some quick example text to build on the card title and make up
                the bulk of the card's content.
              </p>
            </div>
            <div class="w-full lg:w-3/12 px-4 text-center">
              <div
                class="text-blueGray-800 p-3 w-12 h-12 shadow-lg rounded-full bg-white inline-flex items-center justify-center"
              >
                <i class="fas fa-poll text-xl"></i>
              </div>
              <h5 class="text-xl mt-5 font-semibold text-white">
                Grow your market
              </h5>
              <p class="mt-2 mb-4 text-blueGray-400">
                Some quick example text to build on the card title and make up
                the bulk of the card's content.
              </p>
            </div>
            <div class="w-full lg:w-3/12 px-4 text-center">
              <div
                class="text-blueGray-800 p-3 w-12 h-12 shadow-lg rounded-full bg-white inline-flex items-center justify-center"
              >
                <i class="fas fa-lightbulb text-xl"></i>
              </div>
              <h5 class="text-xl mt-5 font-semibold text-white">
                Launch time
              </h5>
              <p class="mt-2 mb-4 text-blueGray-400">
                Some quick example text to build on the card title and make up
                the bulk of the card's content.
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
    <Footer-component />
  </div>
</template>
<script>
import axios from "axios";


export default {
  data() {
    return {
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
      usuarioLogeado: null
      // ...
    };
  },
  mounted() {
    this.obtenerUbicacion();
    this.obtenerCategorias();
  },
 methods: {
  scrollAlFormulario() {
    const formulario = document.getElementById("formulario-incidencia");
    if (formulario) {
      formulario.scrollIntoView({ behavior: "smooth" });
    }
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
          this.alcaldia = result.components.suburb || result.components.city_district || result.components.municipality || ''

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
