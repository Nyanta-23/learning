<script>
import { ref } from "vue";

export default {
  setup() {
    const count = ref(0);

    function increment() {
      count.value++;
      console.log(count.value);
    }

    console.log(count);

    return {
      count,
      increment,
    };
  },
};

// console.log(count);
</script>


<template>
  <section>
    <h1>Reactivity</h1>
  </section>  
</template>