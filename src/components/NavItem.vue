<script setup lang="ts">
import { defineProps } from 'vue';

const props = defineProps<{
  label: string;
  active: boolean;
}>();

const emit = defineEmits(['click']);
</script>

<template>
  <div class="flex flex-col items-center justify-center w-12 cursor-pointer transition-transform active:scale-95" @click="emit('click')">
    <div :class="['mb-1', active ? 'text-blue-500' : 'text-gray-400']">
      <slot></slot>
    </div>
    <span :class="['text-[10px]', active ? 'text-blue-500 font-medium' : 'text-gray-500']">{{ label }}</span>
  </div>
</template>
