<template>
  <section class="wishlist-panel">
    <h2>My Wishlist</h2>

    <p v-if="wishlist.length === 0">
      No saved courses.
    </p>

    <div
      v-for="course in wishlist"
      :key="course.id"
      class="wishlist-item"
    >
      <div>
        <h3>{{ course.title }}</h3>
        <p>{{ course.chef }}</p>
      </div>

      <button
        @click="$emit('remove-course', course.id)"
      >
        Remove
      </button>
    </div>

    <button
      v-if="wishlist.length"
      class="clear-btn"
      @click="$emit('clear-wishlist')"
    >
      Clear Wishlist
    </button>
  </section>
</template>

<script>
export default {
  props: {
    wishlist: Array
  }
}
</script>