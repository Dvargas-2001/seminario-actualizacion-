<script setup>
import { ref, onMounted, nextTick } from "vue";
import { useCounterStore } from "../../stores/counter";


const rutas = ref(0);
const camiones = ref(0);
const globalStore = useCounterStore();


const obtenerCamiones = async () => {
  try {

    const response = await fetch(
      `https://apirecoleccion.gonzaloandreslucio.com/api/vehiculos?perfil_id=${"1de4d974-3a97-4e8a-8b21-fbb880e23896"}`
    );
    const data = await response.json();
    camiones.value = data.data.length;
  } catch (error) {
    console.error("Error al obtener camiones:", error);
  }
};

const obtenerRutas = async () => {
  try {
    const res = await fetch(
      `https://apirecoleccion.gonzaloandreslucio.com/api/rutas?perfil_id=${"1de4d974-3a97-4e8a-8b21-fbb880e23896"}`
    );
    const data = await res.json();
    rutas.value = data.data.length;
  } catch (error) {
    console.error("Error al obtener rutas:", error);
  }
};




onMounted(async () => {
  await obtenerCamiones();
  await obtenerRutas();
});
</script>



<template>
  <div
    class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-6 lg:p-10 space-y-10"
    style="animation: fadein 0.5s ease-out"
  >

    <!-- Header -->
    <div class="bg-white/80 backdrop-blur-xl shadow-xl rounded-3xl p-8 border border-blue-200">
      <h1 class="text-4xl md:text-5xl font-extrabold text-blue-700 flex items-center gap-3">
        🚛 TruckClean Dashboard
      </h1>

      <p 
        v-if="globalStore?.user?.nombre" 
        class="mt-3 text-xl font-semibold text-blue-600"
      >
        ¡Bienvenido de nuevo! ✨
      </p>

      <p class="mt-4 text-gray-600 text-lg leading-relaxed">
        <strong>TruckClean</strong> optimiza la gestión de camiones de aseo urbano y rutas
        para mantener una ciudad más limpia, eficiente y organizada.
      </p>

      <!-- Chips -->
      <div class="mt-4 flex flex-wrap gap-3">

        <span class="px-4 py-1 rounded-full text-sm font-medium shadow-sm border border-blue-300 bg-blue-50 text-blue-700">
          🌐 Gestión Inteligente
        </span>

        <span class="px-4 py-1 rounded-full text-sm font-medium shadow-sm border border-purple-300 bg-purple-50 text-purple-700">
          📍 Control de Rutas
        </span>

        <span class="px-4 py-1 rounded-full text-sm font-medium shadow-sm border border-teal-300 bg-teal-50 text-teal-700">
          🚚 Flota Activa
        </span>

      </div>
    </div>

    <!-- Cards -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

      <!-- Card Rutas -->
      <div
        class="bg-white rounded-3xl shadow-md hover:shadow-2xl transition-all duration-300 
               p-6 border border-blue-200 flex items-center justify-between"
      >
        <div>
          <p class="text-gray-500 font-medium">Rutas activas</p>
          <h2 class="text-5xl font-extrabold text-blue-600">{{ rutas }}</h2>
        </div>
        <span class="bg-blue-100 text-blue-600 p-5 rounded-full text-4xl">📍</span>
      </div>

      <!-- Card Camiones -->
      <div
        class="bg-white rounded-3xl shadow-md hover:shadow-2xl transition-all duration-300 
               p-6 border border-teal-200 flex items-center justify-between"
      >
        <div>
          <p class="text-gray-500 font-medium">Camiones disponibles</p>
          <h2 class="text-5xl font-extrabold text-teal-600">{{ camiones }}</h2>
        </div>
        <span class="bg-teal-100 text-teal-600 p-5 rounded-full text-4xl">🚛</span>
      </div>

      <!-- Card Motivacional -->
      <div
        class="bg-gradient-to-br from-blue-600 to-blue-700 text-white rounded-3xl shadow-md 
               hover:shadow-2xl transition-all duration-300 p-6 flex flex-col items-start"
      >
        <p class="text-lg font-medium opacity-90 mb-2">Impacto Ambiental</p>
        <h2 class="text-4xl font-extrabold">🌍 + Organización = + Futuro</h2>
        <p class="mt-3 text-sm opacity-90">Cada ruta optimizada añade valor a la sostenibilidad de la ciudad.</p>
      </div>

    </div>

  </div>

  <!-- Animación global SIN STYLE -->
  <div style="
      @keyframes fadein {
        from { opacity: 0; transform: translateY(12px); }
        to { opacity: 1; transform: translateY(0); }
      }
  "></div>
</template>