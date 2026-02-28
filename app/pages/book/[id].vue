<template>
  <div class="flex flex-col gap-6 w-full max-w-5xl mx-auto pb-10">
    
    <!-- Top Nav Action -->
    <div class="flex items-center gap-4">
      <BaseButton variant="noShadow" size="icon" @click="goBack" class="rounded-full !w-10 !h-10 hover:-translate-x-1 hover:translate-y-0 shadow-[2px_2px_0_0_#000] hover:shadow-[0_0_0_0_#000] border-2">
        <Icon name="lucide:arrow-left" class="w-5 h-5 text-black" />
      </BaseButton>
      <h1 class="font-space font-black text-xl md:text-2xl uppercase tracking-tighter">Pesan Layanan</h1>
    </div>

    <div class="flex flex-col md:flex-row gap-6 lg:gap-8 mt-2">
      <!-- Left Column: Service Details & Selection -->
      <div class="flex-1 flex flex-col gap-6">
        
        <!-- Service Overview Component/Section -->
        <div class="border-2 border-border shadow-shadow rounded-base overflow-hidden bg-background">
          <!-- Interactive Image Carousel -->
          <div class="h-48 md:h-64 bg-main relative border-b-2 border-border group overflow-hidden">
            <img :src="serviceDetails?.images[currentImageIndex]" class="w-full h-full object-cover transition-all duration-300" alt="Service Image" />
            
            <!-- Prev/Next Controls -->
            <button @click="prevImage" class="absolute left-2 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 bg-white border-2 border-border shadow-[2px_2px_0_0_#000] rounded-full flex items-center justify-center hover:bg-main transition-colors opacity-0 group-hover:opacity-100 focus:opacity-100 z-20">
              <Icon name="lucide:chevron-left" class="w-5 h-5" />
            </button>
            <button @click="nextImage" class="absolute right-2 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 bg-white border-2 border-border shadow-[2px_2px_0_0_#000] rounded-full flex items-center justify-center hover:bg-main transition-colors opacity-0 group-hover:opacity-100 focus:opacity-100 z-20">
              <Icon name="lucide:chevron-right" class="w-5 h-5" />
            </button>

            <!-- Carousel Indicators -->
            <div class="absolute bottom-3 left-0 w-full flex justify-center gap-2 z-10">
              <button 
                v-for="(_, index) in serviceDetails?.images" 
                :key="index"
                @click="currentImageIndex = index"
                :class="[
                  'w-2 h-2 md:w-2.5 md:h-2.5 rounded-full border border-black shadow-[1px_1px_0_0_#000] transition-colors',
                  currentImageIndex === index ? 'bg-[#dbfd00]' : 'bg-white'
                ]"
              ></button>
            </div>
          </div>
          
          <div class="p-5 md:p-6 flex flex-col gap-3">
            <h2 class="font-space font-black text-2xl md:text-3xl leading-none flex items-center gap-2">
              {{ serviceDetails?.name }}
            </h2>
            
            <BaseBadge class="bg-[#dbfd00]">
              <Icon name="lucide:clock" /> {{ serviceDetails?.duration }} Menit
            </BaseBadge>
            
            <div class="bg-secondary-background border-2 border-border p-4 rounded-base text-sm font-medium leading-relaxed mt-2 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
              {{ serviceDetails?.description }}
            </div>
          </div>
        </div>

        <div class="border-2 border-border shadow-shadow rounded-base bg-background p-5 md:p-6 flex flex-col gap-4">
          <h3 class="font-space font-black text-xl border-b-2 border-border pb-2 inline-flex relative w-fit">
            <span class="relative z-10">Pilih Item</span>
            <!-- Marker without outline -->
            <span class="absolute bottom-3 left-0 w-full h-2 bg-[#ffc900] z-0 -rotate-1 opacity-80"></span>
          </h3>
          
          <div class="flex flex-col gap-3 mt-2">
            <label 
              v-for="unit in serviceDetails?.units" 
              :key="unit.id"
              class="flex items-center justify-between border-2 border-border p-3 rounded-base transition-colors shadow-[2px_2px_0_0_#000]"
              :class="[
                unit.status === 'Available' ? 'cursor-pointer hover:bg-slate-50' : 'cursor-not-allowed opacity-50 bg-gray-100',
                selectedUnit === unit.id ? 'bg-[#dbfd00]/20 border-black' : ''
              ]"
            >
              <div class="flex items-center gap-3">
                <input 
                  type="radio" 
                  name="unitSelection"
                  :value="unit.id"
                  v-model="selectedUnit"
                  :disabled="unit.status !== 'Available'"
                  class="w-5 h-5 accent-[#dbfd00] !border-2 !border-black min-w-5 cursor-pointer disabled:cursor-not-allowed" 
                />
                <span class="font-bold text-sm">{{ unit.name }}</span>
              </div>
              <BaseBadge v-if="unit.status === 'Available'" class="!bg-green-400 text-black border-2 border-black shadow-[2px_2px_0_0_#000]">Tersedia</BaseBadge>
              <BaseBadge v-else class="!bg-red-500 text-white border-2 border-black shadow-[2px_2px_0_0_#000]">Penuh</BaseBadge>
            </label>
          </div>
        </div>
        
        <div class="border-2 border-border shadow-shadow rounded-base bg-background p-5 md:p-6 flex flex-col gap-4">
          <h3 class="font-space font-black text-xl border-b-2 border-border pb-2 inline-flex relative w-fit">
            <span class="relative z-10">Pilih Jadwal</span>
            <!-- Marker without outline -->
            <span class="absolute bottom-3 left-0 w-full h-2 bg-[#00f0ff] z-0 -rotate-1 opacity-80"></span>
          </h3>
          
          <div class="mt-2">
            <label class="block font-bold text-sm mb-2">Pilih Hari (Minggu ini)</label>
            <div class="flex gap-2 overflow-x-auto pb-2 noscrollbar">
              <button 
                v-for="(day, index) in getNext7Days()" 
                :key="index"
                @click="selectedDate = day.fullDate"
                class="min-w-[70px] flex flex-col items-center justify-center border-2 border-border rounded-base p-2 shadow-[2px_2px_0_0_#000] hover:-translate-y-0.5 transition-all text-center flex-shrink-0"
                :class="selectedDate === day.fullDate ? 'bg-[#dbfd00] border-black shadow-none translate-y-0.5' : 'bg-white hover:bg-slate-50'"
              >
                <span class="text-xs font-bold opacity-70">{{ day.dayName }}</span>
                <span class="text-lg font-space font-black leading-tight">{{ day.dateNum }}</span>
                <span class="text-[10px] font-bold">{{ day.monthName }}</span>
              </button>
            </div>
          </div>
          
          <div class="mt-2">
            <label class="block font-bold text-sm mb-2">Pilih Jam</label>
            <div class="grid grid-cols-2 lg:grid-cols-3 gap-2 md:gap-3">
              <button 
                v-for="(timeRange, index) in getTimeSlotRanges()" 
                :key="index" 
                class="border-2 border-black rounded-base p-2 text-sm font-bold shadow-[2px_2px_0_0_#000] transition-all text-center"
                :class="selectedSlot === timeRange ? 'bg-[#dbfd00] text-black translate-y-0.5 shadow-none' : 'bg-white hover:bg-main hover:-translate-y-0.5'"
                @click="selectedSlot = timeRange"
              >
                {{ timeRange }}
              </button>
            </div>
          </div>
        </div>

      </div>

      <!-- Right Column: Checkout Modal / Card -->
      <div class="w-full md:w-80 lg:w-96 flex flex-col gap-4" ref="checkoutContainer">
        <div class="border-2 border-border shadow-[4px_4px_0_0_#000] rounded-base bg-background p-5 md:p-6 sticky top-6">
          <h2 class="font-space font-black text-xl md:text-2xl border-b-2 border-border pb-3 mb-4 flex items-center gap-2">
            <Icon name="lucide:shopping-cart" /> Checkout
          </h2>
          
          <div class="flex flex-col gap-4 font-base">
            <div>
              <label class="block font-bold text-sm mb-1.5 flex justify-between">
                <span>Nomor WhatsApp / HP</span> <span class="text-red-500">*</span>
              </label>
              <input type="tel" placeholder="08123456789" class="w-full border-2 border-border rounded-base p-2.5 outline-none focus:ring-2 focus:ring-black text-sm" />
            </div>

             <div>
              <label class="block font-bold text-sm mb-1.5 flex justify-between">
                <span>Nama Lengkap</span> <span class="text-red-500">*</span>
              </label>
              <input type="text" placeholder="Budi Santoso" class="w-full border-2 border-border rounded-base p-2.5 outline-none focus:ring-2 focus:ring-black text-sm" />
            </div>
            
            <div>
              <label class="block font-bold text-sm mb-1.5">Catatan Tambahan</label>
              <textarea placeholder="Pesan kopi ya mas..." rows="2" class="w-full border-2 border-border rounded-base p-2.5 outline-none focus:ring-2 focus:ring-black text-sm"></textarea>
            </div>
          </div>
          
          <!-- Summary Sheet -->
          <div class="mt-6 bg-[#dbfd00] border-2 border-border border-dashed p-4 rounded-base">
            <div class="flex justify-between items-center mb-2 text-sm font-bold">
              <span>{{ serviceDetails?.name }}</span>
              <span>Rp {{ (serviceDetails?.price || 0).toLocaleString('id-ID') }}</span>
            </div>
             <div class="flex justify-between items-center mb-2 text-sm font-bold opacity-70">
              <span>Biaya Layanan</span>
              <span>Rp 2.000</span>
            </div>
            <div class="border-t-2 border-border border-dashed pt-2 mt-2 flex justify-between items-center font-black text-lg">
              <span>Total</span>
              <span>Rp {{ ((serviceDetails?.price || 0) + 2000).toLocaleString('id-ID') }}</span>
            </div>
          </div>
          
          <BaseButton class="w-full mt-6 text-lg font-black tracking-widest uppercase h-14" @click="handlePay">
            <Icon name="lucide:credit-card" class="mr-2 w-5 h-5 text-black" />
            Bayar Sekarang
          </BaseButton>

        </div>
      </div>
    </div>
    
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const serviceId = route.params.id as string

