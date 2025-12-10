<script setup>
import { ref, onMounted } from "vue";
import mapboxgl from "mapbox-gl";
import "mapbox-gl/dist/mapbox-gl.css";
import { useToast } from "vue-toastification";
import { useCounterStore } from "../../stores/counter";

const globalStore = useCounterStore();

const toast = useToast();

const mapContainer = ref(null);
let map;

const puntos = ref([]); // coordenadas actuales
const markers = ref([]); // objetos Marker de Mapbox
const geometry = ref({});
const distancia = ref(null);
const duracion = ref(null);
const loading = ref(false);

// Estado modal y nombre ruta
const modalOpen = ref(false);
const nombreRuta = ref("");

// Lista de rutas registradas
const rutasRegistradas = ref([]);

// Token de Mapbox
mapboxgl.accessToken =
    "pk.eyJ1IjoiZ2FzYW5jaGV6IiwiYSI6ImNtZzFtbjhzZzBwZ3AycnEyczF4dnpsOTkifQ.iMlhHXslPc5LTQeOKpL-rg";

onMounted(() => {
    map = new mapboxgl.Map({
        container: mapContainer.value,
        style: "mapbox://styles/mapbox/streets-v11",
        center: [-77.067, 3.88],
        zoom: 13,
    });

    // Click en el mapa => agregar punto
    map.on("click", (e) => {
        const coords = [e.lngLat.lng, e.lngLat.lat];
        puntos.value.push(coords);

        const marker = new mapboxgl.Marker({ color: "red" })
            .setLngLat(coords)
            .addTo(map);

        markers.value.push(marker);
    });

    obtenerRutas()
});

// 📌 Genera la  ruta
async function generarRuta() {
    if (puntos.value.length < 2) {
        toast.error("Por favor selecciona al menos 2 puntos en el mapa.");
        return;
    }

    loading.value = true;

    try {
        const coordsString = puntos.value.map((p) => p.join(",")).join(";");
        const url = `https://api.mapbox.com/directions/v5/mapbox/driving/${coordsString}?geometries=geojson&overview=full&steps=false&access_token=${mapboxgl.accessToken}`;

        const res = await fetch(url);
        const data = await res.json();

        const route = data.routes[0].geometry;
        geometry.value = route;
        distancia.value = (data.routes[0].distance / 1000).toFixed(2);
        duracion.value = (data.routes[0].duration / 60).toFixed(1);
        duracion.value = (duracion.value * 6).toFixed(1);

        dibujarRuta(route);

        // Ajustar zoom
        const bounds = new mapboxgl.LngLatBounds();
        route.coordinates.forEach((coord) => bounds.extend(coord));
        map.fitBounds(bounds, { padding: 50 });
    } catch (err) {
        console.error("Error al generar ruta:", err);
        toast.error("Ocurrió un error al generar la ruta. Intenta nuevamente.");
    } finally {
        loading.value = false;
    }
}

// 📌 Dibuja la ruta en el mapa
function dibujarRuta(route) {
    if (map.getSource("route")) {
        map.getSource("route").setData({
            type: "Feature",
            geometry: route,
        });
    } else {
        map.addSource("route", {
            type: "geojson",
            data: {
                type: "Feature",
                geometry: route,
            },
        });

        map.addLayer({
            id: "route",
            type: "line",
            source: "route",
            layout: {
                "line-join": "round",
                "line-cap": "round",
            },
            paint: {
                "line-color": "#3b82f6",
                "line-width": 5,
            },
        });
    }
}

// 📌 Resetear todo
function resetearRuta() {
    puntos.value = [];
    distancia.value = null;
    duracion.value = null;
    nombreRuta.value = "";
    geometry.value = {};

    // Borrar markers
    markers.value.forEach((m) => m.remove());
    markers.value = [];

    // Borrar la ruta
    if (map.getLayer("route")) map.removeLayer("route");
    if (map.getSource("route")) map.removeSource("route");
}

