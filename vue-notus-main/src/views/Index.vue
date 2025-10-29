<template>
  
  <div>
    <index-navbar />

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
            CRIPTOGRAFÍA
          </h1>
          <p class="text-lg md:text-xl text-blueGray-100 mb-8">
            Pagina personal para práctica <br />
            55-25764591 <br />
            joeluriel01@gmail.com
          </p>

<div class="flex flex-col md:flex-row gap-4 justify-center">
  <a
    href="/Curriculum.pdf"
    target="_blank"
    class="bg-white text-emerald-700 font-bold px-6 py-3 rounded-full shadow hover:bg-blueGray-100"
  >
    Conoce mi CV
  </a>

  <button
    @click="llaveNoDisponible"
    class="bg-blueGray-700 text-white font-bold px-6 py-3 rounded-full shadow hover:bg-blueGray-600"
  >
    Conoce mi llave pública
  </button>
</div>


        </div>
      </div>
    </section>




<section class="mt-20 pb-32 bg-blueGray-100 relative">
  <div class="container mx-auto px-4">
    <div class="flex flex-wrap items-center">
      <!-- Imagen destacada -->
      <div class="w-full md:w-6/12 mb-12 md:mb-0">
<img
  :src="imgReporte"
  alt="Ilustración de reporte urbano"
  class="rounded-lg shadow-xl w-full"
/>

      </div>

      <!-- Texto de presentación -->
 <div class="w-full md:w-6/12 px-4">
  <h3 class="text-3xl font-semibold text-blueGray-700">Sobre mí</h3>
  <p class="mt-4 text-lg leading-relaxed text-blueGray-500">
    Estudiante de Ingeniería en Sistemas Computacionales con interés en desarrollo web, computación en la nube y ciberseguridad,
    especialmente en el área de criptografía y protección de la información. Me caracterizo por el trabajo en equipo, la disciplina
    y la capacidad de aprender de forma autónoma.
  </p>

  <ul class="list-none mt-6 space-y-4">
    <li class="flex items-start">
      <div class="text-emerald-500 mr-3">
        <i class="fas fa-lock text-xl"></i>
      </div>
      <div>
        <h4 class="text-blueGray-600 font-semibold">Criptografía y seguridad</h4>
        <p class="text-blueGray-500 text-sm">
          Apasionado por la protección de la información y el diseño de sistemas seguros en la nube.
        </p>
      </div>
    </li>

    <li class="flex items-start">
      <div class="text-emerald-500 mr-3">
        <i class="fas fa-code text-xl"></i>
      </div>
      <div>
        <h4 class="text-blueGray-600 font-semibold">Desarrollo web</h4>
        <p class="text-blueGray-500 text-sm">
          Experiencia con Vue.js, Node.js, Express y bases de datos MySQL.
        </p>
      </div>
    </li>

    <li class="flex items-start">
      <div class="text-emerald-500 mr-3">
        <i class="fas fa-brain text-xl"></i>
      </div>
      <div>
        <h4 class="text-blueGray-600 font-semibold">Aprendizaje continuo</h4>
        <p class="text-blueGray-500 text-sm">
          Enfocado en adquirir nuevas competencias en computación en la nube, inteligencia artificial y ciberseguridad avanzada.
        </p>
      </div>
    </li>
  </ul>
</div>

<section class="py-20 bg-blueGray-100">
  <div class="container mx-auto px-4">
    <h2 class="text-4xl font-bold text-center text-blueGray-800 mb-8">Educación</h2>
    <div class="max-w-4xl mx-auto border-t border-blueGray-300 pt-6">
      
      <!-- ESCOM -->
      <div class="flex justify-between items-start mb-6">
        <div>
          <h3 class="text-lg font-semibold text-blueGray-800">ESCOM, IPN <span class="font-normal italic">(sexto semestre)</span></h3>
          <p class="text-blueGray-600">Ingeniería en Sistemas Computacionales</p>
        </div>
        <span class="text-blueGray-500 text-sm mt-1">2025</span>
      </div>

      <!-- CECyT 2 -->
      <div class="flex justify-between items-start">
        <div>
          <h3 class="text-lg font-semibold text-blueGray-800">Centro de Estudios Científicos y Tecnológicos Nº 2 "Miguel Bernard", IPN</h3>
          <p class="text-blueGray-600">Técnico en Metalurgia</p>
        </div>
        <span class="text-blueGray-500 text-sm mt-1">2019 - 2022</span>
      </div>
    </div>
  </div>
</section>



    </div>
    
  </div>
