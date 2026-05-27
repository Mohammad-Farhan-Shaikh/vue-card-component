<script setup></script>

<template>
  <div class="card">
    <div class="card-img">
      <slot name="img"></slot>
    </div>
    <div class="content">
      <slot name="title"></slot>
      <slot name="subtitle"></slot>

      <div class="description">
        <slot name="description"></slot>
      </div>
      <div class="actions">
        <slot name="actions"></slot>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  width: 360px;
  box-shadow: 0 4px 32px rgba(0, 0, 0, 0.1);
  border: 0.5px solid #e0e0e8;
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
}

.card-img {
  width: 100%;
  height: 220px;
  overflow: hidden;
}

.card-img :slotted(img) {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.content {
  padding: 1.25rem 1.4rem;
}

.description :slotted(p) {
  font-size: 14px;
  color: #4a4a5a;
  line-height: 1.7;
  margin: 0 0 1.4rem;
}

.actions {
  display: flex;
  gap: 12px;
}
</style>