const mockServices = [
  {
    id: 'srv-1',
    name: 'VIP Room',
    description: 'Ruangan private kedap suara. PC dengan RTX 4090, Intel i9 Gen 14, RAM 64GB dan Monitor 360Hz. Lengkap dengan AC dedicated dan mini fridge.',
    duration: 120, // minutes
    price: 150000,
    images: [
      'https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop',
      'https://images.unsplash.com/photo-1598550476439-6847785fcea6?q=80&w=2070&auto=format&fit=crop'
    ],
    units: [
      { id: 'vip-1', name: 'VIP Room 01 (Lantai 1)', status: 'Available' },
      { id: 'vip-2', name: 'VIP Room 02 (Lantai 2)', status: 'Booked' }
    ]
  },
  {
    id: 'srv-2',
    name: 'Regular PC',
    description: 'PC Gaming standard mumpuni. RTX 3060, i5 Gen 12, RAM 16GB. Cocok untuk main Valorant dan Dota 2.',
    duration: 60, // minutes
    price: 15000,
    images: [
      'https://images.unsplash.com/photo-1593640408182-31c70c8268f5?q=80&w=2042&auto=format&fit=crop',
      'https://images.unsplash.com/photo-1542831371-29b0f74f9713?q=80&w=2070&auto=format&fit=crop'
    ],
    units: [
      { id: 'pc-01', name: 'PC-01 (Non-Smoking)', status: 'Available' },
      { id: 'pc-02', name: 'PC-02 (Non-Smoking)', status: 'Available' },
      { id: 'pc-03', name: 'PC-03 (Smoking Area)', status: 'Available' }
    ]
  },
  {
    id: 'srv-3',
    name: 'Console Lounge',
    description: 'Area santai dengan SOFA empuk, PS5, dan TV 65 Inch 4K. Maksimal 4 orang.',
    duration: 120, // minutes
    price: 100000,
    images: [
      'https://images.unsplash.com/photo-1606144042614-b2417e99c4e3?q=80&w=2070&auto=format&fit=crop'
    ],
    units: [
      { id: 'csl-1', name: 'Lounge Biru', status: 'Available' },
      { id: 'csl-2', name: 'Lounge Merah', status: 'Available' }
    ]
  },
  {
    id: 'srv-4',
    name: 'Streaming Studio',
    description: 'Studio kedap suara lengkap dengan Lighting, Camera Mirrorless, Green Screen, dan Dual PC Setup.',
    duration: 180, // minutes
    price: 350000,
    images: [
      'https://images.unsplash.com/photo-1598550476439-6847785fcea6?q=80&w=2070&auto=format&fit=crop'
    ],
    units: [
      { id: 'str-1', name: 'Studio A (Razer Edition)', status: 'Available' }
    ]
  }
]