// 📌 Registrar ruta
async function registrarRuta() {
    if (!nombreRuta.value.trim()) {
        toast.error("Por favor ingresa un nombre para la ruta.");
        return;
    }

    try {
        // Construir string de coordenadas para el request de Mapbox
        const coordsString = puntos.value.map((p) => p.join(",")).join(";");
        const url = `https://api.mapbox.com/directions/v5/mapbox/driving/${coordsString}?geometries=geojson&overview=full&steps=false&access_token=${mapboxgl.accessToken}`;

        const res = await fetch(url);
        const data = await res.json();

        if (!data.routes || !data.routes.length) {
            toast.error("No se pudo obtener la ruta desde Mapbox.");
            return;
        }

        const route = data.routes[0].geometry;

        // Sacar inicio y fin
        const inicio = puntos.value[0];
        const fin = puntos.value[puntos.value.length - 1];

        // // 📤 Construir payload con coordenadas
        const payload = {
            nombre_ruta: nombreRuta.value,
            perfil_id: "1de4d974-3a97-4e8a-8b21-fbb880e23896",
            shape: geometry.value
        };


        // // 📡 Enviar a la API
        const response = await fetch("https://apirecoleccion.gonzaloandreslucio.com/api/rutas", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Accept": "application/json",
            },
            body: JSON.stringify(payload),
        });

        if (!response.ok) {
            const errorData = await response.json();
            console.error("Error al registrar ruta:", errorData);
            toast.error("Error al registrar la ruta en el servidor.");
            return;
        }

        // Guardar localmente también
        obtenerRutas();

        toast.success(`Ruta registrada: ${nombreRuta.value} ✅`);
        modalOpen.value = false;
        nombreRuta.value = "";
        resetearRuta();
    } catch (error) {
        console.error("Error general:", error);
        toast.error("Ocurrió un error al registrar la ruta.");
    }
}

async function obtenerRutas() {
    try {
        const res = await fetch(
            `https://apirecoleccion.gonzaloandreslucio.com/api/rutas?perfil_id=${"1de4d974-3a97-4e8a-8b21-fbb880e23896"}`,
            {
                method: "GET",
                headers: {
                    "Content-Type": "application/json",
                    "Accept": "application/json",
                },
            }
        );

        const data = await res.json();


        // Validar que existan rutas
        if (!data || !data.data.length) {
            toast.info("No hay rutas registradas.");
            return;
        }

        // Convertir shape de string a objeto
        rutasRegistradas.value = data?.data?.map((ruta) => ({
            id: ruta.id,
            nombre: ruta.nombre_ruta,
            route: JSON.parse(ruta.shape),    // ← AQUÍ está la clave
            inicio: JSON.parse(ruta.shape).coordinates[0][0],
            fin: JSON.parse(ruta.shape).coordinates[0].slice(-1)[0],
        }));


    } catch (error) {
        console.error("Error al obtener rutas:", error);
        toast.error("Ocurrió un error al obtener las rutas.");
    }
}



// 📌 Visualizar ruta registrada
function visualizarRuta(ruta) {
    dibujarRuta(ruta.route);

    const bounds = new mapboxgl.LngLatBounds();
    ruta.route.coordinates.forEach((coord) => bounds.extend(coord));
    map.fitBounds(bounds, {
        padding: 30,
        maxZoom: 14,   // ⬅️ Nivel máximo de zoom permitido
        duration: 600  // Opcional: animación más suave });
    })
}

// 📌 Utilidad para formatear coords
function formatCoords(coords) {
    return `${coords[1].toFixed(4)}, ${coords[0].toFixed(4)}`;
}
</script>

