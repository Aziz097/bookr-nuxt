<template>
  <component 
    :is="to ? NuxtLink : 'div'"
    :to="to"
    :class="[
      'rounded-base flex flex-col shadow-shadow border-2 border-border bg-background text-foreground font-base transition-all duration-200',
      hoverEffect ? 'hover:shadow-none hover:translate-y-boxShadowY hover:translate-x-boxShadowX cursor-pointer' : '',
      wrapperClass
    ]"
  >
    <div v-if="thumbnail || $slots.thumbnail" class="w-full border-b-2 border-border relative">
      <slot name="thumbnail">
        <img v-if="thumbnail" :src="thumbnail" alt="thumbnail" class="w-full h-48 md:h-64 object-cover" />
      </slot>
    </div>
    
    <div :class="['px-6 py-6 text-left h-full flex flex-col gap-6', contentClass]">
      <div>
        <p v-if="date" class="text-sm font-base mb-1">{{ date }}</p>
        
        <h3 v-if="title || $slots.title" class="font-heading leading-none text-2xl md:text-3xl">
          <slot name="title">{{ title }}</slot>
        </h3>
        
        <p v-if="description" class="text-sm font-base mt-2 flex-grow opacity-90">
          {{ description }}
        </p>
      </div>
      
      <slot />
    </div>

    <div v-if="ctaText || $slots.cta" class="flex items-center px-6 pt-6 border-t-2 border-border mt-auto font-base pb-6 font-bold bg-main">
      <slot name="cta">{{ ctaText }}</slot>
    </div>
  </component>
</template>

<script setup lang="ts">
import { resolveComponent } from 'vue'
const NuxtLink = resolveComponent('NuxtLink')

interface Props {
  to?: string | object;
  thumbnail?: string;
  date?: string;
  title?: string;
  description?: string;
  ctaText?: string;
  hoverEffect?: boolean;
  wrapperClass?: string;
  contentClass?: string;
}

withDefaults(defineProps<Props>(), {
  hoverEffect: false,
  wrapperClass: '',
  contentClass: ''
})
</script>
