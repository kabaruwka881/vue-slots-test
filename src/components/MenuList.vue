<script>
import { menu } from '../data/menu.js'

export default {
  name: 'MenuList',
  data() {
    return {
      drinks: menu,
    }
  },
}
</script>

<template>
  <div class="grid">
    <div v-for="(drink, index) in drinks" :key="drink.id">
      <slot name="item" :drink="drink" :index="index"></slot>
    </div>
  </div>
</template>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 16px;
}
</style>
