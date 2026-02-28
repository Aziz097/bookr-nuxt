<template>
  <div class="min-h-screen flex flex-col font-inter selection:bg-pink-300 selection:text-black">
    <!-- Main Content without any global navbar -->
    <main class="flex-grow w-full max-w-6xl mx-auto px-4 md:px-8 py-6 md:py-12 relative">
      <slot />
    </main>

    <!-- Simplified Footer -->
    <footer class="bg-main border-t-2 border-border px-4 py-8 mt-auto flex flex-col items-center justify-center text-center gap-3 text-main-foreground font-base">
      <div class="flex items-center gap-1.5 mb-1 cursor-pointer">
        <div class="w-6 h-6 bg-white border-2 border-border rounded-base flex items-center justify-center shadow-shadow transform -rotate-3 hover:rotate-0 transition-transform">
          <Icon name="lucide:book-open" class="text-black font-bold w-3 h-3" />
        </div>
        <span class="font-space font-black text-sm tracking-tighter">Bookr</span>
      </div>

      <div class="flex flex-wrap justify-center items-center gap-x-2 gap-y-1 text-[11px] font-bold opacity-80 mt-1">
        <a href="#" class="hover:underline">Cookie Preferences</a>
        <span>&bull;</span>
        <a href="#" class="hover:underline">Report</a>
        <span>&bull;</span>
        <a href="#" class="hover:underline">Privacy</a>
        <span>&bull;</span>
        <a href="#" class="hover:underline">Explore</a>
      </div>
      
      <p class="font-bold text-[10px] opacity-70 mt-1">
        &copy; {{ new Date().getFullYear() }} All rights reserved.
      </p>
    </footer>
  </div>
</template>

<script setup lang="ts">
</script>
