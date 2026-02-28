<template>
  <span
    :class="[
      'inline-flex items-center justify-center rounded-base border-2 border-border px-2.5 py-0.5 text-xs font-base w-fit whitespace-nowrap shrink-0 [&>svg]:size-3 gap-1 [&>svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 focus-visible:ring-[3px] overflow-hidden',
      {
        'bg-main text-main-foreground': variant === 'default',
        'bg-secondary-background text-foreground': variant === 'neutral',
      }
    ]"
  >
    <slot />
  </span>
</template>

<script setup lang="ts">
interface Props {
  variant?: 'default' | 'neutral';
}

withDefaults(defineProps<Props>(), {
  variant: 'default',
})
</script>
