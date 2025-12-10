<script setup>
import { ref } from 'vue'
// Si no tienes LoginForm / RegisterForm aún, puedes comentarlos o poner divs simples
 import LoginForm from '../../components/Auth/LoginForm.vue'
 import RegisterForm from '../../components/Auth/RegisterForm.vue'

const isLogin = ref(true)

function toggleForm() {
  isLogin.value = !isLogin.value
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-900 via-gray-800 to-gray-900 flex items-center justify-center p-4 relative">

    <!-- Fondo decorativo -->
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute -top-40 -right-40 w-96 h-96 bg-green-500/10 rounded-full blur-3xl"></div>
      <div class="absolute -bottom-40 -left-40 w-96 h-96 bg-green-300/10 rounded-full blur-3xl"></div>
    </div>

    <!-- CONTENEDOR PRINCIPAL -->
    <div class="relative w-full max-w-6xl mx-auto grid lg:grid-cols-2 gap-10 items-center">

      <!-- PANEL IZQUIERDO - INFO / BRAND -->
      <div class="space-y-8 text-center lg:text-left">

        <div class="space-y-2">
          <h1 class="text-5xl font-extrabold tracking-tight">
            <span class="text-green-500 drop-shadow-xl">Truck</span>
            <span class="text-white">Clean</span>
          </h1>

          <p class="text-xl text-gray-300 max-w-md">
            Sistema avanzado de gestión de vehículos y rutas para servicios urbanos.
          </p>

          <p class="text-lg text-gray-400">Buenaventura, Colombia</p>
        </div>

        <!-- Íconos de características -->
        <div class="space-y-5">

          <!-- Gestión de vehículos -->
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 bg-green-500/15 border border-green-500/20 rounded-xl flex items-center justify-center">
              <svg class="w-6 h-6 text-green-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>

            <div>
              <h3 class="font-semibold text-gray-100">Gestión de Vehículos</h3>
              <p class="text-sm text-gray-400">Control completo de flotas TruckClean</p>
            </div>
          </div>

          <!-- Planificación de rutas -->
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 bg-gray-600/20 border border-gray-500/20 rounded-xl flex items-center justify-center">
              <svg class="w-6 h-6 text-gray-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-1.447-.894L15 4m0 13V4m0 0L9 7" />
              </svg>
            </div>

            <div>
              <h3 class="font-semibold text-gray-100">Planificación de Rutas</h3>
              <p class="text-sm text-gray-400">Optimización de transporte y recorridos</p>
            </div>
          </div>

          <!-- Mapas interactivos -->
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 bg-green-500/15 border border-green-500/20 rounded-xl flex items-center justify-center">
              <svg class="w-6 h-6 text-green-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
            </div>

            <div>
              <h3 class="font-semibold text-gray-100">Mapas Interactivos</h3>
              <p class="text-sm text-gray-400">Geolocalización y seguimiento en vivo</p>
            </div>
          </div>

        </div>
      </div>

      <!-- PANEL DERECHO - FORMULARIOS -->
      <div class="flex w-full items-center justify-center">

        <div v-if="isLogin" class="w-full">
          <LoginForm v-model:isLogin="isLogin" />
        </div>

        <div v-else class="w-full">
          <RegisterForm v-model:isLogin="isLogin" />
        </div>

      </div>

    </div>
  </div>
</template>

