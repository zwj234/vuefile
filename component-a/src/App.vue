<template>
  <div>
     <input v-model="message">
    <ComponentA />
  </div>
</template>
<script>//数据隔代传递
import ComponentA from './components/ComponentA.vue';
import { computed } from 'vue';

export default {
  provide() {
    return {
      message: computed(() => this.message)
    }
  },
  data() {
    return {
      message: 'hello world'
    }
  },
components: {
    ComponentA
}
}
</script>