const serviceDetails = mockServices.find(s => s.id === serviceId) || mockServices[0]

// Carousel Logic
const currentImageIndex = ref(0)
const nextImage = () => {
  if (currentImageIndex.value < serviceDetails.images.length - 1) {
    currentImageIndex.value++
  } else {
    currentImageIndex.value = 0
  }
}
const prevImage = () => {
  if (currentImageIndex.value > 0) {
    currentImageIndex.value--
  } else {
    currentImageIndex.value = serviceDetails.images.length - 1
  }
}

// Selection Logic
const selectedUnit = ref(serviceDetails.units.find(u => u.status === 'Available')?.id || '')

// Date Selection Logic (Next 7 days)
const getNext7Days = () => {
  const days = []
  const today = new Date()
  
  const dayNames = ['Min', 'Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab']
  const monthNames = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Ags', 'Sep', 'Okt', 'Nov', 'Des']
  
  for (let i = 0; i < 7; i++) {
    const nextDate = new Date(today)
    nextDate.setDate(today.getDate() + i)
    
    days.push({
      fullDate: nextDate.toISOString().split('T')[0],
      dayName: i === 0 ? 'Hari Ini' : dayNames[nextDate.getDay()],
      dateNum: nextDate.getDate(),
      monthName: monthNames[nextDate.getMonth()]
    })
  }
  return days
}

const next7Days = getNext7Days()
const selectedDate = ref(next7Days[0].fullDate)
const selectedSlot = ref('')

// Compute time ranges based on the starting hours and service duration.
// Example: If start time is 09:00 and duration is 120, range becomes "09:00 - 11:00"
const mockTimes = ['09:00', '11:00', '13:00', '15:00', '17:00', '19:00']

const addMinutesToTimeStr = (timeStr: string, minutesToAdd: number) => {
  const [hours, mins] = timeStr.split(':').map(Number)
  const dateObj = new Date(2000, 0, 1, hours, mins)
  dateObj.setMinutes(dateObj.getMinutes() + minutesToAdd)
  const endHours = String(dateObj.getHours()).padStart(2, '0')
  const endMins = String(dateObj.getMinutes()).padStart(2, '0')
  return `${endHours}:${endMins}`
}

const getTimeSlotRanges = () => {
  return mockTimes.map(startTime => {
    const endStr = addMinutesToTimeStr(startTime, serviceDetails.duration)
    return `${startTime} - ${endStr}`
  })
}

const goBack = () => {
  router.push('/')
}

const handlePay = () => {
  // Simulate payment redirect to proof page
  router.push(`/proof?id=${serviceId}&success=true`)
}
</script>
