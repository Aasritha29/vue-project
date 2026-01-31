<script setup>
import Grid from '../Grid.vue';
import { gymHealthFacts } from '../../utils';
console.log(gymHealthFacts);

const props = defineProps({
  handleSelectWorkout: Function,
  firstIncompleteWorkoutIndex: Number
})

//generate a random 
const randomNumber = Math.floor(Math.random() * gymHealthFacts.length)
const todaysFact = gymHealthFacts[randomNumber]
console.log(todaysFact)
</script>


<template>
    <section id="dashboard">
        <div class="card-tip-container">
            <h2>Welcome to Smoldier</h2>
            <div>
               <p class="tip"><strong>Daily Tip</strong><br/>{{ todaysFact }}</p> 
            </div>
            <button @click="()=> handleSelectWorkout(firstIncompleteWorkoutIndex <0? 0: firstIncompleteWorkoutIndex)">Start WorkOut &rarr;</button>
        </div>
        <!-- we use v-bind when we need too pss whole object from parent to child -->
        <Grid v-bind="props"/>
    </section>
</template>

<style scoped>
  .tip-container,
  .tip-container div,
  #dashboard{
    display:flex;
  }  

  .tip-container,
  #dashboard{
    flex-direction: column;
  }

  #dashboard{
    gap:2rem;
  }
  .tip-container{
    gap:0.5rem;
  }

  @media(min-width:640px){
    .tip-container{
      gap: 1rem;
    }
  }
</style>