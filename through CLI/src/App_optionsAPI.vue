<script>
export default {
  data() {
    return {
      name: "John Doe",
      status: false,
      online: "not available",
      tasks: ["writting", "reading", "speaking", "explaining"],
      link: "https://googlsssse.com",
    };
  },
  methods: {
    toggleOnline() {
      if (this.online === "yes") {
        this.online = "not available";
      } else if (this.online === "not available") {
        this.online = "no";
      } else {
        this.online = "yes";
      }
    },
  },
};
</script>

<template>
  <h1>{{ name }}</h1>
  <p v-if="status">user is active</p>
  <p v-else>user is inactive</p>

  <!-- for string checking -->
  <p v-if="online === 'yes'">user online</p>
  <p v-else-if="online === 'not available'">user pending</p>
  <p v-else>user offline</p>

  <!-- iterate over array items -->
  <h3>Tasks:</h3>
  <ul>
    <!-- works similar like for in loop -->
    <li v-for="task in tasks" :key="task">{{ task }}</li>
  </ul>

  <!-- bind piece of data to an attribute -->
  <!-- <a v-bind:href="link">click for google</a> -->
  <a href="link">click for google</a>
  <!-- works same, so when we put :, then we are basically saying this href is dynamic,as varible, like here if we put :alt then whatever we put inside string that is act as varible but if put only alt, then whatever we put as string, that will accepted only as value -->
  <!-- <img src="" alt="link"> -->
  <br /> <br>
  <!-- <button v-on:click="toggleOnline">Change status</button> -->
  <!-- or -->
  <button @click="toggleOnline">Change online</button>
</template>
