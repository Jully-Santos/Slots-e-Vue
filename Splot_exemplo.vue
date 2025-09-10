<template>
  <div class="card">
    
    <slot></slot>
  </div>
</template>

<script setup>

</script>

<style scoped>
.card {
  border: 1px solid #ccc;
  padding: 16px;
  border-radius: 8px;
}
</style>
<template>
  <div>
    <Card>
      <h2>Título dentro do Card</h2>
      <p>Esse texto foi passado pelo slot!</p>
    </Card>
  </div>
</template>

<script setup>
import Card from './Card.vue'
</script>
