### why should i use frontend framework?

- makes it easy to create UIs that are dynamic & interactive.
- optimized performance with the features like virtual DOM
- allow developers to breakdown the application into smaller reusable components which helps in modularity & also since UI is broken into components with their own state & properties which help in organization & managing the codebases.

### why Vue?

- easy to learn
- simplicity
- component based architecture
- provides better performance & faster initial load time
- active community & rich ecosystem

Vue’s core library is very lightweight (~20KB gzipped), which contributes to:  

- **Faster Initial Load** – Smaller bundle size means quicker downloads.  
- **Better Runtime Performance** – Optimized reactivity system reduces unnecessary re-renders.  
- **Efficient Rendering** – Combines Virtual DOM with fine-grained reactivity for targeted updates.  

This makes Vue fast, especially for small to medium apps.

### React vs Vue
- **Vue → Simpler Setup:** Easier to start with, thanks to its built-in reactivity and smaller learning curve.  
- **React → More Scalable:** Better for large applications with complex state management and component reuse.  
- **Vue → Reactive & Lightweight:** Native reactivity makes state management easier without extra libraries.  
- **React → Rich Ecosystem:** Huge community, more third-party libraries, and strong corporate backing.

### Vue Structure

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
/*
Scoped CSS in Vue affects the component and its child components **only if** they don’t have their own scoped styles. but It doesn’t affect siblings or parent components. This helps keep styles isolated and avoids unwanted global effects.
*/
h2 {
  color: blue;
}
</style>
```
Vue can be used with:  
- **Options API**  
- **Composition API** (latest)  

Ways to use Vue:  
- **CDN**  
- **CLI**  

With **CDN**, both **Options API** and **Composition API** can be used.  
With **CLI**, both **Options API** and **Composition API** can be used.

cdn--
````html <!DOCTYPE html>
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
            clickMe
          };
        }
      });

      // Uncomment to use Composition API instead of Options API
      // appComposition.mount("#app");

      // If mounted on <body>, variables & methods would be accessible anywhere.
      // Example: createApp({...}).mount("body");
    </script>
  </body>
</html>
```
cli--
options api / composition api-
same -
npm create vue@latest projectName

in react we do--
npm create vite@latest projectName
or
npm create vite@latest projectName -- --template react

- Without `-- --template react`, Vite asks you to choose a framework and variant.  
- With `-- --template react`, it skips selection and directly creates a React project.  
- Use `react-ts` for TypeScript instead of JavaScript.

npm create vue@latest projectName → Official Vue CLI setup (Vite-based but tailored for Vue).
npm create vite@latest projectName -- --template vue → Generic Vite setup for Vue.
Both use Vite, but create-vue includes extra Vue-specific configurations like plugins and tooling.

with cli also we can options api / compostion api


### package.json--

"devDependencies": {
"@vitejs/plugin-vue": "^5.0.5", // Vite plugin for Vue, enables Vue.js support in Vite
"vite": "^5.3.1" // Vite development server and build tool
}

### normal variable vs state

- In **Vue.js**, when you define a normal variable (like `let online = "not available";`), changes to that variable won't trigger reactivity or re-rendering in the template.
- To make the variable reactive (like state in React), you need to use **`ref()`**, which allows Vue to track changes and re-render the component when necessary.
- Just like React's state, when you wrap a value in `ref()`, Vue listens for changes and updates the DOM accordingly.
- In your case, changing `online` (without `ref()`) won't affect rendering, but if you wrap it in `ref()`, Vue will track its changes, and conditional rendering will work.

So, wrapping `online` in `ref()` will make it reactive:

```javascript
const online = ref("not available");
```

This makes it similar to React's state behavior.

When you use ref(), Vue makes the value reactive, which means that changes to the .value property trigger re-rendering.
online.value is what you should change, not online.\_value. The \_value should not be accessed directly.

ref() returns an object with a .value property, which holds the actual value you want to make reactive.
The .value property is special because Vue automatically tracks its changes and triggers reactivity.
When you console log the ref object, you see that .value is different from other properties because it holds the reactive value you're working with,while the rest of the object isn't reactive.

So, the special behavior you're noticing is due to Vue's reactivity system, which only tracks changes to the .value property.

