<template>
  <button
    :class="[
      'inline-flex items-center justify-center whitespace-nowrap rounded-base text-sm font-base ring-offset-white transition-all gap-2 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-black focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
      {
        'text-main-foreground bg-main border-2 border-border shadow-shadow hover:translate-x-boxShadowX hover:translate-y-boxShadowY hover:shadow-none': variant === 'default',
        'text-main-foreground bg-main border-2 border-border': variant === 'noShadow',
        'bg-secondary-background text-foreground border-2 border-border shadow-shadow hover:translate-x-boxShadowX hover:translate-y-boxShadowY hover:shadow-none': variant === 'neutral',
        'text-main-foreground bg-main border-2 border-border hover:translate-x-reverseBoxShadowX hover:translate-y-reverseBoxShadowY hover:shadow-shadow': variant === 'reverse',
        
        'h-10 px-4 py-2': size === 'default',
        'h-9 px-3': size === 'sm',
        'h-11 px-8': size === 'lg',
        'size-10': size === 'icon'
      }
    ]"
    :disabled="disabled"
    @click="$emit('click', $event)"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
interface Props {
  variant?: 'default' | 'noShadow' | 'neutral' | 'reverse';
  size?: 'default' | 'sm' | 'lg' | 'icon';
  disabled?: boolean;
}

withDefaults(defineProps<Props>(), {
  variant: 'default',
  size: 'default',
  disabled: false
})

defineEmits(['click'])
</script>
