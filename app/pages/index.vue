<template>
  <div class="flex flex-col gap-8 w-full max-w-5xl mx-auto">
    
    <!-- Tenant Profile Header (Centered Style) -->
    <section class="border-border border-2 bg-secondary-background shadow-shadow rounded-base overflow-hidden relative">
      <!-- Banner Image -->
      <div class="h-32 md:h-48 bg-main relative">
        <img src="https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop" class="w-full h-full object-cover opacity-90" alt="Banner" />
        <div class="absolute inset-0 border-b-2 border-border z-10 pointer-events-none"></div>
      </div>
      
      <!-- Profile Content -->
      <div class="px-5 md:px-8 pb-8 relative flex flex-col items-center">
        <!-- Centered Overlapping Profile Picture -->
        <div class="-mt-12 md:-mt-16 w-20 h-20 md:w-28 md:h-28 rounded-full border-border border-2 overflow-hidden bg-main flex items-center justify-center z-20 mb-3 relative">
          <Icon name="lucide:gamepad-2" class="w-10 h-10 md:w-14 md:h-14 text-main-foreground" />
        </div>
        
        <!-- Info (Name Centered) -->
        <h1 class="text-2xl md:text-3xl font-black font-space tracking-tight flex items-center justify-center gap-1 text-center">
          Sentinel Gaming 
          <Icon name="lucide:badge-check" class="w-5 h-5 md:w-6 md:h-6 text-blue-500 fill-white" />
        </h1>

        <!-- Tagline -->
        <p class="text-sm font-base opacity-80 text-center max-w-lg mt-1 mb-3">
          Warnet premium No. 1 di Jakarta Selatan. Rasakan pengalaman gaming terbaik dengan PC RTX 4090.
        </p>

        <!-- Centered Socials with Yellow Backgrounds -->
        <div class="flex flex-wrap gap-2 md:gap-3 mt-1 z-10 justify-center">
          <a href="#" class="w-8 h-8 rounded-full border-2 border-border bg-[#dbfd00] flex items-center justify-center hover:-translate-y-1 transition-transform shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
            <Icon name="lucide:instagram" class="w-4 h-4 text-black" />
          </a>
          <a href="#" class="w-8 h-8 rounded-full border-2 border-border bg-[#dbfd00] flex items-center justify-center hover:-translate-y-1 transition-transform shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
            <Icon name="tabler:brand-whatsapp" class="w-4 h-4 text-black" />
          </a>
          <a href="#" class="w-8 h-8 rounded-full border-2 border-border bg-[#dbfd00] flex items-center justify-center hover:-translate-y-1 transition-transform shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
            <Icon name="tabler:brand-tiktok" class="w-4 h-4 text-black" />
          </a>
          <a href="#" class="w-8 h-8 rounded-full border-2 border-border bg-[#dbfd00] flex items-center justify-center hover:-translate-y-1 transition-transform shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
            <Icon name="lucide:youtube" class="w-4 h-4 text-black" />
          </a>
        </div>
      </div>
    </section>

    <!-- Services Catalog Grid -->
    <section class="flex flex-col gap-4">
      <div class="flex items-center justify-between pb-2">
        <h2 class="text-xl md:text-2xl font-space font-bold relative inline-block">
          <span class="relative z-10">Katalog Layanan</span>
          <!-- Yellow marker accent without outline -->
          <span class="absolute bottom-1 left-0 w-full h-3 bg-[#dbfd00] z-0 -rotate-1 hidden md:block"></span>
          <span class="absolute bottom-0 left-0 w-full h-2 bg-[#dbfd00] z-0 -rotate-1 md:hidden"></span>
        </h2>
      </div>

      <!-- Max 2 columns as requested -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 md:gap-5 mt-2">
        <BaseCard 
          v-for="(service, index) in mockServices" 
          :key="service.id"
          :thumbnail="service.image"
          hoverEffect
          class="h-full"
          :to="`/book/${service.id}`"
        >
          <template #default>
            <div class="-my-2 flex flex-row items-center justify-between w-full gap-2">
              <h3 class="font-space font-black text-lg leading-tight flex-1">{{ service.name }}</h3>
              
              <!-- Badges playing with accent colors based on index to distribute visually -->
              <BaseBadge 
                :class="[
                  index % 3 === 0 ? 'bg-[#dbfd00]' : '',
                  index % 3 === 1 ? 'bg-[#ffc900]' : '',
                  index % 3 === 2 ? 'bg-[#00f0ff]' : '',
                  'whitespace-nowrap flex-shrink-0'
                ]"
              >
                <Icon name="lucide:clock" class="mr-1 w-3 h-3 md:w-4 md:h-4" /> {{ service.duration }} Menit
              </BaseBadge>
            </div>
          </template>

          <template #cta>
            <div class="w-full flex justify-between items-center text-xs md:text-sm uppercase tracking-wider">
              <span>PESAN</span>
              <span>RP {{ service.price.toLocaleString('id-ID') }}</span>
            </div>
          </template>
        </BaseCard>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
// Mock data for services to satisfy the frontend-first approach
const mockServices = [
  {
    id: 'srv-1',
    name: 'VIP Room',
    description: 'Ruangan private kedap suara. PC dengan RTX 4090, Intel i9 Gen 14, RAM 64GB dan Monitor 360Hz.',
    duration: 120,
    price: 150000,
    image: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop'
  },
  {
    id: 'srv-2',
    name: 'Regular PC',
    description: 'PC Gaming standard mumpuni. RTX 3060, i5 Gen 12, RAM 16GB. Cocok untuk main Valorant dan Dota 2.',
    duration: 60,
    price: 15000,
    image: 'https://images.unsplash.com/photo-1593640408182-31c70c8268f5?q=80&w=2042&auto=format&fit=crop'
  },
  {
    id: 'srv-3',
    name: 'Console Lounge',
    description: 'Area santai dengan SOFA empuk, PS5, dan TV 65 Inch 4K. Maksimal 4 orang.',
    duration: 120,
    price: 100000,
    image: 'https://images.unsplash.com/photo-1606144042614-b2417e99c4e3?q=80&w=2070&auto=format&fit=crop'
  },
  {
    id: 'srv-4',
    name: 'Streaming Studio',
    description: 'Studio kedap suara lengkap dengan Lighting, Camera Mirrorless, Green Screen, dan Dual PC Setup.',
    duration: 180,
    price: 350000,
    image: 'https://images.unsplash.com/photo-1598550476439-6847785fcea6?q=80&w=2070&auto=format&fit=crop'
  }
]
</script>