<section class="py-20 bg-white">
  <div class="container mx-auto px-4 text-center">
    <!-- Título -->
    <h2 class="text-4xl font-bold text-blueGray-800 mb-2">Experiencia</h2>
    <p class="text-blueGray-500 text-lg mb-10">
      Proyectos y tecnologías que he desarrollado
    </p>

    <!-- Card de experiencia -->
    <div class="bg-blueGray-50 shadow-xl rounded-lg p-6 max-w-3xl mx-auto text-left">
      <div class="flex items-center mb-4">
        <div class="bg-emerald-500 text-white w-10 h-10 flex items-center justify-center rounded-full mr-4">
          <i class="fas fa-map-marked-alt"></i>
        </div>
        <div>
          <h3 class="text-xl font-bold text-blueGray-800">UrbiX – Reportes Ciudadanos</h3>
          <p class="text-sm text-blueGray-400">Proyecto académico</p>
        </div>
      </div>

      <p class="text-blueGray-700 mb-4">
        Plataforma web para gestionar reportes urbanos, con mapa interactivo, autenticación JWT y paneles administrativos.
      </p>

      <ul class="text-sm text-blueGray-700 leading-relaxed">
        <li><strong>Frontend:</strong> Vue.js + TailwindCSS</li>
        <li><strong>Backend:</strong> Node.js + Express</li>
        <li><strong>BD:</strong> MySQL + Sequelize</li>
        <li><strong>Mapas:</strong> Leaflet.js</li>
      </ul>
    </div>

<!-- Tecnologías -->
<div class="flex flex-wrap justify-center items-center gap-6 mt-8 text-blueGray-600 text-sm">
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-c-plain text-3xl"></i>
    <span class="mt-2">C</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-javascript-plain text-3xl text-yellow-500"></i>
    <span class="mt-2">JavaScript</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-vuejs-plain text-3xl text-green-500"></i>
    <span class="mt-2">Vue.js</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-nodejs-plain text-3xl text-green-700"></i>
    <span class="mt-2">Node.js</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-express-original text-3xl"></i>
    <span class="mt-2">Express</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-mysql-plain text-3xl text-blue-600"></i>
    <span class="mt-2">MySQL</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-sequelize-plain text-3xl"></i>
    <span class="mt-2">Sequelize</span>
  </div>
  <div class="flex flex-col items-center transition-transform duration-300 hover:rotate-12 cursor-pointer">
    <i class="devicon-googlecloud-plain text-3xl text-blue-500"></i>
    <span class="mt-2">Google Cloud</span>
  </div>
</div>

  </div>
</section>


</section>

<section class="bg-white py-10 px-4 rounded-lg shadow-md mt-10">
  <div class="flex flex-col md:flex-row items-center">
    
    <!-- Imagen del criptógrafo -->
    <div class="w-full md:w-5/12 px-4 mb-6 md:mb-0">
<img
  :src="require('@/assets/img/Hanon.jpg')"
  alt="Claude Shannon"
  class="rounded-lg shadow-lg w-full max-w-sm"
/>

    </div>

    <!-- Texto de la biografía -->
    <div class="w-full md:w-7/12 px-4">
      <h3 class="text-3xl font-semibold text-blueGray-700 mb-4">
        Acerca de Criptografía
      </h3>
      <p class="text-lg leading-relaxed text-blueGray-500">
        Claude Shannon, conocido como el "padre de la teoría de la información", revolucionó las bases de la criptografía moderna al establecer los fundamentos matemáticos de la comunicación digital y el cifrado. 
        Su trabajo durante la Segunda Guerra Mundial, especialmente en sistemas de cifrado, sentó las bases para el desarrollo de algoritmos seguros y el análisis de señales. Su artículo “A Mathematical Theory of Communication” (1948) cambió para siempre el campo de la ciberseguridad.
      </p>
    </div>
  </div>
</section>





<section class="py-20 bg-blueGray-50">
  <div class="container mx-auto px-4 text-center">
    <h2 class="text-3xl font-semibold text-blueGray-700 mb-12">Mis hobbies</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
      
      <!-- Tocar el violín -->
      <div class="flex flex-col items-center">
        <div class="text-emerald-500 text-5xl mb-4">
          <i class="fas fa-music"></i>
        </div>
        <h4 class="text-lg font-semibold text-blueGray-700">Tocar el violín</h4>
        <p class="text-blueGray-500 px-4">
          Me gusta expresarme a través de la música. El violín me permite conectar con mis emociones.
        </p>
      </div>

      <!-- Jugar videojuegos -->
      <div class="flex flex-col items-center">
        <div class="text-emerald-500 text-5xl mb-4">
          <i class="fas fa-gamepad"></i>
        </div>
        <h4 class="text-lg font-semibold text-blueGray-700">Jugar videojuegos</h4>
        <p class="text-blueGray-500 px-4">
          Disfruto los retos, las historias y los mundos virtuales que los videojuegos ofrecen.
        </p>
      </div>

      <!-- Leer -->
      <div class="flex flex-col items-center">
        <div class="text-emerald-500 text-5xl mb-4">
          <i class="fas fa-book"></i>
        </div>
        <h4 class="text-lg font-semibold text-blueGray-700">Leer</h4>
        <p class="text-blueGray-500 px-4">
          La lectura me permite aprender, reflexionar y explorar distintas formas de ver el mundo.
        </p>
      </div>

    </div>
  </div>
