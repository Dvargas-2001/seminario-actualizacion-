<script setup>
import { ref, computed, onMounted } from "vue";
import { useCounterStore } from "../../stores/counter";

const globalStore = useCounterStore();

const perfilId = globalStore.id;
const apiUrl = "https://apirecoleccion.gonzaloandreslucio.com/api/vehiculos";

const rutas = ref(18);
const camiones = ref(0);
const listaCamiones = ref([]);

const nuevoCamion = ref({
  placa: "",
  modelo: "",
  marca: "",
  activo: false,
  perfil_id: "1de4d974-3a97-4e8a-8b21-fbb880e23896",
});

// Estado para edición
const editando = ref(false);
const camionEditado = ref({ id: null, placa: "", modelo: "", marca: "", activo: false });

console.log(globalStore.user)

// ✅ Paginación
const paginaActual = ref(1);
const itemsPorPagina = 5;
const totalPaginas = computed(() =>
  Math.ceil(listaCamiones.value.length / itemsPorPagina)
);
const camionesPaginados = computed(() => {
  const inicio = (paginaActual.value - 1) * itemsPorPagina;
  return listaCamiones.value.slice(inicio, inicio + itemsPorPagina);
});

// ✅ Obtener camiones
const obtenerCamiones = async () => {
  try {
    const response = await fetch(`${apiUrl}?perfil_id=${"1de4d974-3a97-4e8a-8b21-fbb880e23896"}`);
    const data = await response.json();
    listaCamiones.value = data.data;
    camiones.value = data.data.length;
    paginaActual.value = 1;
  } catch (error) {
    console.error("Error al obtener camiones:", error);
  }
};

// ✅ Registrar camión
const registrarCamion = async () => {
  try {
    const response = await fetch(apiUrl, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(nuevoCamion.value),
    });

    if (!response.ok) throw new Error("Error al registrar camión");

    nuevoCamion.value = { placa: "", modelo: "", marca: "", activo: false, perfil_id: "1de4d974-3a97-4e8a-8b21-fbb880e23896" };
    await obtenerCamiones();
  } catch (error) {
    console.error(error);
  }
};

// ✅ Eliminar camión
const eliminarCamion = async (id) => {
  if (!confirm("¿Seguro que deseas eliminar este camión?")) return;

  try {
    const response = await fetch(`${apiUrl}/${id}`,
      {
        method: "DELETE",
        headers: { "Content-Type": "application/json" }
      })
      ;
    await obtenerCamiones();
  } catch (error) {
    console.error(error);
  }
};

// ✅ Activar modo edición
const activarEdicion = (camion) => {
  editando.value = true;
  camionEditado.value = { ...camion };
};

// ✅ Guardar edición
const guardarEdicion = async () => {
  try {
    const response = await fetch(`${apiUrl}/${camionEditado.value.id}`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(camionEditado.value),
    });

    if (!response.ok) throw new Error("Error al actualizar");
    editando.value = false;
    await obtenerCamiones();
  } catch (error) {
    console.error(error);
  }
};


