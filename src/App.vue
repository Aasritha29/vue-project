<script setup>
  import Welcome from './components/pages/Welcome.vue'
  import Layout from './components/layouts/Layout.vue'
  import Dashboard from './components/pages/Dashboard.vue'
  import WorkOut from './components/pages/WorkOut.vue'
import { ref , computed, onMounted} from 'vue';
import { workoutProgram } from './utils';


const defaultData = {};
for (let workoutIdx in workoutProgram) {
  //create a for loop where we iterate over evry workout
  defaultData[workoutIdx] = {}; //initialize the workout data obj
  const workoutData = workoutProgram[workoutIdx]
  //nested loop to loop over every exercise within a workout,
  // and initialize it's input value to an empty string
  for (let e of workoutData.workout) {
    defaultData[workoutIdx][e.name] = '';

  }
  
}
console.log(defaultData);

const selectedDisplay = ref(1);
const data = ref(defaultData); //{1.....30,{exercise_name:'',....}}  ...for each exercise we have exercise name
const selectedWorkout = ref(-1);

const isWorkoutComplete = computed(() => {
  const currWorkout = data.value?.[selectedWorkout.value]
  if (!currWorkout) {
    return false;
  }

  const isCompleteCheck = Object.values(currWorkout).every(ex => !!ex);
  console.log("IsComplete: ", isCompleteCheck);
  return isCompleteCheck;
})

const firstIncompleteWorkoutIndex = computed(() => {
  const allWorkouts = data.value;
  if (!allWorkouts) return -1;

  //loop ovet every key-value pair and check workout is completed or not
  for (const [index, workout] of Object.entries(allWorkouts)){
    const isComplete = Object.values(workout).every(ex => !!ex);
    if (!isComplete) return parseInt(index);
  }
  return -1; //all are complete
})

function handleChangeDisplay(idx) {
  selectedDisplay.value = idx;
}

function handleSelectWorkout(idx) {
  selectedDisplay.value = 3;
  selectedWorkout.value = idx;
}

function handleSaveWorkout() {
  //save the currentdata snapchat to local storage 
  //so that we can retrieve it next time
  localStorage.setItem('workouts', JSON.stringify(data.value))

  // show the dashboard
  selectedDisplay.value = 2;

  //deselect a workout
  selectedWorkout.value = -1;
}

function handleResetPlan() {
  selectedDisplay.value = 2;
  selectedWorkout.value = -1;
  data.value = defaultData;
  localStorage.removeItem('workouts');
}

onMounted(() => {
  if (!localStorage) return;
  if (localStorage.getItem('workouts')) {
    //only enter into the if block if we find some data saved 
    //to the key workouts in localstorage database
    const savedData = JSON.parse(localStorage.getItem('workouts'));
    data.value = savedData;
    selectedDisplay.value = 2 //if they have data then we don't want them landing in welcome
    //screen every time they enter the app
  }
  console.log("page has mounted")
})
</script>

<template>
  <Layout>
    <!-- welcome is the children property -->
   <!-- page 1 -->
    <Welcome :handleResetPlan="handleResetPlan" :handleChangeDisplay="handleChangeDisplay" v-if="selectedDisplay == 1"/>
    <!-- page 2 -->
  <Dashboard :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex" :handleSelectWorkout="handleSelectWorkout" v-if="selectedDisplay == 2"/>
  <!-- page 3 -->
   <WorkOut :handleSaveWorkout="handleSaveWorkout" :isWorkoutComplete="isWorkoutComplete" :data="data" :selectedWorkout="selectedWorkout"   v-if="workoutProgram?.[selectedWorkout]"/>
  </Layout>
  </template>

<style scoped>

</style>
