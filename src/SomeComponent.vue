<template>
  <div >
    {{ foo }}
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';



  defineProps<{
    foo: string;
    "kebab-case-property": string;
  }>()

  const foo = computed(() => {
    return "hello";
  });
</script>
