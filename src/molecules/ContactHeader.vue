<template>
    <div class="contact-header">
      <h3>The Washington-McLaughlin</h3>
      <div class="contact-header-redline">
        <h3>Adult Medical Day Care Center</h3>
      </div>
      <h3>6501 Poplar Avenue</h3>
      <h3>Tacoma Park, Maryland</h3>
      <h3>(301) 892-2717</h3>
    </div>
  </template>
  
  <script>
  export default {
    name: 'ContactHeader'
  }
  </script>
  
  <style scoped>
  
  .contact-header {
    justify-content: center;
    color: blue;
    width: 400px;
    font-size: 23px;
    line-height: 10px;
    height: 200px;
    margin-left: 300px;
    margin-top: 45px;
  }

  .contact-header-redline {
    justify-content: center;
    color: red;
  }
  </style>