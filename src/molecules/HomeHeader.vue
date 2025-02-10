<template>
  <div class="headerbackground-image">
  </div>
</template>

<script>
export default {
  name: 'HomeHeader'
}
</script>

<style scoped>
.headerbackground-image {
  background-image: url('../assets/logo-WMADCC_FNL.jpg');
  background-size: cover; 
  background-position: center;
  max-width: 50%;
  max-height: 50%; 
  min-height: 200px; 
  display: flex;
  align-items: center;
  padding: 10px;
  justify-content: center;
  margin-bottom: 10px;
  margin-left: 250px;
}

</style>