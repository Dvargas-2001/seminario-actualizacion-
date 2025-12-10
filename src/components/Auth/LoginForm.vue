<script setup>
import { ref, reactive } from 'vue';
import { useRouter } from 'vue-router';
const router = useRouter();

const API = import.meta.env.VITE_API_URL || 'http://localhost:3000';

// Estado del formulario
const formData = reactive({
  correo: '',
  contraseña: ''
});

const showPassword = ref(false);
const loading = ref(false);
const error = ref('');
const formErrors = reactive({});

const emit = defineEmits([ "update:isLogin" ]);

/** Validar campos */
function validateForm() {
  const errors = {};
  if (!formData.correo) {
    errors.correo = 'El correo es obligatorio';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.correo)) {
    errors.correo = 'El correo no es válido';
  }
  if (!formData.contraseña) {
    errors.contraseña = 'La contraseña es obligatoria';
  }
  Object.assign(formErrors, errors);
  return Object.keys(errors).length === 0;
}

/** Enviar formulario */
async function handleSubmit(e) {
  e.preventDefault();
  if (!validateForm()) return;

  error.value = '';
  loading.value = true;

  try {
    const res = await fetch(`${API}/api/auth/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ correo: formData.correo, contraseña: formData.contraseña })
    });
    const data = await res.json();
    if (!res.ok) {
      error.value = data.error || 'Correo o contraseña incorrectos';
      loading.value = false;
      return;
    }

    // Guardar token y usuario
    localStorage.setItem('auth', data.token);
    localStorage.setItem('id', JSON.stringify(data.user.perfil_id));
    localStorage.setItem('user', JSON.stringify(data.user));

    // Emitir hacia padre para cambiar la vista y redirigir
    emit('update:isLogin', true);
    router.push('/Dashboard');
  } catch (err) {
    console.error(err);
    error.value = 'Error de conexión';
  } finally {
    loading.value = false;
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center p-4">

    <div class="w-full max-w-md bg-gray-900/80 backdrop-blur-xl border border-gray-700 rounded-2xl shadow-2xl p-8 animate-fade-in">

      <!-- Logo / Icono -->
      <div class="text-center">
        <div class="w-20 h-20 mx-auto mb-4 bg-gradient-to-br from-green-400 to-green-600 rounded-full flex items-center justify-center text-white text-3xl shadow-lg">
          🚚
        </div>
        <h1 class="text-3xl font-bold text-white">Iniciar Sesión</h1>
        <p class="text-gray-300 mt-1">Bienvenido a <strong class="text-green-400">TruckClean</strong></p>
      </div>

      <!-- FORMULARIO -->
      <form @submit="handleSubmit" class="space-y-6 mt-6">

        <!-- Correo -->
        <div>
          <label class="block text-sm text-gray-300 mb-1">Correo electrónico</label>
          <input
            v-model="formData.correo"
            type="email"
            placeholder="example@correo.com"
            class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
            :disabled="loading"
          />
          <p v-if="formErrors.correo" class="text-sm text-red-400 mt-1">{{ formErrors.correo }}</p>
        </div>

        <!-- Contraseña -->
        <div>
          <label class="block text-sm text-gray-300 mb-1">Contraseña</label>
          <div class="relative">
            <input
              v-model="formData.contraseña"
              :type="showPassword ? 'text' : 'password'"
              placeholder="••••••••"
              class="w-full bg-gray-800 text-gray-200 border border-gray-700 rounded-lg p-3 pr-12 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition"
              :disabled="loading"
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
          <p v-if="formErrors.contraseña" class="text-sm text-red-400 mt-1">{{ formErrors.contraseña }}</p>
        </div>

        <!-- Error global -->
        <div
          v-if="error"
          class="p-3 text-sm text-red-300 bg-red-800/20 border border-red-600 rounded-lg"
        >
          {{ error }}
        </div>

        <!-- Botón -->
        <button
          type="submit"
          :disabled="loading"
          class="w-full bg-green-600 hover:bg-green-700 text-white font-semibold py-3 rounded-lg transition-all shadow-lg hover:shadow-green-700/30 disabled:opacity-50 flex items-center justify-center"
        >
          <span v-if="loading" class="animate-spin border-2 border-white border-t-transparent rounded-full w-5 h-5 mr-2"></span>
          {{ loading ? 'Ingresando...' : 'Ingresar' }}
        </button>
      </form>

      <!-- Cambiar a registro -->
      <div class="mt-6 text-center">
        <p class="text-sm text-gray-400">
          ¿No tienes una cuenta?
          <button
            @click="emit('update:isLogin', false)"
            class="text-green-400 hover:underline font-medium"
          >
            Regístrate aquí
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

