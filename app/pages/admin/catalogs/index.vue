<template>
  <NuxtLayout name="admin-dashboard">
    <div class="flex flex-col gap-6">
      
      <!-- Top Action Bar -->
      <div class="flex justify-between items-center bg-white border-2 border-border p-4 rounded-base shadow-[4px_4px_0_0_#000]">
        <h2 class="font-space font-black text-xl">Daftar Katalog (Layanan)</h2>
        <NuxtLink to="/admin/catalogs/new">
          <BaseButton color="cyan" class="shadow-[2px_2px_0_0_#000]">
            <Icon name="lucide:plus" class="w-5 h-5 mr-1" /> Tambah Baru
          </BaseButton>
        </NuxtLink>
      </div>

      <!-- Catalog Grid / List -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="catalog in mockCatalogs" :key="catalog.id" class="bg-white border-2 border-border rounded-base shadow-[4px_4px_0_0_#000] overflow-hidden flex flex-col group hover:-translate-y-1 transition-transform">
          <div class="h-40 bg-main relative border-b-2 border-border">
            <img :src="catalog.image" class="w-full h-full object-cover" />
            <div class="absolute top-2 right-2 flex gap-2">
              <span class="bg-white border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm">{{ catalog.duration }} Menit</span>
              <span v-if="catalog.isActive" class="bg-[#dbfd00] border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm">Aktif</span>
              <span v-else class="bg-gray-200 border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm text-gray-500">Draft</span>
            </div>
          </div>
          
          <div class="p-4 flex flex-col gap-2 flex-1">
            <h3 class="font-space font-black text-xl leading-tight">{{ catalog.name }}</h3>
            <p class="font-bold text-lg text-green-700">Rp {{ catalog.price.toLocaleString('id-ID') }}</p>
            <p class="text-sm font-medium opacity-70 line-clamp-2 mt-1">{{ catalog.description }}</p>
            <div class="text-xs font-bold mt-2">
              {{ catalog.unitsCount }} Unit / Item Tersedia
            </div>
          </div>
          
          <!-- Actions footer -->
          <div class="grid grid-cols-2 border-t-2 border-border bg-slate-50">
            <button class="p-3 font-bold text-sm border-r-2 border-border hover:bg-white flex items-center justify-center gap-2 group-hover:text-blue-600 transition-colors">
              <Icon name="lucide:edit-3" class="w-4 h-4" /> Edit
            </button>
            <button class="p-3 font-bold text-sm hover:bg-white flex items-center justify-center gap-2 group-hover:text-red-600 transition-colors">
              <Icon name="lucide:trash-2" class="w-4 h-4" /> Hapus
            </button>
          </div>
        </div>
      </div>
      
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
definePageMeta({ layout: false })

const mockCatalogs = [
  {
    id: 1,
    name: 'VIP Room (PC Gaming)',
    price: 150000,
    duration: 120,
    isActive: true,
    unitsCount: 2,
    image: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=600&auto=format&fit=crop',
    description: 'Ruangan private kedap suara lengkap dengan PC High End.'
  },
  {
    id: 2,
    name: 'Regular PC Gaming',
    price: 15000,
    duration: 60,
    isActive: true,
    unitsCount: 15,
    image: 'https://images.unsplash.com/photo-1593640408182-31c70c8268f5?q=80&w=600&auto=format&fit=crop',
    description: 'PC Gaming dengan spesifikasi mumpuni untuk e-sports.'
  },
  {
    id: 3,
    name: 'Streaming Studio Pro',
    price: 350000,
    duration: 180,
    isActive: false, // draft
    unitsCount: 1,
    image: 'https://images.unsplash.com/photo-1598550476439-6847785fcea6?q=80&w=600&auto=format&fit=crop',
    description: 'Studio khusus kebutuhan content creator.'
  }
]
</script>