onMounted(() => {
  obtenerCamiones();
});
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-8 text-slate-100">

    <!-- TÍTULO -->
    <h1 class="text-4xl font-bold tracking-wide text-indigo-300 mb-10">
      🚛 Gestión de Camiones
    </h1>

    <!-- DASHBOARD -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-12">

      <div
        class="bg-slate-800/60 backdrop-blur-xl border border-slate-700 rounded-2xl shadow-xl p-6 flex items-center justify-between hover:shadow-indigo-500/20 transition-all">

        <div>
          <p class="text-slate-400">Camiones disponibles</p>
          <h2 class="text-5xl font-bold text-emerald-400 mt-1">
            {{ camiones }}
          </h2>
        </div>

        <span class="bg-emerald-500/20 text-emerald-400 p-5 rounded-full text-3xl">
          🚚
        </span>
      </div>

    </div>



    <!-- FORMULARIO -->
    <div class="bg-slate-800/50 backdrop-blur-xl border border-slate-700 rounded-2xl shadow-xl p-6">

      <h2 class="text-2xl font-bold text-indigo-300 mb-6">➕ Registrar Camión</h2>

      <form @submit.prevent="registrarCamion" class="space-y-5">

        <input v-model="nuevoCamion.placa" placeholder="Placa"
          class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />

        <input v-model="nuevoCamion.marca" placeholder="Marca"
          class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />

        <input v-model="nuevoCamion.modelo" placeholder="Modelo"
          class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />

        <div>
          <label class="text-slate-300">Activo</label>
          <input v-model="nuevoCamion.activo" type="checkbox"
            class="w-[22px] h-[22px] ml-2 mt-1 rounded bg-slate-900 border border-slate-500" />
        </div>

        <button type="submit"
          class="w-full bg-indigo-600 text-white font-bold py-3 rounded-xl shadow hover:bg-indigo-700 transition">
          Registrar 🚚
        </button>

      </form>
    </div>

    <!-- LISTA DE CAMIONES -->
    <div class="bg-slate-800/50 backdrop-blur-xl border border-slate-700 rounded-2xl shadow-lg  p-6 my-12">

      <h2 class="text-2xl font-bold text-indigo-300 mb-6">
        📋 Camiones Registrados
      </h2>

      <div v-if="camionesPaginados.length" class="space-y-5">

        <!-- ITEM -->
        <div v-for="camion in camionesPaginados" :key="camion.id"
          class="p-5 bg-slate-700/40 border border-slate-600 rounded-xl shadow hover:border-indigo-400 hover:bg-indigo-600/10 transition-all flex flex-col sm:flex-row sm:items-center sm:justify-between">

          <!-- MODO EDICIÓN -->
          <div v-if="editando && camionEditado.id === camion.id" class="w-full space-y-3">

            <input v-model="camionEditado.placa"
              class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />
            <input v-model="camionEditado.marca" placeholder="Marca"
              class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />
            <input v-model="camionEditado.modelo" placeholder="Modelo"
              class="w-full p-3 bg-slate-800 text-white border border-slate-600 rounded-xl" />

            <div>
              <label class="text-slate-300">Activo</label>
              <input v-model="camionEditado.activo" type="checkbox"
                class="w-[22px] h-[22px] ml-2 mt-1 rounded bg-slate-900 border border-slate-500" />
            </div>

            <button @click="guardarEdicion"
              class="w-full bg-emerald-600 text-white font-semibold px-4 py-2 rounded-xl hover:bg-emerald-700 transition">
              💾 Guardar
            </button>

          </div>

          <!-- MODO NORMAL -->
          <div v-else>
            <p class="text-xl font-semibold text-white">🚛 {{ camion.placa }}</p>
            <p class="text-slate-400 text-sm">Marca: {{ camion.marca }}</p>
            <p class="text-slate-400 text-sm">Modelo: {{ camion.modelo }}</p>
            <p class="text-slate-400 text-sm">Estado:
              <span :class="camion.activo ? 'text-emerald-400' : 'text-rose-400'">
                {{ camion.activo ? 'Activo' : 'Inactivo' }}
              </span>
            </p>
          </div>

          <!-- BOTONES -->
          <div class="flex gap-3 mt-4 sm:mt-0">
            <button @click="activarEdicion(camion)"
              class="px-4 py-2 rounded-xl bg-blue-600 text-white hover:bg-blue-700 shadow">
              ✏️ Editar
            </button>

            <button @click="eliminarCamion(camion.id)"
              class="px-4 py-2 rounded-xl bg-rose-600 text-white hover:bg-rose-700 shadow">
              🗑 Eliminar
            </button>
          </div>

        </div>
      </div>

      <!-- SIN RESULTADOS -->
      <p v-else class="text-slate-400 italic">No hay camiones registrados</p>

      <!-- PAGINACIÓN -->
      <div v-if="totalPaginas > 1" class="flex justify-center gap-6 mt-6 items-center">

        <button @click="paginaActual--" :disabled="paginaActual === 1"
          class="px-4 py-2 rounded-xl bg-slate-700 border border-slate-600 disabled:opacity-40 hover:bg-slate-600 transition">
          ⬅️ Anterior
        </button>

        <span class="text-indigo-300 font-semibold">
          Página {{ paginaActual }} / {{ totalPaginas }}
        </span>

        <button @click="paginaActual++" :disabled="paginaActual === totalPaginas"
          class="px-4 py-2 rounded-xl bg-slate-700 border border-slate-600 disabled:opacity-40 hover:bg-slate-600 transition">
          Siguiente ➡️
        </button>
      </div>

    </div>

  </div>
</template>
