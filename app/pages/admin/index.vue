<template>
  <NuxtLayout name="admin-dashboard">
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <!-- Stats Cards -->
      <div class="bg-white border-2 border-border p-6 rounded-base shadow-[4px_4px_0_0_#000] hover:-translate-y-1 transition-transform cursor-default">
        <h3 class="font-bold text-sm opacity-70 mb-2">Total Pendapatan (Bulan Ini)</h3>
        <p class="font-space font-black text-3xl">Rp 15.2M</p>
        <p class="text-xs font-bold text-green-600 mt-2">↑ 12% dari bulan lalu</p>
      </div>
      <div class="bg-[#dbfd00] border-2 border-border p-6 rounded-base shadow-[4px_4px_0_0_#000] hover:-translate-y-1 transition-transform cursor-default">
        <h3 class="font-bold text-sm mb-2 opacity-80">Pesanan Aktif Hari Ini</h3>
        <p class="font-space font-black text-3xl">24</p>
        <p class="text-xs font-bold mt-2">5 Menunggu Konfirmasi</p>
      </div>
      <div class="bg-white border-2 border-border p-6 rounded-base shadow-[4px_4px_0_0_#000] hover:-translate-y-1 transition-transform cursor-default">
        <h3 class="font-bold text-sm opacity-70 mb-2">Total Layanan (Katalog)</h3>
        <p class="font-space font-black text-3xl">12</p>
        <p class="text-xs font-bold text-blue-600 mt-2">2 Sedang Diperbarui</p>
      </div>
      <div class="bg-white border-2 border-border p-6 rounded-base shadow-[4px_4px_0_0_#000] hover:-translate-y-1 transition-transform cursor-default">
        <h3 class="font-bold text-sm opacity-70 mb-2">Total Pelanggan</h3>
        <p class="font-space font-black text-3xl">892</p>
        <p class="text-xs font-bold text-green-600 mt-2">↑ 42 Pelanggan Baru</p>
      </div>
    </div>

    <!-- Modul Overview -->
    <section class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      
      <!-- Recent Bookings Table -->
      <div class="bg-white border-2 border-border rounded-base shadow-[4px_4px_0_0_#000] flex flex-col overflow-hidden">
        <div class="p-5 border-b-2 border-border flex justify-between items-center bg-slate-50">
          <h2 class="font-space font-black text-xl">Pesanan Terbaru</h2>
          <NuxtLink to="/admin/bookings" class="text-xs font-bold underline hover:opacity-70">Lihat Semua</NuxtLink>
        </div>
        <div class="p-0 overflow-x-auto">
          <table class="w-full text-left font-medium text-sm">
            <thead class="bg-main text-black border-b-2 border-border">
              <tr>
                <th class="p-4 font-black">ID Booking</th>
                <th class="p-4 font-black">Nama Pelanggan</th>
                <th class="p-4 font-black">Layanan</th>
                <th class="p-4 font-black">Status</th>
              </tr>
            </thead>
            <tbody class="divide-y-2 divide-border">
              <tr class="hover:bg-slate-50">
                <td class="p-4 font-bold">#BKR-001</td>
                <td class="p-4">Budi Santoso</td>
                <td class="p-4">VIP Room 01</td>
                <td class="p-4"><span class="bg-[#dbfd00] border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm">LUNAS</span></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="p-4 font-bold">#BKR-002</td>
                <td class="p-4">Ayu Lestari</td>
                <td class="p-4">Lounge Biru</td>
                <td class="p-4"><span class="bg-yellow-300 border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm">MENUNGGU</span></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="p-4 font-bold">#BKR-003</td>
                <td class="p-4">Deni Chandra</td>
                <td class="p-4">PC-02 (Non-Smoking)</td>
                <td class="p-4"><span class="bg-[#dbfd00] border-2 border-black font-bold text-xs px-2 py-1 shadow-[2px_2px_0_0_#000] rounded-sm">LUNAS</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

       <!-- Action Shortcuts -->
       <div class="flex flex-col gap-4">
        <h2 class="font-space font-black text-xl mb-2">Aksi Cepat</h2>
        <NuxtLink to="/admin/catalogs" class="bg-white border-2 border-border p-5 rounded-base shadow-[4px_4px_0_0_#000] flex items-center gap-4 hover:-translate-y-1 hover:bg-[#dbfd00]/20 transition-all cursor-pointer group">
          <div class="w-12 h-12 bg-[#dbfd00] border-2 border-black rounded-base flex items-center justify-center shadow-[2px_2px_0_0_#000] group-hover:bg-white transition-colors">
            <Icon name="lucide:plus-circle" class="w-6 h-6" />
          </div>
          <div>
            <h3 class="font-black text-lg">Tambah Katalog Baru</h3>
            <p class="text-xs font-bold opacity-70">Buat layanan atau produk baru untuk ditampilkan</p>
          </div>
        </NuxtLink>
         <div class="bg-white border-2 border-border p-5 rounded-base shadow-[4px_4px_0_0_#000] flex items-center gap-4 hover:-translate-y-1 hover:bg-[#dbfd00]/20 transition-all cursor-pointer group">
          <div class="w-12 h-12 bg-main border-2 border-black rounded-base flex items-center justify-center shadow-[2px_2px_0_0_#000] group-hover:bg-white transition-colors">
            <Icon name="lucide:settings" class="w-6 h-6" />
          </div>
          <div>
            <h3 class="font-black text-lg">Pengaturan Profil Publik</h3>
            <p class="text-xs font-bold opacity-70">Ubah foto branding, tajuk, dan tautan sosial media Anda</p>
          </div>
        </div>
      </div>

    </section>
  </NuxtLayout>
</template>

<script setup lang="ts">
definePageMeta({
  layout: false // Using layout wrapper locally
})
</script>
