<template>
    <div class="value-grid-container">  
      <div class="value-grid-text">
        <h4>Our Mission</h4>
        <p>Our mission is to provide first rate health and wellness services to members of our communities enabling them to remain healthy and active in the community.</p>
        <p>The provision includes structured and supportive environment for peope in need of supervision and care during day.</p>
      </div>
    </div>
   
    <div class="value-grid-container">  
      <div class="value-grid-text">
        <h4>Safe and Stimulating Senior Day Care Activities</h4>
        <p>WMADCC is a state of the art facility providing comprehensive adult day care services and wellness programs.</p>
        <p>Our certified senior citizen daycare program is provided in a completely safe environment, allowing for stimulating socialization through a range of activities.</p>
      </div>
    </div>
  
    <div class="value-grid-container">  
      <div class="value-grid-text">
        <h4>Providing Your Needs</h4>
        <p>We have highly trained, compassionate staff who can assist in every aspect of daily life. </p>
        <p>We assist in transportation to and from our facility, and through engaging activities seeking to truly enrich the lives of those in our care.</p>
      </div>
    </div>
     
  </template>
    
    <script>
    export default {
      name: 'ValueBody'
    }
  
    </script>
    
    
    <style scoped>
  
    .value-grid-container {
      display: grid;
      grid-template-rows: 200px;
      padding: 5px;
    }
  
    .value-grid-text {
      text-align: left;
      color: darkblue;
      font-size: 20px;
      line-height: 20px;
      justify-content: top left;
      padding: 5px;
      margin-top: 5px;
      margin-left: 50px;
      margin-right: 50px;
    }
  
    </style>