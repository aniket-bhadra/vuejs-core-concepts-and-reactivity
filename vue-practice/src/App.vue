<!-- <script> 
options api------------------------ no setup prop in script tag
export default {
  data() {
    return {
      name: "jon doe",
      isPresent: true,
      status: "pending",
      tasks: ["Reading", "Coding", "Cooking"],
      link: "https://google.com",
    };
  },
  methods: {
    toggleStatus() {
      if (this.status === "active") {
        this.status = "pending";
      } else if (this.status === "pending") {
        this.status = "inactive";
      } else {
        this.status = "active";
      }
    },
  },
};
</script> -->

<!-- <script>          
composition api long form------------- no setup prop in script tag
import { ref } from "vue";
export default {
  setup() {
    const name = ref("jon doe");
    const isPresent = ref(true);
    const status = ref("pending");
    const tasks = ref(["Reading", "Coding", "Cooking"]);
    const link = "https://google.com";

    const toggleStatus = () => {
      if (status.value === "active") {
        status.value = "pending";
      } else if (status.value === "pending") {
        status.value = "inactive";
      } else {
        status.value = "active";
      }
    };

    return {
      name,
      status,
      tasks,
      link,
      toggleStatus,
      isPresent,
    };
  },
};
</script> -->

<script setup>
import { ref, onMounted } from "vue";

const name = ref("jon doe");
const isPresent = ref(true);
const status = ref("pending");
const tasks = ref(["Reading", "Coding", "Cooking"]);
const link = "https://google.com";
const newTask = ref("");

const toggleStatus = () => {
  if (status.value === "active") {
    status.value = "pending";
  } else if (status.value === "pending") {
    status.value = "inactive";
  } else {
    status.value = "active";
  }
};

const submitHandler = () => {
  if (newTask.value.trim() !== "") {
    tasks.value.push(newTask.value);
    newTask.value = "";
  }
};
const deleteTask = (deleteTaskIndex) => {
  tasks.value = tasks.value.filter((task, index) => index !== deleteTaskIndex);
};
// Lifecycle methods - Functions that get called at different phases of the component's lifecycle, like:
// onMounted: Runs when the component is inserted into the DOM.
// onUpdated: Runs after the component updates .
onMounted(async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    tasks.value = data.slice(0, 7).map((data) => data.title);
  } catch (error) {
    console.log("Error fetching data");
  }
});
</script>

<template>
  <!-- Whether we use Options API, Composition API long form, or Composition API short form, this section remains the same.
       The difference is in how we make the data and methods available to the template.
       Once available, we use them the same way in the template. -->
  <h1>{{ name }}</h1>
  <p v-if="isPresent">User is Present</p>
  <p v-if="status === 'active'">User is Active</p>
  <p v-else-if="status === 'pending'">User is Pending</p>
  <p v-else>User is Inactive</p>
  <h3>Tasks:</h3>
  <ul>
    <li v-for="(task, index) in tasks" :key="task">
      <span>
        {{ task }}
      </span>
      <button @click="deleteTask(index)">Delete</button>
    </li>
  </ul>

  <!-- v-model binds the input field value to the newTask variable, keeping them in sync -->
  <form @submit.prevent="submitHandler">
    <label for="newTask">Add Task</label>
    <input type="text" id="newTask" v-model="newTask" />
    <button type="submit">Submit</button>
  </form>

  <!-- Here, link is a variable, so the URL will be whatever is stored inside it -->
  <a :href="link">Goes to Google</a>
  <br />

  <!-- Here, href is a static string "link", so the URL will be literally "/link" -->
  <a href="link">Goes to Google</a>
  <br />

  <!-- <button v-on:click="toggleStatus">Toggle Status</button> -->
  <!-- or -->
  <button @click="toggleStatus">Toggle Status</button>
</template>

<style scoped></style>
