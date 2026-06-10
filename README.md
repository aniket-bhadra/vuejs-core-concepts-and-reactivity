# My Learning Notes on Vue.js

This reflects my learning and understanding gained through studying Vue.js and building projects with it. Some details may not be fully accurate, so it’s worth verifying where needed.

## Table of Contents

1. [Introduction to Frontend Frameworks](#introduction-to-frontend-frameworks)
2. [Why Choose Vue.js?](#why-choose-vuejs)
3. [React vs Vue](#react-vs-vue)
4. [Getting Started with Vue](#getting-started-with-vue)
   - [Installation Methods](#installation-methods)
   - [CDN Setup](#cdn-setup)
   - [CLI Setup](#cli-setup)
5. [Vue.js Core Concepts](#vuejs-core-concepts)
   - [Vue Component Structure](#vue-component-structure)
   - [Reactivity Basics: Variables vs State](#reactivity-basics-variables-vs-state)
   - [Working with ref() and reactive()](#working-with-ref-and-reactive)
   - [Two-Way Binding in Vue vs React](#two-way-binding-in-vue-vs-react)
6. [Component Lifecycle](#component-lifecycle)
7. [Template Syntax](#template-syntax)
   - [Directive Placement](#directive-placement)
8. [Vue Router](#vue-router)
   - [Router Configuration](#router-configuration)
   - [RouterLink vs Anchor Tags](#routerlink-vs-anchor-tags)
   - [Not Found Route Configuration](#not-found-route-configuration)
9. [Understanding Vue's Internal Working](#understanding-vues-internal-working)
   - [Virtual DOM](#virtual-dom)
   - [Reactivity System in Simple Terms](#reactivity-system-in-simple-terms)
   - [Script Execution and Re-evaluation](#script-execution-and-re-evaluation)
   - [What Gets Re-Run When Data Changes](#what-gets-re-run-when-data-changes)
10. [Advanced Topics](#advanced-topics)
    - [Computed Properties](#computed-properties)
    - [Type Conversion in Props](#type-conversion-in-props)
    - [CSS Scoping](#css-scoping)
    - [The app.use() Method](#the-appuse-method)
11. [Example App](#example-app)
12. [Quick Recap](#quick-recap)

---

## Introduction to Frontend Frameworks

Why should you use a frontend framework?

- Makes it easy to create UIs that are dynamic and interactive
- Optimized performance with features like virtual DOM
- Allows breaking down applications into smaller reusable components
- Helps with modularity, organization, and managing codebases
- Components have their own state and properties

---

## Why Choose Vue.js?

Vue offers several advantages:

- Easy to learn
- Simplicity in syntax and concepts
- Component-based architecture
- Better performance and faster initial load time
- Active community and rich ecosystem

Vue's base runtime is very lightweight (~20KB min+gzip, and tree-shakeable so you only ship the features you use), which contributes to:

- **Faster Initial Load** – Smaller bundle size means quicker downloads
- **Better Runtime Performance** – Optimized reactivity system reduces unnecessary re-renders
- **Efficient Rendering** – Combines Virtual DOM with fine-grained reactivity for targeted updates

This makes Vue fast, especially for small to medium apps.

---

## React vs Vue

- **Vue → Simpler Setup:** Easier to start with, thanks to its built-in reactivity and smaller learning curve
- **React → Bigger Ecosystem:** Huge community, more third-party libraries, and strong corporate backing
- **Vue → Reactive & Lightweight:** Native reactivity makes state management easier without extra libraries
- **Scalability:** Both scale fine to large apps. The real difference is ecosystem, conventions, and team preference, not a hard limit

---

## Getting Started with Vue

### Installation Methods

Vue can be used with:

- **Options API** - Object-based style (`data()`, `methods`, etc.). Not Vue 2 only, it's still fully supported in Vue 3
- **Composition API** - Newer approach with more flexible code organization (`setup()` / `<script setup>`)

Ways to use Vue:

- **CDN** - Quick setup without build tools
- **CLI / build tool** - Full development environment

Both APIs can be used with either installation method.

### CDN Setup

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  </head>
  <body>
    <!-- Not accessible here because Vue is not yet mounted -->
    <h1>{{ message }}</h1>

    <div id="app">
      <!-- Only inside this div are Vue variables & methods accessible -->
      <h1>{{ message }}</h1>
      <button @click="clickMe">Click me</button>
    </div>

    <script>
      const { createApp, ref } = Vue;

      // Using Options API
      const appOptions = createApp({
        data() {
          return {
            message: "hello from Vue", // Define variables here
          };
        },
        methods: {
          clickMe() {
            this.message = "updated!!!!"; // Update the variable
            console.log("clicked");
          }, // Define methods here
        },
      });

      appOptions.mount("#app");

      // Using Composition API
      const appComposition = createApp({
        setup() {
          // Define reactive variables
          const message = ref("hello from Vue");

          // Define methods
          const clickMe = () => {
            message.value = "updated!!!!"; // Update the variable
            console.log("clicked");
          };

          return {
            message,
            clickMe,
          };
        },
      });

      // Uncomment to use Composition API instead of Options API
      // (don't mount both on the same element)
      // appComposition.mount("#app");

      // If mounted on <body>, variables & methods would be accessible anywhere.
      // Example: createApp({...}).mount("body");
    </script>
  </body>
</html>
```

### CLI Setup

To create a new Vue project:

```bash
npm create vue@latest projectName
```

For React, the equivalent command would be:

```bash
npm create vite@latest projectName -- --template react
```

- Without `-- --template react`, Vite asks you to choose a framework and variant
- With `-- --template react`, it skips selection and directly creates a React project
- Use `react-ts` for TypeScript instead of JavaScript

Both frameworks can be set up with Vite, but Vue has its own dedicated setup:

- `npm create vue@latest projectName` → Official **create-vue** scaffolding (Vite-based, asks you about Router, Pinia, TypeScript, etc.). Not to be confused with the old **Vue CLI** (webpack-based), which is deprecated
- `npm create vite@latest projectName -- --template vue` → Generic Vite setup for Vue

Both use Vite, but create-vue includes extra Vue-specific configurations like plugins and tooling.

Package.json for a Vue project typically includes:

```json
"devDependencies": {
  "@vitejs/plugin-vue": "^5.0.5",
  "vite": "^5.3.1"
}
```

- `@vitejs/plugin-vue` → Vite plugin for Vue, enables Vue.js support in Vite
- `vite` → Vite development server and build tool

---

## Vue.js Core Concepts

### Vue Component Structure

Each Vue component consists of three main sections:

```vue
<template>
  <!-- Template: Defines the structure & output -->
  <div>
    <h2>Hello from Vue.js!</h2>
    <p>This is a simple Vue component.</p>
  </div>
</template>

<script>
// Script: Handles JavaScript logic
export default {
  data() {
    return {
      message: "Hello from Vue.js!",
    };
  },
};
</script>

<style scoped>
/* Styles: Scoped CSS applies only to this component */
/* Without "scoped", styles affect all components globally */
h2 {
  color: blue;
}
</style>
```

For Composition API with the `<script setup>` syntax:

```vue
<script setup>
import { ref } from "vue";

const message = ref("Hello from Vue.js!");
</script>
```

### Reactivity Basics: Variables vs State

In Vue.js, there's an important distinction between regular variables and reactive state:

- **Regular variables**: If you define a normal variable (like `let online = "not available";`), changes to that variable won't trigger reactivity or re-rendering in the template.
- **Reactive state**: To make a variable reactive (like state in React), you need to use `ref()` or `reactive()`, which allows Vue to track changes and re-render the component when necessary.

```javascript
// These are two ALTERNATIVES (same name, so don't put both in one file,
// it would throw a redeclare error)

// Option A: Not reactive - changes won't update the UI
let status = "offline";

// Option B: Reactive - changes will update the UI
const status = ref("offline");
```

When you use `ref()`, Vue makes the value reactive through a special `.value` property:

- In script sections, you must use `status.value = "online"` to change the value
- In templates, Vue automatically unwraps top-level refs, so you can use `{{ status }}` directly

### Working with ref() and reactive()

Vue offers two main ways to create reactive state:

**ref():**

- Can hold any value type (primitives or objects)
- Access/modify with `.value` property in script
- No `.value` needed in templates (automatic unwrapping)
- Similar to React's `useState()`

```javascript
const count = ref(0);
// To update:
count.value++;
```

**reactive():**

- Works with objects, arrays, Map and Set, but **not** primitives (strings, numbers, booleans)
- No `.value` needed, modify properties directly
- Reassigning the variable (`state = {...}`) or destructuring it (`const { count } = state`) **loses reactivity**. Use `toRefs()` if you need to destructure
- Good for grouping related state together

```javascript
const state = reactive({
  count: 0,
  text: "Hello",
});
// To update:
state.count++;

// Destructuring keeps reactivity only with toRefs()
const { count } = toRefs(state);
```

Comparison with React:

- `ref()` is similar to individual state variables with `useState()`
- `reactive()` is like having an object in a single `useState()`

### Two-Way Binding in Vue vs React

**Vue.js:**

Two-way data binding is automatic with `v-model`. It handles both reading the input value and updating the bound variable.

```html
<input v-model="message" />
```

**React:**

You must manually implement two-way binding using controlled components:

```jsx
<input
  type="text"
  value={message}
  onChange={(e) => setMessage(e.target.value)}
/>
```

Vue automates two-way binding, while React requires explicit state and event handling.

---

## Component Lifecycle

Vue components have lifecycle hooks that run at specific points:

- `onMounted`: Runs after the component is inserted into the DOM
- `onUpdated`: Runs after the component updates
- `onBeforeUnmount`: Runs right before the component is removed

Example using `onMounted`:

```javascript
import { ref, onMounted } from "vue";

const tasks = ref([]);

onMounted(async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    // keep the id from the API, we need it for :key later
    tasks.value = data.slice(0, 7).map((t) => ({ id: t.id, title: t.title }));
  } catch (error) {
    console.log("Error fetching data");
  }
});
```

---

## Template Syntax

Vue uses a declarative template syntax that extends HTML with directives:

- `v-if`, `v-else-if`, `v-else`: Conditional rendering
- `v-for`: List rendering
- `v-bind` or `:`: Binding attributes
- `v-on` or `@`: Event handling
- `v-model`: Two-way binding

```html
<template>
  <h1>{{ name }}</h1>
  <p v-if="isPresent">User is Present</p>

  <p v-if="status === 'active'">User is Active</p>
  <p v-else-if="status === 'pending'">User is Pending</p>
  <p v-else>User is Inactive</p>

  <ul>
    <li v-for="task in tasks" :key="task.id">
      {{ task.title }}
      <button @click="deleteTask(task.id)">Delete</button>
    </li>
  </ul>

  <form @submit.prevent="submitHandler">
    <input type="text" v-model="newTask" />
    <button type="submit">Add Task</button>
  </form>

  <a :href="link">Dynamic Link</a>
  <a href="static-link">Static Link</a>
</template>
```

### Directive Placement

The `v-for` directive goes on the element or component that needs to be repeated:

```html
<!-- Usual / correct: v-for on the element to be repeated -->
<ul>
  <li v-for="task in tasks" :key="task.id">{{ task.title }}</li>
</ul>

<!-- Valid but usually NOT what you want: renders one <ul> per task -->
<ul v-for="task in tasks" :key="task.id">
  <li>{{ task.title }}</li>
</ul>
```

Put `v-for` on the element that should appear multiple times.

**About `:key`:**

- Always add `:key` with `v-for`
- Use a unique, stable `id`, not the item text (duplicates break it)
- Don't use the index as key when items can be deleted/reordered, it causes wrong DOM reuse

---

## Vue Router

### Router Configuration

Setting up Vue Router:

```javascript
import { createRouter, createWebHistory } from "vue-router";

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: "/",
      name: "home",
      component: HomeView,
    },
    {
      path: "/about",
      name: "about",
      component: AboutView,
    },
  ],
});

export default router;
```

Key elements:

- `createRouter()`: Sets up the router in your Vue.js app
- `createWebHistory()`: Uses browser history mode (clean URLs without `#`)
- `import.meta.env.BASE_URL`: Base URL from environment variables
- `name` property: Allows referring to routes by name instead of path

### RouterLink vs Anchor Tags

Vue provides `<RouterLink>` as a replacement for regular `<a>` tags:

```html
<!-- Regular anchor tag - causes full page reload -->
<a href="/about">About</a>

<!-- RouterLink - handles navigation without page reload -->
<RouterLink to="/about">About</RouterLink>
```

`<RouterLink>` performs client-side navigation without reloading the page, making your app faster and more responsive.

### Not Found Route Configuration

To handle 404 pages, add a catch-all route:

```javascript
{
  path: "/:pathMatch(.*)*",
  name: "not-found",
  component: NotFoundView,
}
```

This route:

- `:pathMatch` is the param name that captures the unmatched URL
- `(.*)` is a regex that matches everything
- the trailing `*` lets it match multiple segments (like `/a/b/c`) and keeps slashes un-encoded
- Catches all invalid or unknown routes for the "Not Found" page

Vue Router 4 ranks routes by specificity, not by the order you write them, so a catch-all is automatically the lowest priority. Routes like `/jobs` match first, and anything else falls back to the catch-all.

---

## Understanding Vue's Internal Working

### Virtual DOM

Vue uses a Virtual DOM similar to React to efficiently update the real DOM:

1. **Template Re-evaluation**: When reactive data changes, Vue re-evaluates the template and creates a new Virtual DOM tree
2. **Virtual DOM Diffing**: Vue compares the new Virtual DOM with the previous one to identify differences
3. **DOM Patching**: Vue efficiently updates only the parts of the real DOM that need to change

This minimizes expensive DOM operations and makes Vue applications fast.

### Reactivity System in Simple Terms

Think of Vue's reactivity system like a smart notification system for your data. In Vue 3 this is built on **Proxies**, which let Vue track when a property is read (dependency tracking) and when it's written (trigger updates).

**1. Creating Reactive Data:**

When you create a reactive variable with `ref()` or `reactive()`, Vue wraps that data so it can observe it. It's like putting a tracking device on a package.

```javascript
const count = ref(0); // Vue is now watching this value
```

**2. Tracking Usage:**

When your template or computed properties use this data, Vue takes note. It's like saying "the header needs to know when count changes" or "this calculation depends on count".

```html
<h1>Count: {{ count }}</h1>
<!-- Vue remembers that this h1 uses count -->
```

**3. Detecting Changes:**

When the data changes, the observer notices and tells Vue. It's like getting a notification when the package moves.

```javascript
count.value = 5; // The observer notices this change
```

**4. Updating Only What's Needed:**

Vue then only updates the parts of the UI that used that data. It doesn't rebuild the entire page — just the parts that care about the changed data.

This is much more efficient than checking everything on the page to see if it needs to update.

### Script Execution and Re-evaluation

Understanding how and when Vue runs your code is important:

**When the Component First Loads:**

- Your entire `<script>` section runs once
- Variables are created, functions are defined
- Template is rendered for the first time
- Lifecycle hooks like `onMounted` are called

**When Reactive Data Changes:**

- Your `<script>` section does NOT run again
- Only the template re-renders with the new data

### What Gets Re-Run When Data Changes

When a reactive value changes (like a `ref`, `reactive` object, or prop), here's what happens:

**1. The Main Script: DOES NOT run again**

- All your variable definitions, function definitions, etc. stay as they are
- This is different from React, where the whole component function runs again

**2. The Template: DOES re-evaluate (only if the changed value is used in it)**

- A component re-renders only if a reactive value **used in the template** changed
- Changing a reactive value the template never reads doesn't trigger a re-render
- Vue looks at your template again with the new data values
- Updates the virtual DOM and then the real DOM

**3. Template Functions: DO run again**

- Any function called directly from the template will run every time the template re-renders
- Keep them **pure**: no side effects (no `console.log`, no API calls, no mutating state). The `console.log` in the example below is only for demo

```html
<!-- This function runs on EVERY template re-render -->
<p>{{ formatDate(createDate) }}</p>
```

**4. Computed Properties: Only run if dependencies change**

- Computed properties are smart and only recalculate when data they use changes
- They're cached, so they're very efficient
- Also keep them side-effect free

```javascript
// Only recalculates when count.value changes
const doubleCount = computed(() => count.value * 2);
```

**Full Example:**

```vue
<script setup>
import { ref, computed } from "vue";

// This runs ONCE when component loads
const count = ref(0);
const name = ref("John");

// This function is defined once
function increment() {
  count.value++; // Changes reactive data
  console.log("Incremented!");
}

// This computed property only recalculates when count.value changes
// (console.log here is just for demo, avoid side effects in real code)
const doubleCount = computed(() => {
  console.log("Computing double count");
  return count.value * 2;
});

// This function will run whenever the template re-renders
// (console.log is just for demo, template functions should be pure)
function logMessage() {
  console.log("Template rendered");
  return "Hello";
}
</script>

<template>
  <h1>{{ name }}</h1>
  <p>Count: {{ count }}</p>
  <p>Double: {{ doubleCount }}</p>
  <p>{{ logMessage() }}</p>
  <button @click="increment">Increment</button>
</template>
```

When the "Increment" button is clicked:

1. `count.value` changes
2. Template re-evaluates
3. `logMessage()` runs (because it's called in the template)
4. `doubleCount` recalculates (because it depends on `count.value`)
5. The DOM updates only where needed

If we had changed `name.value` instead, `doubleCount` would NOT recalculate because it doesn't depend on `name`.

---

## Advanced Topics

### Computed Properties

Computed properties are functions that return a value based on reactive dependencies:

```javascript
import { ref, computed } from "vue";

const job = {
  description: "This is a long job description that would be truncated...",
};
const showFullDescription = ref(false);

// Computed property
const truncatedDescription = computed(() => {
  let description = job.description;
  if (!showFullDescription.value) {
    description = description.substring(0, 90) + "...";
  }
  return description;
});
```

Accessing computed properties:

- In template: `{{ truncatedDescription }}` (no `.value` needed)
- In script: `console.log(truncatedDescription.value)` (`.value` is required)

Computed properties are cached and only recalculate when their dependencies change, making them more efficient than methods. They should also be side-effect free (just derive and return a value).

### Type Conversion in Props

Vue does **not** auto-cast prop types. If you pass a plain string to a `Number` prop, the component receives the string `"4"` and you get a dev warning about the type mismatch. The only special case is `Boolean` props (e.g. `<Comp disabled />` becomes `true`).

```javascript
// Prop definition
props: {
  limit: Number,
}
```

```html
<!-- Passes the STRING "4" -> type warning in dev -->
<JobListing limit="4" />

<!-- Correct: v-bind passes the actual number 4 -->
<JobListing :limit="4" />
```

So always use `:` binding when you need a non-string value (numbers, booleans, arrays, objects).

### CSS Scoping

In Vue, CSS inside the `<style>` tag by default applies globally to the entire app. To limit the scope:

```vue
<style scoped>
/* Styles here only apply to this component */
h2 {
  color: blue;
}
</style>
```

The `scoped` attribute ensures styles only affect:

- The component's own template elements
- The **root element** of child components (so a parent can style the child's outer wrapper)
- It doesn't affect the inner (non-root) elements of child components, siblings, or parent components

### The app.use() Method

`app.use()` adds plugins to your Vue application:

```javascript
import { createApp } from "vue";
import App from "./App.vue";
import router from "./router";

const app = createApp(App);
app.use(router); // Add router plugin
app.mount("#app");
```

Common plugins added with `app.use()`:

- Router for navigation
- Pinia for state management (the official one now, Vuex is legacy)
- Toast notifications
- Form validation

---

## Example App

Complete example of a Vue component using Composition API with `<script setup>`:

```vue
<script setup>
import { ref, onMounted } from "vue";

const name = ref("jon doe");
const isPresent = ref(true);
const status = ref("pending");
// each task has a unique id so we can use it as :key
const tasks = ref([
  { id: 1, title: "Reading" },
  { id: 2, title: "Coding" },
  { id: 3, title: "Cooking" },
]);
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
    tasks.value.push({ id: Date.now(), title: newTask.value });
    newTask.value = "";
  }
};

const deleteTask = (deleteTaskId) => {
  tasks.value = tasks.value.filter((task) => task.id !== deleteTaskId);
};

onMounted(async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    tasks.value = data.slice(0, 7).map((t) => ({ id: t.id, title: t.title }));
  } catch (error) {
    console.log("Error fetching data");
  }
});
</script>

<template>
  <h1>{{ name }}</h1>
  <p v-if="isPresent">User is Present</p>
  <p v-if="status === 'active'">User is Active</p>
  <p v-else-if="status === 'pending'">User is Pending</p>
  <p v-else>User is Inactive</p>
  <h3>Tasks:</h3>
  <ul>
    <li v-for="task in tasks" :key="task.id">
      <span>{{ task.title }}</span>
      <button @click="deleteTask(task.id)">Delete</button>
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

  <!-- Here, href is a static string "link", so the URL is resolved RELATIVE to the current URL
       (e.g. on /jobs it goes to /link, on /jobs/1 it goes to /jobs/link) -->
  <a href="link">Goes to relative "link"</a>
  <br />

  <button @click="toggleStatus">Toggle Status</button>
</template>

<style scoped></style>
```

This component demonstrates:

- Reactive state with `ref()`
- Event handling with `@click`
- Conditional rendering with `v-if` / `v-else-if` / `v-else`
- List rendering with `v-for` and a unique `:key`
- Two-way binding with `v-model`
- Form handling with `@submit.prevent`
- Lifecycle hooks with `onMounted`
- Attribute binding with `:href`

---

## Quick Recap

- Forgot `.value` in `<script>` → no error, just broken logic. Templates auto-unwrap, script doesn't
- Destructuring a `reactive()` object loses reactivity → use `toRefs()`
- Props don't auto-convert types (except Boolean) → use `:limit="4"`
- `<style scoped>` only hits the component's own elements + child root nodes
- Use a unique `id` for `:key`, not text or index
- Keep `computed` and template functions side-effect free
