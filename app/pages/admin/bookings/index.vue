<template>
  <NuxtLayout name="admin-dashboard">
    <div class="flex flex-col gap-6">

      <!-- Header Booking Management -->
      <div class="flex flex-col md:flex-row justify-between items-start md:items-center bg-white border-2 border-border p-4 rounded-base shadow-[4px_4px_0_0_#000] gap-4">
        <div>
          <h2 class="font-space font-black text-xl md:text-2xl">Manajemen Pesanan</h2>
          <p class="text-xs font-bold opacity-70 mt-1">Lacak dan ubah status pesanan pelanggan dari WhatsApp</p>
        </div>
        
        <!-- Filters -->
        <div class="flex gap-2 w-full md:w-auto overflow-x-auto pb-1 md:pb-0 noscrollbar">
          <button @click="statusFilter = 'All'" :class="statusFilter === 'All' ? 'bg-black text-white' : 'bg-slate-50 border-border hover:bg-slate-100'" class="whitespace-nowrap px-4 py-2 border-2 rounded-base font-bold text-xs shadow-[2px_2px_0_0_#000] focus:outline-none transition-colors">Semua</button>
          <button @click="statusFilter = 'Pending'" :class="statusFilter === 'Pending' ? 'bg-yellow-300 border-black' : 'bg-slate-50 border-border hover:bg-slate-100'" class="whitespace-nowrap px-4 py-2 border-2 rounded-base font-bold text-xs shadow-[2px_2px_0_0_#000] focus:outline-none transition-colors">Pending Konfirmasi</button>
          <button @click="statusFilter = 'Berhasil'" :class="statusFilter === 'Berhasil' ? 'bg-[#dbfd00] border-black' : 'bg-slate-50 border-border hover:bg-slate-100'" class="whitespace-nowrap px-4 py-2 border-2 rounded-base font-bold text-xs shadow-[2px_2px_0_0_#000] focus:outline-none transition-colors">Berhasil</button>
          <button @click="statusFilter = 'Batal'" :class="statusFilter === 'Batal' ? 'bg-red-500 text-white border-black' : 'bg-slate-50 border-border hover:bg-slate-100'" class="whitespace-nowrap px-4 py-2 border-2 rounded-base font-bold text-xs shadow-[2px_2px_0_0_#000] focus:outline-none transition-colors">Batal</button>
        </div>
      </div>

       <!-- Table Booking List -->
       <div class="bg-white border-2 border-border rounded-base shadow-[6px_6px_0_0_#000] overflow-hidden">
         <div class="overflow-x-auto">
          <table class="w-full text-left font-medium text-sm min-w-[800px]">
            <thead class="bg-[#dbfd00] text-black border-b-2 border-border font-space">
              <tr>
                <th class="p-4 font-black">ID Pesanan</th>
                <th class="p-4 font-black">Tanggal Transaksi</th>
                <th class="p-4 font-black">Nama Klien</th>
                <th class="p-4 font-black">Layanan Booking</th>
                <th class="p-4 font-black">Status Pembayaran</th>
                <th class="p-4 font-black text-center">Aksi / Verifikasi</th>
              </tr>
            </thead>
            <tbody class="divide-y-2 divide-border">
              <tr v-for="booking in filteredBookings" :key="booking.id" class="hover:bg-slate-50 transition-colors group">
                <td class="p-4 font-bold font-mono">{{ booking.id }}</td>
                <td class="p-4">
                  <div class="font-bold">{{ booking.bookedFor }}</div>
                  <div class="text-xs opacity-70">Submit: {{ booking.submitDate }}</div>
                </td>
                <td class="p-4">
                  <div class="font-bold text-blue-600 hover:underline cursor-pointer flex items-center gap-1"><Icon name="lucide:phone" class="w-3 h-3" /> {{ booking.customer }}</div>
                  <div class="text-[11px] font-medium max-w-[150px] truncate">Catatan: "{{ booking.notes }}"</div>
                </td>
                <td class="p-4">
                  <div class="font-bold">{{ booking.unit }}</div>
                  <div class="text-xs opacity-80 text-green-700 font-bold tracking-tight">Rp {{ booking.amount.toLocaleString('id-ID') }}</div>
                </td>
                <td class="p-4">
                  <select v-model="booking.status" class="bg-white border-2 border-black font-bold text-xs px-2 py-1.5 shadow-[2px_2px_0_0_#000] rounded-sm focus:outline-none cursor-pointer"
                    :class="{'bg-[#dbfd00]': booking.status === 'Berhasil', 'bg-yellow-300': booking.status === 'Pending', 'bg-red-500 text-white': booking.status === 'Batal'}"
                  >
                    <option value="Pending">Menunggu</option>
                    <option value="Berhasil">Berhasil (Paid)</option>
                    <option value="Batal">Dibatalkan</option>
                  </select>
                </td>
                <td class="p-4 text-center border-l-2 border-border/50">
                   <button class="bg-main text-black hover:bg-black hover:text-white border-2 border-black rounded-base p-2 shadow-[2px_2px_0_0_#000] text-xs font-bold flex items-center gap-1 mx-auto transition-colors">
                     <Icon name="lucide:message-circle" class="w-4 h-4" /> Balas WA
                   </button>
                </td>
              </tr>
              
               <tr v-if="filteredBookings.length === 0">
                 <td colspan="6" class="p-8 text-center font-bold text-lg opacity-60">Belum ada data pesanan ({{ statusFilter }}).</td>
               </tr>
            </tbody>
          </table>
         </div>
       </div>

    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

definePageMeta({ layout: false })

const statusFilter = ref<'All' | 'Pending' | 'Berhasil' | 'Batal'>('All')

const mockBookings = ref([
 {
    id: '#BKR-892A1', submitDate: '28 Feb 2026', bookedFor: 'Minggu, 01 Mar 2026 (09:00 - 11:00)', customer: '0812938475', notes: 'Buka pintunya jam 9 pas ya',
    unit: 'VIP Room 01 (Lantai 1)', amount: 152000, status: 'Berhasil'
  },
  {
    id: '#BKR-892A2', submitDate: '28 Feb 2026', bookedFor: 'Senin, 02 Mar 2026 (13:00 - 14:00)', customer: '085739201992', notes: '-',
    unit: 'PC-02 (Non-Smoking)', amount: 17000, status: 'Pending'
  },
  {
    id: '#BKR-892A3', submitDate: '27 Feb 2026', bookedFor: 'Minggu, 08 Mar 2026 (19:00 - 22:00)', customer: '089938291002', notes: 'Bawa DSLR Sendiri',
    unit: 'Studio A (Razer Edition)', amount: 352000, status: 'Batal'
  }
])

const filteredBookings = computed(() => {
  if (statusFilter.value === 'All') return mockBookings.value
  return mockBookings.value.filter(b => b.status === statusFilter.value)
})

</script>
