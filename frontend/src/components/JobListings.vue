<script setup>
import JobListing from "./JobListing.vue";
import { RouterLink } from "vue-router";
import { reactive, onMounted } from "vue";
import { PulseLoader } from "vue3-spinner";
import axios from "axios";

defineProps({
  limit: Number,
  showButton: {
    type: Boolean,
    default: false,
  },
});

const state = reactive({
  jobs: [],
  isLoading: true,
});

// Fetch job data using axios
// ref use value
onMounted(async () => {
  try {
    const response = await axios.get("/api/jobs");
    state.jobs = response.data;
  } catch (error) {
    console.error("Error fetching jobs");
  } finally {
    state.isLoading = false;
  }
});
</script>

<template>
  <section class="bg-blue-50 px-4 py-10">
    <div class="container-xl lg:container m-auto">
      <h2 class="text-3xl font-bold text-green-500 mb-6 text-center">
        Browse Jobs
      </h2>
      <!-- Loading Spinner -->
      <div class="text-center text-gray-500 py-6" v-if="state.isLoading">
        <PulseLoader />
      </div>

      <!-- Show job listing when done loading -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6" v-else>
        <JobListing
          v-for="job in state.jobs.slice(0, limit || state.jobs.length)"
          :key="job.id"
          :job="job"
        />
      </div>
    </div>
  </section>

  <section class="m-auto max-w-lg my-10 px-6" v-if="showButton">
    <RouterLink
      to="/jobs"
      class="block bg-black text-white text-center py-4 px-6 rounded-xl hover:bg-gray-700"
      >View All Jobs</RouterLink
    >
  </section>
</template>
