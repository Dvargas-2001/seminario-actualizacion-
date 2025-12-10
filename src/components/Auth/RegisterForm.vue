<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
const router = useRouter();

const API = import.meta.env.VITE_API_URL || 'http://localhost:3000';

const form = ref({
  nombre: '',
  apellido: '',
  correo: '',
  contraseña: '',
});

const showPassword = ref(false);
const isLoading = ref(false);
const error = ref('');

const emit = defineEmits([ "update:isLogin" ]);

async function handleSubmit(e) {
  e.preventDefault();
  isLoading.value = true;
  error.value = '';

  try {
    const res = await fetch(`${API}/api/auth/register`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    });
    const data = await res.json();
    if (!res.ok) {
      error.value = data.error || 'Error creando cuenta';
      isLoading.value = false;
      return;
    }

    emit('update:isLogin', true);
 
  } catch (err) {
    console.error(err);
    error.value = 'Error de conexión';
  } finally {
    isLoading.value = false;
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center  p-4">

    <div class="w-full max-w-md bg-gray-900/80 backdrop-blur-xl border border-gray-700 rounded-2xl shadow-2xl p-8 animate-fade-in">

      <div class="text-center">
        <div class="w-20 h-20 mx-auto mb-4 bg-gradient-to-br from-green-400 to-green-600 rounded-full flex items-center justify-center text-white text-3xl shadow-lg">
          📝
        </div>
        <h1 class="text-3xl font-bold text-white">Crear Cuenta</h1>
        <p class="text-gray-300 mt-1">
          Únete al sistema de gestión <strong class="text-green-400">TruckClean</strong>
        </p>
      </div>

      <!-- FORMULARIO -->
      <form @submit="handleSubmit" class="space-y-6 mt-6">

        <!-- Nombre y apellido -->
        <div class="grid grid-cols-2 gap-4">
          <div>
            <label class="block text-sm text-gray-300 mb-1">Nombre</label>
            <input
              v-model="form.nombre"
              type="text"
              placeholder="Juan"
              class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
            />
          </div>

          <div>
            <label class="block text-sm text-gray-300 mb-1">Apellido</label>
            <input
              v-model="form.apellido"
              type="text"
              placeholder="Pérez"
              class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
            />
          </div>
        </div>

        <!-- Correo -->
        <div>
          <label class="block text-sm text-gray-300 mb-1">Correo electrónico</label>
          <input
            v-model="form.correo"
            type="email"
            placeholder="example@correo.com"
            class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
          />
        </div>

        <!-- Contraseña -->
        <div>
          <label class="block text-sm text-gray-300 mb-1">Contraseña</label>
          <div class="relative">
            <input
              v-model="form.contraseña"
              :type="showPassword ? 'text' : 'password'"
              placeholder="••••••••"
              class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 pr-12 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
            />
            <button
              type="button"
              @click="showPassword = !showPassword"
              class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-200"
            >
              <span v-if="showPassword">🙈</span>
              <span v-else>👁️</span>
            </button>
          </div>
        </div>

        <!-- Error -->
        <div v-if="error" class="p-3 text-sm text-red-300 bg-red-800/20 border border-red-600 rounded-lg">
          {{ error }}
        </div>

        <!-- Botón -->
        <button
          type="submit"
          :disabled="isLoading"
          class="w-full bg-green-600 hover:bg-green-700 text-white font-semibold py-3 rounded-lg transition-all shadow-lg hover:shadow-green-700/30 disabled:opacity-50 flex items-center justify-center"
        >
          <span v-if="isLoading" class="animate-spin border-2 border-white border-t-transparent rounded-full w-5 h-5 mr-2"></span>
          {{ isLoading ? 'Creando cuenta...' : 'Crear Cuenta' }}
        </button>
      </form>

      <!-- Ir a login -->
      <div class="mt-6 text-center">
        <p class="text-sm text-gray-400">
          ¿Ya tienes una cuenta?
          <button
            @click="emit('update:isLogin', true)"
            class="text-green-400 hover:underline font-medium"
          >
            Inicia sesión aquí
          </button>
        </p>
      </div>

    </div>
  </div>
</template>

<style scoped>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fade-in 0.4s ease-out;
}
</style>
