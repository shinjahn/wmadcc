<template>
  <div class="centerbackground-image">
    <div class="centertext-overlay">
      <h2>Assisting Seniors with Physical and/or Mental Difficulties</h2>
      <div class="centertext-overlay-sub">
        <h3>We Provide Comfortable and Peaceful Environment</h3>
        <li>Caring Staff</li>
        <br/>
        <li>Social Interaction</li>
        <br/>
        <li>Nursing</li>
        <br/>
        <li>Nutritious Meals</li>
        <br/>
        <li>Recreation and Activities</li>
        <br/>
        <li>Social Services</li>
        <br/>
        <li>Transportation</li>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeBody'
}

</script>

<style scoped>
.centerbackground-image {
  background-image: url('../assets/CenterHand.jpg');
  background-size: cover; 
  background-position: center; 
  min-height: 650px; 
  display: flex;
  margin-bottom: 30px;
  margin-top: 20px;
  justify-content: center;
}
   
.centertext-overlay {
  text-align: left;
  color: blue;
  font-size: 22px;
  line-height: 30px;
  text-align: center;
  margin-top: 20px;
  margin-bottom: 10px;
}
 
.centertext-overlay-sub {
  text-align: left;
  color: blue;
  font-size: 20px;
  line-height: 20px;
  justify-content: left;
  margin-top: 70px;
  margin-left: 10px; 
}
</style>