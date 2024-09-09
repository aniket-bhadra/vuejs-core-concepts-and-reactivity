### why should i use frontend framework?

- makes it easy to create UIs that are dynamic & interactive.
- optimized performance with the features like virtual DOM
- allow developers to breakdown the application into smaller reusable compnents which helps in modularity & also since UI is broken into components with their own state & properties which help in organization & managing the codebases.

### why Vue?

- easy to learn
- simplicty
- component based architecture
- provides better performance & faster initial load time
- active community & rich ecosystem

### package.json--

"devDependencies": {
"@vitejs/plugin-vue": "^5.0.5", // Vite plugin for Vue, enables Vue.js support in Vite
"vite": "^5.3.1" // Vite development server and build tool
}

### normal varible vs state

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
      path: "/:catchAll(.*)",
      name: "not-found",
      component: NotFoundView,
    },
    Here’s a simpler summary:

- **`:catchAll`** captures any dynamic value in the URL.
- **`(.*)`** is a pattern that matches **everything** after the `/`.
- It's used to catch all invalid or unknown routes for the "Not Found" page.

- Vue checks routes **from top to bottom**.
- If a route matches, it renders that component.
- If no route matches, the catch-all `/:catchAll(.*)` captures anything and renders the "Not Found" component.
- That's why the "Not Found" route must be at the **end** to catch any unmatched URLs.


### where to put v-for directive?

 The `v-for` directive should always be placed on the element or component that needs to be repeated based on the number of items in the array or object.

- If **a specific element** or **a component** (e.g., `<li>`, `<div>`, `<JobListing />`, `<TaskItem />`, etc.) needs to be repeated, you put the `v-for` on that element.

The parent container should not have `v-for` unless the entire container itself needs to be repeated, which is usually not the case for most layouts.

So, whenever you're using `v-for`, think about which part of your template (element or component) should appear multiple times, and place the directive there.
