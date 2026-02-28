<template>
  <div class="flex flex-col gap-1 w-full max-w-md">
    <label v-if="label" class="font-bold text-sm" :for="id">{{ label }}</label>
    <input
      :id="id"
      v-model="modelValue"
      :type="type"
      :placeholder="placeholder"
      :class="[
        'w-full border-black border-4 p-3 transition-shadow duration-150',
        'focus:outline-none focus:shadow-neo-md active:shadow-neo-sm',
        {
          // Focus background colors based on Neo-brutalism UI library
          'focus:bg-primary': focusColor === 'primary',
          'focus:bg-violet-200': focusColor === 'violet',
          'focus:bg-pink-200': focusColor === 'pink',
          'focus:bg-red-200': focusColor === 'red',
          'focus:bg-orange-200': focusColor === 'orange',
          'focus:bg-yellow-200': focusColor === 'yellow',
          'focus:bg-lime-200': focusColor === 'lime',
          'focus:bg-cyan-200': focusColor === 'cyan',
          
          // Focus text placeholder color
          'focus:placeholder:text-slate-600': true,
          
          // Rounded corners
          'rounded-none': rounded === 'none',
          'rounded-md': rounded === 'md',
          'rounded-full': rounded === 'full',
          
          // Error state
          'border-red-500 focus:bg-red-100': error,
        },
        inputClass
      ]"
      @blur="$emit('blur', $event)"
      @focus="$emit('focus', $event)"
    />
    <p v-if="error" class="text-xs text-red-500 font-medium">{{ error }}</p>
  </div>
</template>

<script setup lang="ts">
interface Props {
  id?: string;
  label?: string;
  type?: string;
  placeholder?: string;
  focusColor?: 'primary' | 'violet' | 'pink' | 'red' | 'orange' | 'yellow' | 'lime' | 'cyan';
  rounded?: 'none' | 'md' | 'full';
  error?: string;
  inputClass?: string;
}

const modelValue = defineModel<string>({ default: '' })

withDefaults(defineProps<Props>(), {
  type: 'text',
  focusColor: 'primary',
  rounded: 'md',
  inputClass: ''
})

defineEmits(['blur', 'focus'])
</script>