### css

In Vue.js, CSS inside the <style> tag by default applies globally to the entire app.

in app.vue---
<template>

  <div>
    <ChildComponent />
  </div>
</template>

<style scoped>
/* This will apply to App.vue and its child elements, but not to other components outside of App.vue */
</style>

### Why do I need to use .value in the script when working with a ref, but not in the template?

In the script: When you use ref, it returns an object, and the actual reactive value is inside the .value property. So, whenever you want to access or modify the value in the script, you need to use variableName.value.

In the template: Vue automatically accesses the .value for you. So when you use the ref variable (like const jobs = ref(jobData) ), Vue unwraps the .value behind the scenes.so you don’t need to access it manually. This makes the code in the template cleaner, as you don’t need to manually reference .value there.

### type conversion

Vue.js automatically attempts to cast props to the correct type based on the prop definition. if i defined `limit` prop as a `Number`, and while passing i give as string, Vue converts the string to a number. However, it's still best practice to use `:limit="4"` to avoid relying on implicit type conversion.

### vue router

createRouter(): This sets up the router in your Vue.js app.

1. **`createWebHistory()`** sets up the router to use browser history mode, using clean URLs (without `#`) and handling the browser's back/forward buttons.
2. **`import.meta.env.BASE_URL`** provides the base URL (like `/` for localhost or `https://hungrydip.in/` for production) from environment variables.
3. The base URL helps the router know where the app is hosted and how to construct URLs properly.
4. Together, they ensure smooth navigation using the correct base path and the browser's history API for managing navigation.
   so,

`history: createWebHistory(import.meta.env.BASE_URL),`

ensures that the back/forward buttons work seamlessly by using the browser's history API. It also makes sure the URLs are correctly formed based on the environment (like localhost or production).

What does createRouter() return?

It returns a router instance that handles URL navigation in your app.

What does the name property in routes do?

The name property allows you to refer to a route by name instead of path (e.g., using router.push({ name: 'home' })). If you remove it, you must always navigate using the path (router.push('/')). It simplifies navigation, especially in larger apps.

#### <Routerlink> vs <a>

does the same thing but unlike <a>, <Routerlink> does not reloads.

#### not found router configuration in index.js

{
path: "/:catchAll(.\*)",
name: "not-found",
component: NotFoundView,
},
Here’s a simpler summary:

- **`:catchAll`** captures any dynamic value in the URL.
- **`(.*)`** is a pattern that matches **everything** after the `/`.
- It's used to catch all invalid or unknown routes for the "Not Found" page.

Vue Router first checks the defined routes like /jobs, and if one of them matches, it navigates there. If none of the defined routes match, then it falls back to the /:catchAll(.\*) route, which is typically used for handling 404 "Not Found" pages.so the order of route definitions does not matter.

### where to put v-for directive?

The `v-for` directive should always be placed on the element or component that needs to be repeated based on the number of items in the array or object.

- If **a specific element** or **a component** (e.g., `<li>`, `<div>`, `<JobListing />`, `<TaskItem />`, etc.) needs to be repeated, you put the `v-for` on that element.

The parent container should not have `v-for` unless the entire container itself needs to be repeated, which is usually not the case for most layouts.

So, whenever you're using `v-for`, think about which part of your template (element or component) should appear multiple times, and place the directive there.

### vue.js internal working

Vue also uses a Virtual DOM similar to React to efficiently update the real DOM. Here's how Vue does it:

Steps Vue Follows:
Template Re-evaluation: When a reactive variable or prop changes, Vue re-evaluates the template. During this process, Vue creates a new Virtual DOM tree.

Virtual DOM Diffing: Vue compares the new Virtual DOM tree with the previous Virtual DOM (the one from the last render). This is called "diffing". It figures out exactly what has changed between the two trees.

DOM Patching: Once Vue identifies the differences, it efficiently updates (or "patches") only the parts of the real DOM that need to change. This minimizes expensive DOM operations.

Summary:
Vue uses a Virtual DOM just like React.
It creates a new Virtual DOM on each reactive change, compares it with the previous one, and only patches the changed parts of the real DOM.
So, Vue’s approach is very similar to React, relying on Virtual DOM to optimize rendering and DOM updates.

