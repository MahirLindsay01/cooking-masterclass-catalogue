<template>
  <div class="app">
    <header class="header">
      <div>
        <h1>Cooking Masterclass</h1>
        <p>Learn from expert chefs around the world</p>
      </div>

      <button class="wishlist" @click="showWishlist = !showWishlist">
        ❤️ Wishlist: <span>{{ wishlist.length }}</span>
      </button>
    </header>

    <section class="wishlist-panel" v-if="showWishlist">
      <h2>My Wishlist</h2>

      <p v-if="wishlist.length === 0">No courses saved yet.</p>

      <div v-for="course in wishlist" :key="course.id" class="wishlist-item">
        <div>
          <h3>{{ course.title }}</h3>
          <p>{{ course.chef }} - R{{ course.price.toFixed(2) }}</p>
        </div>

        <button @click="removeFromWishlist(course.id)">Remove</button>
      </div>

      <button
        v-if="wishlist.length > 0"
        class="clear-btn"
        @click="clearWishlist"
      >
        Clear Wishlist
      </button>
    </section>

    <section class="hero">
      <h2>Explore Our Cooking Courses</h2>
      <p>Choose a class, learn new skills, and save your favourites.</p>

      <button @click="showAvailableOnly = !showAvailableOnly">
        {{ showAvailableOnly ? "Show All Courses" : "Show Available Only" }}
      </button>
    </section>

    <section class="course-grid">
      <CourseCard
        v-for="course in filteredCourses"
        :key="course.id"
        :course="course"
        :saved="isInWishlist(course.id)"
        @save-course="saveCourse"
      />
    </section>
  </div>
</template>

<script>
import CourseCard from "./components/CourseCard.vue";

export default {
  components: {
    CourseCard,
  },

  data() {
    return {
      showWishlist: false,
      showAvailableOnly: false,
      wishlist: [],

      courses: [
        {
          id: 1,
          title: "Italian Pasta Masterclass",
          chef: "Chef Marco Rossi",
          price: 450,
          level: "Beginner",
          available: true,
        },
        {
          id: 2,
          title: "French Pastry Basics",
          chef: "Chef Amélie Dubois",
          price: 600,
          level: "Intermediate",
          available: true,
        },
        {
          id: 3,
          title: "Sushi Rolling Workshop",
          chef: "Chef Hiro Tanaka",
          price: 520,
          level: "Beginner",
          available: false,
        },
        {
          id: 4,
          title: "Advanced Steak Cooking",
          chef: "Chef Daniel Stone",
          price: 750,
          level: "Advanced",
          available: true,
        },
        {
          id: 5,
          title: "Cape Malay Curry Class",
          chef: "Chef Ayesha Khan",
          price: 380,
          level: "Beginner",
          available: true,
        },
        {
          id: 6,
          title: "Chocolate Dessert Workshop",
          chef: "Chef Sofia Grant",
          price: 500,
          level: "Intermediate",
          available: false,
        },
      ],
    };
  },

  computed: {
    filteredCourses() {
      if (this.showAvailableOnly) {
        return this.courses.filter(course => course.available);
      }

      return this.courses;
    },
  },

  methods: {
    saveCourse(course) {
      if (course.available && !this.isInWishlist(course.id)) {
        this.wishlist.push(course);
      }
    },

    removeFromWishlist(id) {
      this.wishlist = this.wishlist.filter(course => course.id !== id);
    },

    clearWishlist() {
      this.wishlist = [];
    },

    isInWishlist(id) {
      return this.wishlist.some(course => course.id === id);
    },
  },
};
</script>
