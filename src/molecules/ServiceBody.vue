    <template>
      <div class="serv-grid-container">
        <div>
          <img class="serv-grid-pics" src="../assets/AmdcPic1.jpg">
        </div>
        <div class="serv-grid-text">
          <h4>Nursing</h4>
          <p>Licensed registered nurses and nursing assistants are ALWAYS on site to ensure your health, safety and well being. They work with the family and personal physicians to develop and implement an individualized care plan.</p>
        </div>
      </div>
     
      <div class="serv-grid-container">
        <div>
          <img class="serv-grid-pics" src="../assets/Counseling.jpg">
        </div>
        <div class="serv-grid-text">
          <h4>Social Services</h4>
          <p>Certified social workers are on staff to help you navigate your way through the many intricacies of obtaining the assistance you are entitled to. We coordinate care and help families and caregivers address issues related to their family member's care.</p>
        </div>
      </div>
      
      <div class="serv-grid-container">
        <div>
          <img class="serv-grid-pics" src="../assets/Recreation.jpg">
        </div>
        <div class="serv-grid-text">
          <h4>Therapeutic Recreation</h4>
          <p>Activities that promote health and wellness include games, music programming, art activities, community outings, and other activities. Programs are designed to enhance and support to maximize cognitive and social functioning.</p>
        </div>
      </div>
        
      <div class="serv-grid-container">
        <div>
          <img class="serv-grid-pics" src="../assets/Food.jpg">
        </div>
        <div class="serv-grid-text">
          <h4>Dietary Services</h4>
          <p>We will provide a custom designed menu to suit your specific dietary health needs while maintaining cultural preferences.</p>
        </div>
      </div> 
    
      <div class="serv-grid-container">
        <div>
          <img class="serv-grid-pics" src="../assets/Transportation.jpg">
        </div>
        <div class="serv-grid-text">
          <h4>Transportation</h4>
          <p>We provide transportation services to those enrolled. Our trained and highly experienced drivers provide door to door escort services to assist for those using walker or cane. Every effort is made to meet the individual needs as to pick-up and drop-off times.</p>
        </div>
      </div> 
    
    </template>
      
      <script>
      export default {
        name: 'ServiceBody'
      }
    
      </script>
      
      
      <style scoped>
    
      .serv-grid-container {
        display: grid;
        grid-template-columns: 250px 700px;
        border: 1px solid gray;
        padding: 2px;
      }
    
      .serv-grid-pics {
        width: 160px;
        height: 160px;
        margin-left: 10px;
        margin-right: 40px;
        margin-top: 10px;
        
      }
    
      .serv-grid-text {
        text-align: left;
        color: darkblue;
        font-size: 20px;
        line-height: 20px;
        justify-content: top left;
        padding: 2px;
        margin-top: 2px;
      }
    
      </style>