</section>




<section class="py-20 bg-white mb-20">
  <!-- contenido -->
</section>


<section class="py-20 bg-blueGray-600 text-white">
  <div class="container mx-auto text-center">
    <div class="flex flex-col items-center">
      <!-- Ícono representativo de persona -->
      <div class="text-blueGray-500 p-3 inline-flex items-center justify-center w-16 h-16 mb-6 shadow-lg rounded-full bg-white">
        <i class="fas fa-user text-xl text-blueGray-700"></i>
      </div>

      <!-- Título -->
      <h3 class="text-3xl font-semibold">Sobre mí</h3>

      <!-- Descripción personalizada -->
      <p class="text-lg font-light leading-relaxed mt-4 max-w-2xl">
        Soy Joel, estudiante de Ingeniería en Sistemas Computacionales con pasión por la tecnología, el diseño y la educación. Este sitio es una ventana a mis proyectos, ideas y aprendizajes. 
        Creo firmemente en el poder del conocimiento compartido y el desarrollo con propósito.
      </p>

      <!-- Botón opcional (GitHub, CV, contacto, etc.) -->
      <a
         href="https://github.com/JoelUriel01"
        target="_blank"
        class="mt-6 inline-block bg-emerald-500 hover:bg-emerald-600 text-white font-bold px-6 py-3 rounded shadow transition-all duration-150"
      >
        Ver mis proyectos
      </a>
    </div>
  </div>
</section>



<section class="pb-16 bg-blueGray-200 pt-32 relative">
  <div
    class="-mt-20 top-0 bottom-auto left-0 right-0 w-full absolute h-20"
    style="transform: translateZ(0);"
  >
    <svg
      class="absolute bottom-0 overflow-hidden"
      xmlns="http://www.w3.org/2000/svg"
      preserveAspectRatio="none"
      viewBox="0 0 2560 100"
    >
      <polygon class="text-blueGray-200 fill-current" points="2560 0 2560 100 0 100"></polygon>
    </svg>
  </div>
  <div class="container mx-auto">
    <div class="flex flex-wrap justify-center bg-white shadow-xl rounded-lg -mt-64 py-16 px-12 relative z-10">
      <div class="w-full text-center lg:w-8/12">
        <p class="text-4xl">✨</p>
        <h3 class="font-semibold text-3xl">Gracias por visitar</h3>
        <p class="text-blueGray-500 text-lg leading-relaxed mt-4 mb-4">
          Esta página es un espacio donde comparto lo que soy, lo que aprendo y lo que creo. Si algo de lo que viste aquí te inspira, quieres colaborar o simplemente charlar, ¡estás más que invitado!
        </p>
        <div class="flex flex-col sm:flex-row justify-center gap-4 mt-6">
          <a
            href="mailto:joel.tucorreo@email.com"
            class="text-white bg-emerald-500 hover:bg-emerald-600 font-bold px-6 py-3 rounded shadow uppercase text-sm"
          >
            Contactar
          </a>
          <a
            href="https://github.com/tuusuario"
            target="_blank"
            class="text-white bg-blueGray-700 hover:bg-blueGray-600 font-bold px-6 py-3 rounded shadow uppercase text-sm"
          >
            Ver GitHub
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

    <footer-component />
  </div>
</template>
<script>
import IndexNavbar from "@/components/Navbars/IndexNavbar.vue";
import FooterComponent from "@/components/Footers/Footer.vue";

import patternVue from "@/assets/img/pattern_vue.png";
import componentBtn from "@/assets/img/component-btn.png";
import componentProfileCard from "@/assets/img/component-profile-card.png";
import componentInfoCard from "@/assets/img/component-info-card.png";
import componentInfo2 from "@/assets/img/component-info-2.png";
import componentMenu from "@/assets/img/component-menu.png";
import componentBtnPink from "@/assets/img/component-btn-pink.png";
import documentation from "@/assets/img/documentation.png";
import login from "@/assets/img/login.jpg";
import profile from "@/assets/img/profile.png";
import landing from "@/assets/img/landing.png";
import imgReporte from "@/assets/img/reporte-urbano.png";
import Fondo from "@/assets/img/urbix-bg.jpg"


export default {
  data() {
    return {
      patternVue,
      componentBtn,
      componentProfileCard,
      componentInfoCard,
      componentInfo2,
      componentMenu,
      componentBtnPink,
      documentation,
      login,
      profile,
      landing,
      imgReporte,
      Fondo
    };
  },
  components: {
    IndexNavbar,
    FooterComponent,
  },

    methods: {
    // 👇 Aquí agregamos la función que muestra el mensaje
    llaveNoDisponible() {
      alert("🔐 Esta función aún no está disponible. ¡Muy pronto podrás consultar tu llave pública!");
    },
  },
};
</script>
