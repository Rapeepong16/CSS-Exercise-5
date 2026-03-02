<script setup></script>

<template>
  <div class="p-15">
    <!-- navbar -->
    <nav class="flex justify-center md:justify-end py-6 px-8">
      <ul class="flex gap-6 text-sm font-medium text-gray-600">
        <li>
          <a href="#" class="hover:text-black transition-colors duration-200"
            >Vector</a
          >
        </li>
        <li>
          <a href="#" class="hover:text-black transition-colors duration-200"
            >Illustrations</a
          >
        </li>
        <li>
          <a href="#" class="hover:text-black transition-colors duration-200"
            >Images</a
          >
        </li>
        <li>
          <a href="#" class="hover:text-black transition-colors duration-200"
            >Icons</a
          >
        </li>
      </ul>
    </nav>

    <!-- Search Bar -->
    <section
      class="flex flex-col md:flex-row justify-between items-center mt-10 px-8"
    >
      <search class="w-full md:w-1/2">
        <form class="relative">
          <input
            type="search"
            placeholder="Search..."
            class="w-full bg-gray-50 py-3 pl-12 pr-4 border border-gray-200 shadow-sm focus:outline-none focus:ring-2 focus:ring-gray-300 transition-all duration-300"
          />
          <span class="absolute right-4 top-3 text-gray-400">🔍</span>
        </form>
      </search>
      <div class="mt-4 md:mt-0">
        <button
          class="bg-black text-white px-8 py-3 rounded-md font-medium hover:bg-gray-800 transition-colors"
        >
          Upload
        </button>
      </div>
    </section>
    <section class="mt-12 px-8 mb-20">
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=1"
            alt="Gallery 1"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>

        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=2"
            alt="Gallery 2"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>

        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=3"
            alt="Gallery 3"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>

        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=4"
            alt="Gallery 4"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>

        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=5"
            alt="Gallery 5"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>

        <div class="overflow-hidden group">
          <img
            src="https://picsum.photos/600/400?random=6"
            alt="Gallery 6"
            class="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
          />
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped></style>
