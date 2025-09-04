<template>
  <div >
    {{ foo }}
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import type { SomeType } from './types';



  defineProps<SomeType>()

  const foo = computed(() => {
    return "hello";
  });
</script>
