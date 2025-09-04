<template>
  <div >
    {{ foo }}
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';



  defineProps<{
    foo: string;
    //Prop "kebab-case-property" is not in camelCase.eslintvue/prop-name-casing
    "kebab-case-property": string;
  }>()

  //Duplicate key 'foo'. May cause name collision in script or template tag.eslintvue/no-dupe-keys
  const foo = computed(() => {
    return "hello";
  });
</script>
