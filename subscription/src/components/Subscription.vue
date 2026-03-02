<script setup></script>

<template>
  <!-- Background Container -->
  <div class="bg-slate-900 min-h-screen flex items-center justify-center p-8">
    <!-- Card -->
    <div
      class="flex flex-col md:flex-row gap-6 w-full max-width-5xl justify-center items-center"
    >
      <!-- Flex Container -->
      <div
        class="group bg-slate-800 text-white p-8 rounded-2xl w-full md:w-1/3 border-2 border-slate-700 transition-all duration-300 hover:border-purple-500 hover:scale-105 hover:shadow-2xl z-0 hover:z-10"
      >
        <p class="text-center text-sm tracking-widest text-slate-400 mb-4">
          BASIC
        </p>
        <h2 class="text-center text-4xl font-serif mb-2">100GB</h2>
        <p class="text-center text-sm text-slate-400 mb-8">$1.99/month</p>

        <button
          class="w-full py-3 rounded-lg border-2 border-purple-500 text-purple-400 transition-all duration-300 group-hover:bg-purple-600 group-hover:text-white group-hover:shadow-lg group-hover:shadow-purple-500/30"
        >
          Purchase
        </button>

        <div
          class="mt-8 pt-6 border-t-2 border-slate-700 text-sm space-y-4 text-slate-300"
        >
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            100 GB storage
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Option to add members
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Extra member benefits
          </p>
        </div>
      </div>

      <div
        class="group bg-slate-800 text-white p-8 rounded-2xl w-full md:w-1/3 border-2 border-slate-700 transition-all duration-300 hover:border-purple-500 hover:scale-105 hover:shadow-2xl z-0 hover:z-10"
      >
        <p class="text-center text-sm tracking-widest text-slate-400 mb-4">
          STANDARD
        </p>
        <h2 class="text-center text-4xl font-serif mb-2">200GB</h2>
        <p class="text-center text-sm text-slate-400 mb-8">$3.99/month</p>

        <button
          class="w-full py-3 rounded-lg border-2 border-purple-500 text-purple-400 transition-all duration-300 group-hover:bg-purple-600 group-hover:text-white group-hover:shadow-lg group-hover:shadow-purple-500/30"
        >
          Purchase
        </button>

        <div
          class="mt-8 pt-6 border-t-2 border-slate-700 text-sm space-y-4 text-slate-300"
        >
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            200 GB storage
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Option to add members
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Extra member benefits
          </p>
        </div>
      </div>

      <div
        class="group bg-slate-800 text-white p-8 rounded-2xl w-full md:w-1/3 border-2 border-slate-700 transition-all duration-300 hover:border-purple-500 hover:scale-105 hover:shadow-2xl z-0 hover:z-10"
      >
        <p class="text-center text-sm tracking-widest text-slate-400 mb-4">
          PREMIUM
        </p>
        <h2 class="text-center text-4xl font-serif mb-2">2TB</h2>
        <p class="text-center text-sm text-slate-400 mb-8">$8.99/month</p>

        <button
          class="w-full py-3 rounded-lg border-2 border-purple-500 text-purple-400 transition-all duration-300 group-hover:bg-purple-600 group-hover:text-white group-hover:shadow-lg group-hover:shadow-purple-500/30"
        >
          Purchase
        </button>

        <div
          class="mt-8 pt-6 border-t-2 border-slate-700 text-sm space-y-4 text-slate-300"
        >
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            2TB storage
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Option to add members
          </p>
          <p class="flex items-center gap-2">
            <svg
              class="w-5 h-5 text-purple-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M5 13l4 4L19 7"
              ></path>
            </svg>
            Extra member benefits
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
