<template>
  <ValueHeader />
  <ValueBody />
  <ValueFooter />
</template>
  
<script>
  import ValueHeader from '../molecules/ValueHeader.vue'
  import ValueBody from '../molecules/ValueBody.vue'
  import ValueFooter from '../molecules/ValueFooter.vue'

  export default {
    name: 'ValueView',
    components: {
      ValueHeader,
      ValueBody,
      ValueFooter
    }
  }
</script> 