1. **Reactive Variables**:

   - If a reactive variable is **used** in the template (directly or indirectly via a function), then when it changes, the whole template is re-evaluated.
   - If the reactive variable is **not used** in the template, changing it will **not trigger** any template re-evaluation.
   - In both cases, the script doesn't re-run.

2. **Props**:
   - Props work similarly. If a prop is **used** in the template (directly or indirectly via a function), the template is re-evaluated when it changes.
   - **Even if a prop is not used in the template**, changing it **may still trigger template re-evaluation**, especially if Vue detects that the prop is passed down to child components.

- In both cases, the script doesn't re-run.

**neither the script re-runs** when a reactive variable or prop changes. Vue **only re-evaluates the template**.but we can re-run parts of the script\*\* in 2 ways---

**Two Ways to Re-Run Parts of the Script**:

- **1. Function passed in the template** (excluding event handlers):

  - Every time the template re-evaluates, this function will execute.
  - Even if the data the function depends on hasn’t changed, it will still execute on every template re-evaluation. This can be inefficient.

- **2. Computed callback**:
  - Computed properties are cached, so they only re-run when their **dependencies change** (reactive variables or props).
  - If the template re-evaluates for some other reason, the computed property won’t re-run unless its dependencies change. This makes it more efficient.

**both ways re-run parts of the script**, but:

- **Template functions** run **every time** the template re-evaluates (inefficient).
- **Computed properties** are **smart** and run only when their dependencies change (efficient).

Functions in the template may be used for simpler or less expensive operations, while computed properties are best for expensive calculations.


### rev vs reactive
reactive() only takes object, it does not take primitives like strings, booleans, numbers. it uses ref() under the hood.
ref() can take objects or primitives

ref() has value proeprty for reassigning, reacitve() does not use value & can not be reassigned.we can manipulate the object but reassigned to something else is not allowed.

 const state = reactive({
  jobs: [],
  isLoading: true,
}); 

state = false; ❎
state.isLoading = false; ✔️ 

but unlike ref, in template those values should be accessed like state.jobs or state.isLoading

#### with react analogy
lets say we r working on a form, sometimes we want all our form input to store in differnt state variables in react, so in vue we can do that with ref().
but sometimes we want to store all the input into one state, in vue we can do that with reactive()

### 2way binding in vue vs react--
In **Vue.js**, two-way data binding is automatic with `v-model`, which handles both reading the input value and updating the bound variable, as well as reflecting changes in the variable back to the input. You simply bind the variable with `v-model`, and Vue manages the updates both ways without additional code.

<input v-model="message" />


In **React**, you have to manually implement two-way binding by using a **controlled component**. This involves binding the input’s `value` to a state variable and handling the `onChange` event to capture the new value, then updating the state with `setState` (or `useState` in functional components). React then re-renders the input based on the updated state. 


<input type="text" value={message} onChange={(e) => setMessage(e.target.value)} />

Essentially, Vue automates two-way binding, while React requires explicit state and event handling.



# few Qs
### when onMonuted callback gets called for both cases-- initial load and navigation between pages?

1. **Script execution**: First, the component's script executes. This includes defining reactive data, computed properties, methods, etc.

2. **Template rendering**: Vue evaluates the template with the initial state of reactive data and creates the virtual DOM based on that evaluation.

3. **Virtual DOM patching**:
   - **Initial page load**: Since no actual DOM exists, Vue **builds the real DOM** from the virtual DOM and mounts it to the page.
   - **Navigating to a new page**: Vue creates a virtual DOM for the new component and compares it with the existing actual DOM from the previous page. Vue updates only the parts of the DOM that differ.

4. **Component mounting**:
   - **Initial page load**: Vue mounts the newly built DOM.
   - **Navigating to a new page**: Vue updates the DOM and attaches the new component to the existing DOM.
  
5. **`onMounted` callback**: After the DOM is fully mounted or updated & mounted, the `onMounted` lifecycle hook is triggered.

### what app.use() in vue.js?
`app.use()` comes from Vue's `createApp()` function. It adds plugins (like `router` and `Toast`) to your Vue app, allowing features like navigation and notifications.