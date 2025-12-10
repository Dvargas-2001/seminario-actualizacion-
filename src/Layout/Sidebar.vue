<script setup>
import { ref, computed } from "vue";
import { RouterView, RouterLink, useRoute, useRouter } from "vue-router";
import {
  ChartBarIcon,
  MapIcon,
  TruckIcon,
  ArrowLeftOnRectangleIcon,
  UserCircleIcon,
} from "@heroicons/vue/24/outline";

const sidebarOpen = ref(false);
const route = useRoute();
const router = useRouter();

const menu = [
  { name: "Dashboard", icon: ChartBarIcon, path: "/Dashboard" },
  { name: "Rutas", icon: MapIcon, path: "/Rutas" },
  { name: "Camiones", icon: TruckIcon, path: "/Camiones" },
];

// 🧠 Obtenemos usuario del localStorage
const user = computed(() => {
  const data = localStorage.getItem("user");
  return data ? JSON.parse(data) : null;
});

const logout = () => {
  localStorage.clear(); // Limpia datos de sesión
  router.push("/login"); // Redirige al login
};
</script>

<<template>
  <div class="flex min-h-screen bg-gradient-to-br from-green-50 via-white to-blue-50">

    <!-- SIDEBAR DESKTOP -->
    <aside
      class="hidden lg:flex lg:w-64 h-[100vh] fixed bg-white/80 backdrop-blur-xl shadow-xl 
             border-r border-green-100 flex-col justify-between p-6"
    >
      <div>
        <h2 class="text-3xl font-extrabold mb-10 flex items-center gap-2 text-green-600">
          🌿 Truck<span class="text-blue-500">Clean</span>
        </h2>

        <!-- PERFIL -->
        <div
          v-if="user"
          class="flex items-center gap-4 bg-green-50/60 rounded-2xl p-4 mb-8 border border-green-200"
        >
          <img
            v-if="user.foto"
            :src="user.foto"
            class="w-12 h-12 rounded-full object-cover border-2 border-green-500"
          />

          <UserCircleIcon
            v-else
            class="w-12 h-12 text-green-600 border-2 border-green-500 rounded-full"
          />

          <div class="text-sm">
            <p class="font-semibold text-green-700">{{ user.nombre }} {{ user.apellido }}</p>
            <p class="text-gray-500 text-xs">{{ user.correo }}</p>
          </div>
        </div>

        <!-- MENÚ -->
        <nav class="flex flex-col gap-2">
          <RouterLink
            v-for="item in menu"
            :key="item.name"
            :to="item.path"
            class="group flex items-center gap-3 px-3 py-2 rounded-xl transition-all duration-300"
            :class="route.path === item.path 
              ? 'bg-green-600 text-white shadow-lg' 
              : 'text-gray-700 hover:bg-green-100 hover:text-green-700'"
          >
            <component :is="item.icon" class="w-6 h-6" />
            <span class="font-medium">{{ item.name }}</span>
          </RouterLink>
        </nav>
      </div>

      <!-- CERRAR SESIÓN -->
      <button
        @click="logout"
        class="flex items-center gap-3 px-3 py-2 rounded-xl text-red-500 
               hover:bg-red-100 transition-all duration-300 font-medium"
      >
        <ArrowLeftOnRectangleIcon class="w-6 h-6" />
        Cerrar sesión
      </button>
    </aside>

    <div class="hidden lg:flex lg:w-64"></div>

    <!-- SIDEBAR MOBILE OVERLAY -->
    <div v-if="sidebarOpen" class="fixed inset-0 z-40 lg:hidden">
      <div class="absolute inset-0 bg-black/40" @click="sidebarOpen = false"></div>

      <aside
        class="relative w-64 h-full bg-white/90 backdrop-blur-xl p-6 text-gray-800 shadow-xl flex flex-col justify-between"
      >
        <button @click="sidebarOpen = false" class="absolute top-4 right-4 text-gray-700 text-2xl">✕</button>

        <div>
          <h2 class="text-3xl font-extrabold mb-8 flex items-center gap-2 text-green-600">
            🌿 Truck<span class="text-blue-500">Clean</span>
          </h2>

          <div
            v-if="user"
            class="flex items-center gap-4 bg-green-50 border border-green-200 rounded-2xl p-4 mb-6"
          >
            <img
              v-if="user.foto"
              :src="user.foto"
              class="w-12 h-12 rounded-full border-2 border-green-500 object-cover"
            />

            <UserCircleIcon
              v-else
              class="w-12 h-12 text-green-600 border-2 border-green-500 rounded-full"
            />

            <div class="text-sm">
              <p class="font-semibold text-green-700">{{ user.nombre }} {{ user.apellido }}</p>
              <p class="text-gray-500 text-xs">{{ user.correo }}</p>
            </div>
          </div>

          <nav class="flex flex-col gap-2">
            <RouterLink
              v-for="item in menu"
              :key="item.name"
              :to="item.path"
              @click="sidebarOpen = false"
              class="flex items-center gap-3 px-3 py-2 rounded-xl transition-all duration-300"
              :class="route.path === item.path 
                ? 'bg-green-600 text-white shadow-lg' 
                : 'text-gray-700 hover:bg-green-100 hover:text-green-700'"
            >
              <component :is="item.icon" class="w-6 h-6" />
              <span>{{ item.name }}</span>
            </RouterLink>
          </nav>
        </div>

        <button
          @click="logout"
          class="flex items-center gap-3 px-3 py-2 rounded-xl text-red-500 hover:bg-red-100 transition-all"
        >
          <ArrowLeftOnRectangleIcon class="w-6 h-6" />
          Cerrar sesión
        </button>
      </aside>
    </div>

    <!-- CONTENIDO -->
    <main class="flex-1 p-4 lg:p-0">
      <button
        class="lg:hidden mb-4 px-4 py-2 bg-green-600 text-white rounded-xl shadow hover:bg-green-700 transition"
        @click="sidebarOpen = true"
      >
        ☰ Menú
      </button>

      <RouterView />
    </main>
  </div>
</template>

