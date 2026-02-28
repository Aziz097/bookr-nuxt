<template>
  <div class="flex flex-col gap-6 w-full max-w-lg mx-auto py-10 md:py-20 justify-center min-h-[80vh]">
    
    <div class="border-2 border-border shadow-shadow bg-background rounded-base p-6 md:p-8 flex flex-col items-center justify-center text-center">
      <!-- Success Icon -->
      <div class="w-16 h-16 md:w-20 md:h-20 bg-[#dbfd00] rounded-full border-2 border-border shadow-shadow flex items-center justify-center -mt-14 mb-4 relative z-10 animate-bounce">
         <Icon name="lucide:check" class="w-8 h-8 md:w-10 md:h-10 text-black stroke-[3]" />
      </div>
      
      <h1 class="font-space font-black text-2xl md:text-3xl tracking-tight leading-none text-green-600 mb-2">
        Pembayaran Berhasil!
      </h1>
      
      <p class="font-bold opacity-80 mb-6 max-w-sm">
        Pesanan <span class="text-black bg-[#dbfd00] px-1">{{ serviceDetails?.name }}</span> kamu telah kami terima dan dijadwalkan.
      </p>

      <!-- Receipt Data -->
      <div class="w-full border-2 border-border border-dashed p-4 rounded-base bg-secondary-background flex flex-col gap-3 text-sm font-base items-start text-left">
        <div class="flex w-full justify-between items-end border-b-2 border-border border-dashed pb-2">
          <span class="opacity-70 font-bold">Booking ID</span>
          <span class="font-black font-space text-base">#BKR-{{ Math.floor(Math.random() * 10000) }}XYZ</span>
        </div>
        <div class="flex w-full justify-between items-end border-b-2 border-border border-dashed pb-2">
          <span class="opacity-70 font-bold">Tanggal</span>
          <span class="font-bold">{{ formattedDate }} Pukul 14:00</span>
        </div>
        <div class="flex w-full justify-between items-end pb-1">
           <span class="opacity-70 font-bold">Total Pembayaran</span>
           <span class="font-black text-lg">Rp {{ ((serviceDetails?.price || 0) + 2000).toLocaleString('id-ID') }}</span>
        </div>
      </div>

      <p class="text-[11px] font-bold opacity-70 mt-4 mb-2">
        Bukti pembayaran detail telah dikirimkan ke WhatsApp Anda.
      </p>
      
      <div class="w-full flex gap-3 mt-4">
        <BaseButton variant="noShadow" size="lg" class="w-full flex-1 border-dashed bg-white" @click="router.push('/')">
          Beranda
        </BaseButton>
        <BaseButton size="lg" class="w-full flex-1" @click="router.push('/')">
           Cek Jadwal
        </BaseButton>
      </div>

    </div>

  </div>
</template>

<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const serviceId = route.query.id as string

const mockServices = [
  {
    id: 'srv-1',
    name: 'VIP Room',
    price: 150000,
  },
  {
    id: 'srv-2',
    name: 'Regular PC',
    price: 15000,
  },
  {
    id: 'srv-3',
    name: 'Console Lounge',
    price: 100000,
  },
  {
    id: 'srv-4',
    name: 'Streaming Studio',
    price: 350000,
  }
]

const serviceDetails = mockServices.find(s => s.id === serviceId) || mockServices[0]

const formattedDate = new Date().toLocaleDateString('id-ID', {
  weekday: 'long',
  year: 'numeric',
  month: 'long',
  day: 'numeric',
})

</script>
