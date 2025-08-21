<template>
  <div id="app">
    <div v-if="hello">
      <img alt="Vue logo" src="./assets/logo.png" />
      <HelloWorld msg="Welcome to Your Vue.js App" />
    </div>
    <div v-else>
      <ShoppingList />
    </div>
  </div>
</template>

<script>
import HelloWorld from "./components/HelloWorld.vue";
import ShoppingList from "./components/ShoppingList.vue";

export default {
  name: "App",
  components: {
    HelloWorld,
    ShoppingList,
  },
  data() {
    return {
      hello: false,
    };
  },
};
</script>

<style>
body,
html {
  background: #212121;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
