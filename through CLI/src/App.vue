<script setup>
import { ref, onMounted } from "vue";

const name = ref("Jane Doe");
const status = ref(false);
let online = ref("not available");
const tasks = ref(["writting", "reading", "speaking", "explaining"]);
const link = ref("https://youtube.com");
const newTask = ref("");

const toggleOnline = () => {
  if (online.value === "yes") {
    online.value = "not available";
  } else if (online.value === "not available") {
    online.value = "no";
  } else {
    online.value = "yes";
  }
};

const addTask = () => {
  if (newTask.value.trim() !== "") {
    tasks.value.push(newTask.value);
    newTask.value = "";
  }
};

const deleteTask = (index) => {
  tasks.value.splice(index, 1);
};

onMounted(async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    tasks.value = data.map((task) => task.title);
  } catch (error) {
    console.log(`error: ${error}`);
  }
});
</script>

<template>
  <h1>{{ name }}</h1>
  <p v-if="status">user is active</p>
  <p v-else>user is inactive</p>

  <!-- for string checking -->
  <p v-if="online === 'yes'">user online</p>
  <p v-else-if="online === 'not available'">user pending</p>
  <p v-else>user offline</p>

  <form @submit.prevent="addTask">
    <label for="newTask">Add Task</label>
    <input type="text" id="newTask" name="newTask" v-model="newTask" />
    <button type="submit">Add</button>
  </form>

  <!-- iterate over array items -->
  <h3>Tasks:</h3>
  <ul>
    <!-- works similar like for in loop -->
    <li v-for="(task, index) in tasks" :key="task">
      <span>
        {{ task }}
      </span>
      <button @click="deleteTask(index)">X</button>
    </li>
  </ul>

  <!-- bind piece of data to an attribute -->
  <!-- <a v-bind:href="link">click for google</a> -->
  <!-- or -->
  <a :href="link">click for google</a>
  <!-- works same, so when we put :, then we are basically saying this href is dynamic,as varible, like here if we put :alt then whatever we put inside string that is act as varible but if put only alt, then whatever we put as string, that will accepted only as value -->
  <!-- <img src="" alt="link"> -->
  <br />
  <br />
  <!-- <button v-on:click="toggleOnline">Change status</button> -->
  <!-- or -->
  <button @click="toggleOnline">Change online</button>
</template>
