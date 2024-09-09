<script setup>
import { defineProps } from "vue";

function testing() {
  console.log("inside template");
}

function scriptChecking() {
  console.log("inside Script!!");
}
scriptChecking();
const props = defineProps({
  indicator: Boolean,
});

function indication() {
  return props.indicator ? "har" : "jas";
}
</script>

<template>
  <h1>this is child compoenent</h1>
  <p>{{ indication() }}</p>
  <div>
    {{ testing() }}
  </div>
</template>
