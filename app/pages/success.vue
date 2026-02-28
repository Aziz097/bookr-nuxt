<template>
  <div class="max-w-2xl mx-auto flex flex-col items-center justify-center gap-8 min-h-[60vh]">
    
    <div class="border-black border-4 bg-primary w-24 h-24 rounded-full flex flex-col justify-center items-center shadow-neo-sm animate-bounce">
      <Icon name="lucide:check-circle-2" class="w-12 h-12 text-black" />
    </div>

    <div class="text-center">
      <h1 class="text-4xl md:text-5xl font-black font-space mb-2">Booking Sukses!</h1>
      <p class="text-lg font-medium opacity-90">Terima kasih, pembayaran Anda telah kami terima.</p>
    </div>

    <!-- Receipt Ticket -->
    <div class="w-full border-black border-4 bg-white shadow-neo-lg rounded-xl overflow-hidden mt-4 relative">
      <!-- Decorative Neo-brutalism elements -->
      <div class="absolute -left-4 top-1/2 w-8 h-8 rounded-full bg-[#f9f9f9] border-r-4 border-black"></div>
      <div class="absolute -right-4 top-1/2 w-8 h-8 rounded-full bg-[#f9f9f9] border-l-4 border-black"></div>

      <div class="p-6 md:p-8 border-b-4 border-black border-dashed">
        <div class="flex justify-between items-start mb-6">
          <h2 class="text-2xl font-black font-space">VIP Room</h2>
          <BaseBadge color="cyan">PAID</BaseBadge>
        </div>
        
        <div class="grid grid-cols-2 gap-y-4 gap-x-8">
          <div class="flex flex-col">
            <span class="text-xs font-bold text-gray-500 uppercase">Jadwal</span>
            <span class="font-bold text-lg">01 Mar 2026</span>
            <span class="font-bold">13:00 - 15:00</span>
          </div>
          
          <div class="flex flex-col">
            <span class="text-xs font-bold text-gray-500 uppercase">Booking ID</span>
            <span class="font-bold text-lg font-mono">BKR-8921A</span>
          </div>

          <div class="flex flex-col">
            <span class="text-xs font-bold text-gray-500 uppercase">Customer</span>
            <span class="font-bold text-lg">Budi Gaming</span>
          </div>

          <div class="flex flex-col">
            <span class="text-xs font-bold text-gray-500 uppercase">Total Bayar</span>
            <span class="font-bold text-lg bg-primary px-2 py-0.5 border-2 border-black -ml-2 self-start transform -rotate-1 shadow-neo-sm">Rp 150.000</span>
          </div>
        </div>
      </div>

      <div class="p-6 bg-pink-100 flex flex-col md:flex-row gap-4 items-center justify-between">
        <p class="text-sm font-bold text-center md:text-left">Tunjukkan e-ticket ini kepada staff saat kedatangan.</p>
        <BaseButton color="white" size="sm" class="w-full md:w-auto">
          <Icon name="lucide:download" class="mr-2" /> Download
        </BaseButton>
      </div>
    </div>

    <NuxtLink to="/">
      <BaseButton color="primary" size="lg" class="mt-4 shadow-neo-sm">
        Kembali ke Beranda
      </BaseButton>
    </NuxtLink>

  </div>
</template>

<script setup lang="ts">
// In a real app we'd fetch this from the actual booking confirmation ID
</script>
