<script setup>
import { ref } from 'vue'
import ProfileCard from '@/components/ProfileCard.vue'
import CardButton from '@/components/CardButton.vue'

const cards = ref([
  {
    id: 1,
    title: 'Mountain Adventure',
    subtitle: 'Travel & Nature',
    description:
      'Explore breathtaking mountain landscapes, fresh air, and peaceful hiking trails surrounded by nature.',
    img: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=700&q=80',
    actions: [
      {
        label: 'Cancel',
        class: 'btn-cancel',
      },
      {
        label: 'Explore',
        class: 'btn-save',
      },
    ],
  },

  {
    id: 2,
    title: 'Modern Workspace',
    subtitle: 'Productivity Setup',
    description:
      'A clean and modern workspace designed for focus, creativity, and efficient remote work sessions.',
    img: 'https://images.unsplash.com/photo-1497366754035-f200968a6e72?w=700&q=80',
    actions: [
      {
        label: 'Close',
        class: 'btn-cancel',
      },
      {
        label: 'View',
        class: 'btn-save',
      },
    ],
  },

  {
    id: 3,
    title: 'Coffee Time',
    subtitle: 'Cafe Moments',
    description:
      'Enjoy a warm cup of coffee in a cozy cafe atmosphere perfect for relaxing or casual meetings.',
    img: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=700&q=80',
    actions: [
      {
        label: 'Skip',
        class: 'btn-cancel',
      },
      {
        label: 'Order Now',
        class: 'btn-save',
      },
    ],
  },

  // {
  //   id: 4,
  //   title: "Creative Design",
  //   subtitle: "UI Inspiration",
  //   description:
  //     "Modern UI design inspiration with elegant layouts, smooth spacing, and beautiful color palettes.",
  //   img: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=700&q=80",
  //   actions: [
  //     {
  //       label: "Later",
  //       class: "btn-cancel",
  //     },
  //     {
  //       label: "Save Design",
  //       class: "btn-save",
  //     },
  //   ],
  // },
])

const handleClick = (label) => {
  alert(`${label} clicked`)
}
</script>

<template>
  <div class="card-container">
    <ProfileCard v-for="card in cards" :key="card.id" class="profile-card">
      <template #img>
        <img alt="Scenic mountain" :src="card.img" />
      </template>
      <template #title>
        <h3>{{ card.title }}</h3>
      </template>
      <template #subtitle>
        <p class="subtitle">{{ card.subtitle }}</p>
      </template>
      <template #description>
        <p>
          {{ card.description }}
        </p>
      </template>
      <template #actions>
        <CardButton
          v-for="action in card.actions"
          :key="action.label"
          :label="action.label"
          :class="action.class"
          @click="handleClick(action.label)"
        />
      </template>
    </ProfileCard>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&display=swap');

.card-container {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
  padding: 10px;
  min-height: 100vh;
  background: #f0f0f5;
  font-family: 'DM Sans', sans-serif;
}

img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

h3 {
  font-size: 17.5px;
  font-weight: 600;
  color: #334155;
  margin: 0 0 4px;
}

.subtitle {
  font-size: 14px;
  color: #64748b;
  margin: 0 0 12px;
}

p {
  font-size: 14px;
  color: #4a4a5a;
  line-height: 1.7;
  margin: 0 0 1.4rem;
}

.btn-cancel {
  flex: 1;
  padding: 10px 0;
  border-radius: 10px;
  border: 1px solid #d1d1d8;
  background: #fff;
  font-size: 15px;
  font-weight: 500;
  color: #555;
  cursor: pointer;
  transition: background 0.15s;
}

.btn-cancel:hover {
  background: #f4f4f6;
}

.btn-save {
  flex: 1;
  padding: 10px 0;
  border-radius: 10px;
  border: none;
  background: #111;
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}

.btn-save:hover {
  background: #333;
}
</style>