<template>
    <Toast />

    <div class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-6 text-slate-100">
        <!-- CREAR RUTA -->
        <div class="mb-4">
            <h2 class="text-3xl font-bold text-indigo-300 mb-2">
                🛠️ Crear Nueva Ruta
            </h2>

            <p class="text-slate-300 mb-4 text-sm md:text-base">
                Selecciona puntos en el mapa para obtener la <span class="text-blue-400 font-semibold">distancia</span>
                y el <span class="text-indigo-400 font-semibold">tiempo estimado</span>.
            </p>
        </div>

        <!-- BOTONES -->
        <div class="flex flex-col sm:flex-row gap-3 mb-6">
            <button @click="generarRuta"
                class="flex-1 sm:flex-none px-4 py-2 bg-indigo-600 text-white rounded-xl shadow hover:bg-indigo-700 transition">
                🚚 Generar Ruta
            </button>

            <button @click="resetearRuta"
                class="flex-1 sm:flex-none px-4 py-2 bg-rose-600 text-white rounded-xl shadow hover:bg-rose-700 transition">
                ♻️ Resetear
            </button>
        </div>

        <!-- RESULTADO DE RUTA -->
        <div v-if="distancia && duracion"
            class="mb-6 bg-slate-800/60 border border-slate-700 p-5 rounded-2xl shadow-xl">

            <p class="text-slate-300">
                📏 Distancia: <b class="text-blue-400">{{ distancia }} km</b>
            </p>

            <p class="text-slate-300">
                ⏱️ Duración: <b class="text-indigo-400">{{ duracion }} min</b>
            </p>

            <button @click="modalOpen = true"
                class="mt-4 px-4 py-2 bg-blue-600 text-white rounded-xl shadow hover:bg-blue-700 transition">
                ➕ Registrar Ruta
            </button>
        </div>

        <!-- MAPA -->
        <div
            class="relative w-full h-[350px] md:h-[500px] rounded-2xl shadow-2xl border border-slate-700 overflow-hidden bg-slate-800">
            <div ref="mapContainer" class="w-full h-full"></div>

            <!-- Loading -->
            <div v-if="loading"
                class="absolute inset-0 bg-slate-900/70 backdrop-blur-sm flex flex-col items-center justify-center z-10">
                <div class="w-12 h-12 border-4 border-indigo-500 border-t-transparent rounded-full animate-spin"></div>
                <p class="mt-4 text-indigo-300 font-semibold animate-pulse">
                    Calculando ruta...
                </p>
            </div>
        </div>

        <!-- MODAL -->
        <div v-if="modalOpen" class="fixed inset-0 bg-black/50 backdrop-blur-sm flex items-center justify-center z-50">
            <div class="bg-slate-800 rounded-2xl shadow-xl w-11/12 md:w-1/3 p-6 border border-slate-700">
                <h2 class="text-lg font-bold mb-4 text-indigo-300">Registrar Ruta</h2>

                <label class="block mb-2 text-sm font-medium text-slate-300">Nombre de la ruta</label>
                <input v-model="nombreRuta" type="text" placeholder="Ej: Ruta Norte Principal"
                    class="w-full border border-slate-600 rounded-lg p-2 mb-4 bg-slate-700 text-white focus:outline-none focus:ring focus:ring-indigo-400" />

                <div class="flex justify-end gap-3">
                    <button @click="modalOpen = false"
                        class="px-4 py-2 bg-slate-600 text-white rounded-lg hover:bg-slate-500">
                        Cancelar
                    </button>

                    <button @click="registrarRuta"
                        class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
                        Registrar
                    </button>
                </div>
            </div>
        </div>
        <!-- HEADER -->
        <div class="my-10">
            <h2 v-if="rutasRegistradas.length"
                class="text-3xl font-bold tracking-wide text-indigo-300 text-center md:text-left">
                🗺️ Rutas Disponibles
            </h2>
        </div>

        <!-- CARD LISTA DE RUTAS -->
        <div v-if="rutasRegistradas.length"
            class="mb-10 bg-slate-800/60 backdrop-blur-sm p-6 rounded-2xl shadow-xl border border-slate-700">

            <h2 class="text-xl font-bold mb-4 text-indigo-400 flex items-center gap-2">
                📋 Registradas ({{ rutasRegistradas.length }})
            </h2>

            <div class="max-h-80 overflow-y-auto pr-3 custom-scroll">
                <ul class="space-y-4">
                    <li v-for="(ruta, i) in rutasRegistradas" :key="i"
                        class="flex flex-col md:flex-row md:items-center md:justify-between bg-slate-700/40 border border-slate-600 hover:bg-indigo-600/20 hover:border-indigo-400 transition-all p-4 rounded-xl shadow-md">

                        <div class="flex-1">
                            <p class="text-lg font-semibold text-slate-100 flex items-center gap-2">
                                🛣️ {{ ruta.nombre }}
                            </p>
                            <small class="text-slate-400 block mt-1">
                                📍 <strong>Inicio:</strong> {{ formatCoords(ruta.inicio) }} |
                                🎯 <strong>Fin:</strong> {{ formatCoords(ruta.fin) }}
                            </small>
                        </div>

                        <button @click="visualizarRuta(ruta)"
                            class="mt-3 md:mt-0 px-5 py-2 bg-blue-600 text-white font-medium rounded-lg shadow hover:bg-blue-700 transition-all">
                            👁️ Ver
                        </button>
                    </li>
                </ul>
            </div>
        </div>
    </div>

</template>

<style scoped>
.custom-scroll::-webkit-scrollbar {
    width: 8px;
}

.custom-scroll::-webkit-scrollbar-thumb {
    background-color: #6366f1;
    border-radius: 4px;
}

.custom-scroll::-webkit-scrollbar-track {
    background-color: rgba(255, 255, 255, 0.1);
}
</style>
