<template>
  <div class="card" :class="{ soldOut: !course.available }">
    <div class="badge" :class="course.available ? 'available' : 'unavailable'">
      {{ course.available ? "Available" : "Sold Out" }}
    </div>

    <h3>{{ course.title }}</h3>

    <p class="chef">{{ course.chef }}</p>

    <div class="details">
      <span>{{ course.level }}</span>
      <strong>{{ formattedPrice }}</strong>
    </div>

    <button
      :disabled="!course.available || saved"
      @click="$emit('save-course', course)"
    >
      {{ saved ? "Saved ❤️" : course.available ? "Save Course" : "Unavailable" }}
    </button>
  </div>
</template>

<script>
export default {
  props: {
    course: {
      type: Object,
      required: true,
    },

    saved: {
      type: Boolean,
      default: false,
    },
  },

  computed: {
    formattedPrice() {
      return `R${this.course.price.toFixed(2)}`;
    },
  },
};
</script>

<style scoped>
.card {
  background: white;
  padding: 25px;
  border-radius: 18px;
  box-shadow: 0 10px 25px rgba(75, 46, 31, 0.15);
  transition: 0.3s;
  position: relative;
  overflow: hidden;
}

.card:hover {
  transform: translateY(-8px);
}

.card h3 {
  margin-top: 35px;
  margin-bottom: 10px;
  font-size: 22px;
}

.chef {
  color: #7a5c48;
  margin-bottom: 20px;
}

.details {
  display: flex;
  justify-content: space-between;
  margin-bottom: 25px;
}

.details span {
  background: #fff0d9;
  padding: 7px 12px;
  border-radius: 20px;
  font-size: 14px;
}

.details strong {
  color: #d35400;
  font-size: 18px;
}

.badge {
  position: absolute;
  top: 18px;
  right: 18px;
  padding: 7px 12px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: bold;
}

.available {
  background: #d4edda;
  color: #155724;
}

.unavailable {
  background: #f8d7da;
  color: #721c24;
}

button {
  width: 100%;
  border: none;
  padding: 13px;
  border-radius: 12px;
  background: #4b2e1f;
  color: white;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

button:hover:not(:disabled) {
  background: #d35400;
}

button:disabled {
  background: #aaa;
  cursor: not-allowed;
}

.soldOut {
  opacity: 0.7;
}
</style>