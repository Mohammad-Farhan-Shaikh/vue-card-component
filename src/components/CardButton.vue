<script setup>

const props = defineProps({
  label: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(["click"]);

const handleClick = () => {
  emit("click");
}

</script>

<template>
  <button class="btn" @click="handleClick">
    {{ label }}
  </button>
</template>

<style scoped>

.btn {
  flex: 1;
  padding: 10px 0;
  border-radius: 10px;
  border: none;
  cursor: pointer;
}

</style>
