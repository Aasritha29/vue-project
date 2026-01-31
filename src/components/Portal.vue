<script setup>
const {hello,handleCloseModal} = defineProps({
    hello: String,
    handleCloseModal:Function
})
console.log("hello...handleclosemodal....",hello,handleCloseModal);
</script>
<!-- teleport exists outside of the dom hierachy...
 in index.html file we have added portal
 tag below the app tag so in browes the contents in template
 appears below (after app div complests)-->
<template>
    <Teleport to="#portal">
        <div class="portal-container">
            <div role="button" tabIndex="0" @click="handleCloseModal" class="portal-underlay">

            </div>
            <div class="portal-content">
                <!-- here slot renders data from workout.vue portal tag -->
                <slot/>
            </div>
        </div>
    </Teleport>
</template>

<style scoped>
  .portal-container{
    position:fixed;
    top:0;
    left:0px;
    /* height and weight disables background clicks */
    width:100vw;
    height:100vh;
    z-index:1001;
  }

  .portal-underlay{
    position:absolute;
    inset: 0px;    /* set top, right, bottom, left to zero */
    background: var(--background-primary);
    /* background:green; */
    opacity:0.7;
    z-index:999;
    border:none;
    padding:none;
  }

  .portal-content{
     position:absolute;
     z-index:1000;
     top:50%;
     left:50%;
     transform:translate(-50%,-50%);
     width:600px;
     max-width:90vw;
     max-height:80vh;
     display:grid;
     place-items:center;
     background:var(--background-primary);
     /* background:green; */
     border-radius:var(--border-radius-small);
     padding:1rem;
     border:1px solid var(--background-muted)

  }
</style>