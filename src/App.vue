<template>
  <h1>{{ message }}</h1>
  <hr />
  <h1>{{ number }}</h1>
  <hr />
  <h1>doubleNum(50): {{ doublenum(50) }}</h1>
  <hr />
  <h1>number * 2 = {{ doublenum(number) }}</h1>
  <hr />
  <h1>{{ number > 150 ? 'Number is greater than 150' : 'Number is less than 150' }}</h1>
  <hr />
  <h1 v-text="number"></h1>
  <hr />
  <h1>harry: {{ harry }}</h1>
  <h1>harry.name: {{ harry.name }}</h1>
  <hr />
  <h1>hogwartsWizards: {{ hogwartsWizards }}</h1>
  <h1>hogwartsWizards[0]: {{ hogwartsWizards[0] }}</h1>
  <hr />
  <h1>{{ rawHTML }}</h1>
  <h1 v-text="rawHTML"></h1>
  <h1 v-html="rawHTML"></h1>

</template>

<script setup>
 let message = 'Hello, Vue!';
 let number = 50;

 function doublenum(num) {
   return num * 2;
 }
 

 let harry = {
  id: 1001,
  name: 'Harry Potter',
  house: 'Gryffindor',
  age: 17, 
  wand: {
    core: 'Phoenix feather',
    wood: 'Holly'
  }
}
const hogwartsWizards = [
  {
    id: 1001,
    name: 'Harry Potter',
    house: 'Gryffindor',
    age: 17,
    wand: {
      core: 'Phoenix feather',
      wood: 'Holly'
    }
  },
  {
    id: 1002,
    name: 'Hermione Granger',
    house: 'Gryffindor',
    age: 17,
    wand: {
      core: 'Dragon heartstring',
      wood: 'Vine'
    }
  },
  {
    id: 1003,
    name: 'Ron Weasley',
    house: 'Gryffindor',
    age: 17,
    wand: {
      core: 'Unicorn hair',
      wood: 'Willow'
    }
  },
  {
    id: 1004,
    name: 'Draco Malfoy',
    house: 'Slytherin',
    age: 17,
    wand: {
      core: 'Dragon heartstring',
      wood: 'Hawthorn'
    }
  }
]

let rawHTML = `<span style="color: red;">This should be red.</span>`  
</script>

<style lang="scss" scoped>

</style>