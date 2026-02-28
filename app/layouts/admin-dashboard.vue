<template>
  <div class="h-full flex flex-col md:flex-row">
    <!-- Sidebar Navigation -->
    <aside class="w-full md:w-64 bg-[#dbfd00] border-r-2 border-border shadow-[2px_0_0_0_#000] flex flex-col z-20">
      <div class="p-4 border-b-2 border-border">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-black rounded-base flex items-center justify-center text-white font-space font-black text-xl shadow-[2px_2px_0_0_#fff]">
            B
          </div>
          <span class="font-space font-black tracking-tighter text-xl">Bookr Admin</span>
        </div>
      </div>
      
      <nav class="flex-1 p-4 flex flex-col gap-2">
        <NuxtLink to="/admin" class="flex items-center gap-3 p-3 rounded-base font-bold text-sm transition-colors" :class="route.path === '/admin' ? 'bg-black text-white shadow-[2px_2px_0_0_#fff]' : 'hover:bg-black/10 text-black border-2 border-transparent hover:border-black'">
          <Icon name="lucide:layout-dashboard" class="w-5 h-5" />
          Dashboard
        </NuxtLink>
        <NuxtLink to="/admin/catalogs" class="flex items-center gap-3 p-3 rounded-base font-bold text-sm transition-colors" :class="route.path.includes('/admin/catalogs') ? 'bg-black text-white shadow-[2px_2px_0_0_#fff]' : 'hover:bg-black/10 text-black border-2 border-transparent hover:border-black'">
          <Icon name="lucide:book-open" class="w-5 h-5" />
          Manajemen Katalog
        </NuxtLink>
        <NuxtLink to="/admin/bookings" class="flex items-center gap-3 p-3 rounded-base font-bold text-sm transition-colors" :class="route.path.includes('/admin/bookings') ? 'bg-black text-white shadow-[2px_2px_0_0_#fff]' : 'hover:bg-black/10 text-black border-2 border-transparent hover:border-black'">
          <Icon name="lucide:calendar-check" class="w-5 h-5" />
          Pesanan Masuk
        </NuxtLink>
        <div class="mt-auto">
          <NuxtLink to="/" class="flex items-center gap-3 p-3 rounded-base font-bold text-sm transition-colors hover:bg-black/10 text-black border-2 border-transparent hover:border-black w-full text-left">
            <Icon name="lucide:external-link" class="w-5 h-5" />
            Lihat Halaman Publik
          </NuxtLink>
        </div>
      </nav>
    </aside>

    <!-- Main Content Area -->
    <main class="flex-1 overflow-y-auto p-4 md:p-8 bg-slate-50 min-h-screen">
      <!-- Admin Header -->
      <header class="flex justify-between items-center mb-8 bg-white p-4 border-2 border-border shadow-[4px_4px_0_0_#000] rounded-base">
        <h1 class="font-space font-black text-2xl uppercase tracking-tight">{{ title }}</h1>
        
        <div class="flex items-center gap-4">
          <div class="text-right hidden sm:block">
            <p class="font-bold text-sm">Admin Sentinel</p>
            <p class="text-[10px] opacity-70 font-semibold">Superadmin</p>
          </div>
          <div class="w-10 h-10 rounded-full border-2 border-border overflow-hidden">
            <img src="https://images.unsplash.com/photo-1566492031525-87829a2861c2?q=80&w=2070&auto=format&fit=crop" class="w-full h-full object-cover" />
          </div>
        </div>
      </header>

      <!-- Slot for individual pages -->
      <slot />

    </main>
  </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router'
import { computed } from 'vue'

const route = useRoute()

const title = computed(() => {
  if (route.path === '/admin') return 'Dashboard Monitoring'
  if (route.path.includes('/admin/catalogs')) return 'Manajemen Katalog'
  if (route.path.includes('/admin/bookings')) return 'Daftar Pesanan'
  return 'Admin Panel'
})
</script>
