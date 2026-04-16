<!--OPTION API-->
<script>
export default {
  // Vue Fundamental: Reactive State with data()
  data() {
    return {
      name: "John Doe",
      status: "active",
      tasks: ["Task One", "Task Two", "Task Three"],
      link: "https://google.com",
    };
  },

  // Vue Fundamental: Methods (event-driven logic)
  methods: {
    toggleStatus() {
      //  Vue Fundamental: Reactivity (UI updates when state changes)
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
</script>

<template>
  <!-- Vue Fundamental: Interpolation -->
  <h1>{{ name }}</h1>

  <!--  Vue Fundamental: Conditional Rendering -->
  <p v-if="status === 'active'">User is active</p>
  <p v-else-if="status === 'pending'">User is pending</p>
  <p v-else>User is inactive</p>

  <h3>Tasks:</h3>

  <!-- Vue Fundamental: List Rendering with v-for -->
  <ul>
    <li v-for="task in tasks" :key="task">{{ task }}</li>
  </ul>

  <!-- Vue Fundamental: Attribute Binding -->
  <a :href="link">Click for Google</a>
  <br />

  <!-- Vue Fundamental: Event Handling -->
  <button @click="toggleStatus">Change Status</button>
</template>

<!--COMPOSITION API-->

<script setup>
import { ref, onMounted } from "vue";

//  Vue Fundamental: Reactive state with ref() or use reactive()
const name = ref("John Doe");
const status = ref("active");
const tasks = ref(["Task One", "Task Two", "Task Three"]);
const newTask = ref("");

//  Vue Fundamental: Methods / reactive state updates
const toggleStatus = () => {
  if (status.value === "active") {
    status.value = "pending";
  } else if (this.status === "pending") {
    status.value = "inactive";
  } else {
    status.value = "active";
  }
};

// Vue Fundamental: Two-way binding target (v-model)
const addTask = () => {
  if (newTask.value.trim() !== "") {
    tasks.value.push(newTask.value);
    newTask.value = "";
  }
};

// Vue Fundamental: List mutation (reactive arrays)
const deleteTask = (index) => {
  tasks.value.splice[(index, 1)];
};

//  Vue Fundamental: Lifecycle Hook (onMounted)
onMounted(async () => {
  try {
    //  Vue Fundamental: Async data fetching
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();

    // Vue Fundamental: Updating reactive state from API
    tasks.value = data.map((task) => task.title);
  } catch (error) {
    console.log("Error fetching tasks");
  }
});
</script>

<template>
  <!-- Interpolation -->
  <h1>{{ name }}</h1>

  <!--  Conditional Rendering -->
  <p v-if="status === 'active'">User is active</p>
  <p v-else-if="status === 'pending'">User is pending</p>
  <p v-else>User is inactive</p>

  <!--  Two-way Binding with v-model -->
  <form action="" @submit.prevent="addTask">
    <label for="newTask"> Add Task</label>
    <input type="text" id="newTask" name="newTask" v-model="newTask" />
    <button type="submit">Submit</button>
  </form>

  <h3>Tasks:</h3>
  <!--  List Rendering + Event Handling -->
  <ul>
    <li v-for="task in tasks" :key="task">
      <span>
        {{ task }}
      </span>
      <button @click="deleteTask(index)">x</button>
    </li>
  </ul>

  <!--  Attribute Binding -->
  <a :href="link">Click for Google</a>
  <br />

  <!-- ✅ Event Handling -->
  <button @click="toggleStatus">Change Status</button>
</template>
