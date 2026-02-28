<template>
  <div class="flex flex-col gap-8 md:gap-12">
    
    <div class="flex flex-col-reverse md:flex-row items-end md:items-start justify-between gap-4">
      <div class="w-full md:w-auto">
        <h1 class="text-3xl md:text-5xl font-black font-space flex items-center gap-4">
          <NuxtLink to="/admin" class="hover:bg-primary rounded-md transition-colors border-[3px] border-transparent hover:border-black p-1">
            <Icon name="lucide:arrow-left" class="w-8 h-8" />
          </NuxtLink> 
          Kelola Layanan
        </h1>
        <p class="text-base md:text-lg opacity-80 mt-1 md:ml-14">Atur katalog jasa dan kustomisasi formulir booking pelanggan.</p>
      </div>
      
      <div class="flex w-full md:w-auto justify-end gap-3 self-end md:self-auto">
        <BaseButton color="primary" class="w-full md:w-auto shadow-neo-sm flex justify-center items-center gap-2">
          <Icon name="lucide:plus" class="w-5 h-5 -ml-1" /> Tambah Layanan
        </BaseButton>
        <NuxtLink to="/" target="_blank" class="w-full md:w-auto hidden md:block">
          <BaseButton color="white" class="w-full md:w-auto shadow-neo-sm flex justify-center items-center gap-2 border-[3px]">
            <Icon name="lucide:external-link" class="w-4 h-4" />
            Page View
          </BaseButton>
        </NuxtLink>
      </div>
    </div>

    <!-- Active Services List -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div v-for="service in mockServices" :key="service.id" class="border-black border-4 bg-white p-6 shadow-neo-md rounded-xl flex flex-col gap-4">
        
        <div class="flex justify-between items-start gap-4">
          <div class="flex gap-4">
            <div class="w-16 h-16 border-4 border-black rounded-lg overflow-hidden shrink-0 shadow-neo-sm">
              <img :src="service.image" class="w-full h-full object-cover" />
            </div>
            <div>
              <h3 class="text-xl font-black font-space">{{ service.name }}</h3>
              <div class="font-bold font-mono text-sm opacity-80">{{ service.duration }} Menit • Rp {{ service.price.toLocaleString('id-ID') }}</div>
            </div>
          </div>
          <BaseBadge color="cyan" rounded="md">Aktif</BaseBadge>
        </div>

        <div class="mt-4 pt-4 border-t-2 border-black border-dashed">
          <h4 class="font-bold flex items-center gap-2 mb-3">
            <Icon name="lucide:layout-list" class="w-4 h-4" /> Kustomisasi Formulir Booking
          </h4>
          
          <div class="flex flex-col gap-3">
            <label class="flex items-center gap-3 cursor-pointer">
              <input type="checkbox" checked class="w-5 h-5 accent-pink-500 border-2 border-black rounded-sm" />
              <span class="font-medium">Wajib isi Nomor WhatsApp</span>
            </label>
            <label class="flex items-center gap-3 cursor-pointer">
              <input type="checkbox" class="w-5 h-5 accent-pink-500 border-2 border-black rounded-sm" />
              <span class="font-medium">Wajib Upload Dokumen/PDF</span>
            </label>
            <label class="flex items-center gap-3 cursor-pointer">
              <input type="checkbox" checked class="w-5 h-5 accent-pink-500 border-2 border-black rounded-sm" />
              <span class="font-medium">Izinkan input Catatan Tambahan</span>
            </label>
          </div>
        </div>

        <div class="flex justify-end gap-3 mt-4 pt-4 border-t-4 border-black border-dashed">
          <BaseButton color="white" size="sm" class="shadow-neo-sm !text-red-500">Hapus</BaseButton>
          <BaseButton color="primary" size="sm" class="shadow-neo-sm">Edit</BaseButton>
        </div>

      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
const mockServices = [
  {
    id: 'srv-1',
    name: 'VIP Room',
    duration: 120,
    price: 150000,
    image: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop'
  },
  {
    id: 'srv-2',
    name: 'Streaming Studio',
    duration: 180,
    price: 350000,
    image: 'https://images.unsplash.com/photo-1598550476439-6847785fcea6?q=80&w=2070&auto=format&fit=crop'
  }
]
</script>
