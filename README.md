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

Vue's core library is very lightweight (~20KB gzipped), which contributes to:

- **Faster Initial Load** – Smaller bundle size means quicker downloads
- **Better Runtime Performance** – Optimized reactivity system reduces unnecessary re-renders
- **Efficient Rendering** – Combines Virtual DOM with fine-grained reactivity for targeted updates

This makes Vue fast, especially for small to medium apps.

---

## React vs Vue

- **Vue → Simpler Setup:** Easier to start with, thanks to its built-in reactivity and smaller learning curve
- **React → More Scalable:** Better for large applications with complex state management and component reuse
- **Vue → Reactive & Lightweight:** Native reactivity makes state management easier without extra libraries
- **React → Rich Ecosystem:** Huge community, more third-party libraries, and strong corporate backing

---

## Getting Started with Vue

### Installation Methods

Vue can be used with:

- **Options API** - Traditional Vue 2 style with object options
- **Composition API** - Latest approach with more flexible code organization

Ways to use Vue:

- **CDN** - Quick setup without build tools
- **CLI** - Full development environment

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

- `npm create vue@latest projectName` → Official Vue CLI setup (Vite-based but tailored for Vue)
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
// Not reactive - changes won't update the UI
let status = "offline";

// Reactive - changes will update the UI
const status = ref("offline");
```

When you use `ref()`, Vue makes the value reactive through a special `.value` property:

- In script sections, you must use `status.value = "online"` to change the value
- In templates, Vue automatically unwraps refs, so you can use `{{ status }}` directly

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
- Only works with objects, not primitive values
- No `.value` needed, modify properties directly
- Cannot be reassigned to a new object
- Good for grouping related state together

```javascript
const state = reactive({
  count: 0,
  text: "Hello",
});
// To update:
state.count++;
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
    tasks.value = data.slice(0, 7).map((data) => data.title);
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
    <li v-for="(task, index) in tasks" :key="task">
      {{ task }}
      <button @click="deleteTask(index)">Delete</button>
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

The `v-for` directive should always be placed on the element or component that needs to be repeated:

```html
<!-- Correct: v-for on the element to be repeated -->
<ul>
  <li v-for="task in tasks">{{ task }}</li>
</ul>

<!-- Incorrect: v-for on the parent container -->
<ul v-for="task in tasks">
  <li>{{ task }}</li>
</ul>
```

Put `v-for` on the element that should appear multiple times.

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
  path: "/:catchAll(.*)",
  name: "not-found",
  component: NotFoundView,
}
```

This route:

- `:catchAll` captures any dynamic value in the URL
- `(.*)` is a pattern that matches everything after the `/`
- Catches all invalid or unknown routes for the "Not Found" page

Vue Router first checks defined routes like `/jobs`, and if none match, it falls back to the catch-all route.

---

## Understanding Vue's Internal Working

### Virtual DOM

Vue uses a Virtual DOM similar to React to efficiently update the real DOM:

1. **Template Re-evaluation**: When reactive data changes, Vue re-evaluates the template and creates a new Virtual DOM tree
2. **Virtual DOM Diffing**: Vue compares the new Virtual DOM with the previous one to identify differences
3. **DOM Patching**: Vue efficiently updates only the parts of the real DOM that need to change

This minimizes expensive DOM operations and makes Vue applications fast.

### Reactivity System in Simple Terms

Think of Vue's reactivity system like a smart notification system for your data:

**1. Creating Reactive Data:**

When you create a reactive variable with `ref()` or `reactive()`, Vue puts a special "observer" on that data. It's like putting a tracking device on a package.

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

**2. The Template: DOES re-evaluate**
- Vue looks at your template again with the new data values
- Updates the virtual DOM and then the real DOM

**3. Template Functions: DO run again**
- Any function called directly from the template will run every time the template re-renders

```html
<!-- This function runs on EVERY template re-render -->
<p>{{ formatDate(createDate) }}</p>
```

**4. Computed Properties: Only run if dependencies change**
- Computed properties are smart and only recalculate when data they use changes
- They're cached, so they're very efficient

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
const doubleCount = computed(() => {
  console.log("Computing double count");
  return count.value * 2;
});

// This function will run whenever called from the template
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

Computed properties are cached and only recalculate when their dependencies change, making them more efficient than methods.

### Type Conversion in Props

Vue automatically attempts to cast props to the correct type based on the prop definition:

```javascript
// Prop definition
props: {
  limit: Number;
}
```

If you pass a string value to a Number prop:

```html
<!-- Vue will convert "4" string to number 4 -->
<JobListing limit="4" />
```

However, it's best practice to use binding for the correct type:

```html
<!-- Explicitly passing a number -->
<JobListing :limit="4" />
```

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
- The component itself
- Child components only if they don't have their own scoped styles
- It doesn't affect siblings or parent components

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
- Vuex/Pinia for state management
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
  <h1>{{ name }}</h1>
  <p v-if="isPresent">User is Present</p>
  <p v-if="status === 'active'">User is Active</p>
  <p v-else-if="status === 'pending'">User is Pending</p>
  <p v-else>User is Inactive</p>
  <h3>Tasks:</h3>
  <ul>
    <li v-for="(task, index) in tasks" :key="task">
      <span>{{ task }}</span>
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
  <a href="link">Goes to /link</a>
  <br />

  <button @click="toggleStatus">Toggle Status</button>
</template>

<style scoped></style>
```

This component demonstrates:
- Reactive state with `ref()`
- Event handling with `@click`
- Conditional rendering with `v-if` / `v-else-if` / `v-else`
- List rendering with `v-for`
- Two-way binding with `v-model`
- Form handling with `@submit.prevent`
- Lifecycle hooks with `onMounted`
- Attribute binding with `:href`