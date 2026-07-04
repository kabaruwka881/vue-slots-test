<script>
import BaseCard from './components/BaseCard.vue'
import MenuList from './components/MenuList.vue'

export default {
  name: 'App',
  components: {
    BaseCard,
    MenuList,
  },
  data() {
    return {
      cart: 0,
    }
  },
  methods: {
    add() {
      this.cart++
    },
  },
}
</script>

<template>
  <div class="page">
    <header class="header">
      <div>
        <h1 class="title">Кофейня «Слоты»</h1>
        <p class="subtitle">Демонстрация слотов Vue</p>
      </div>
      <div class="cart">🛒 {{ cart }}</div>
    </header>

    <BaseCard class="featured">
      <template #header>
        <span class="badge">⭐ Напиток дня</span>
      </template>

      Тыквенный латте - сезонная классика с корицей и мягкой пенкой.

      <template #footer>
        <button class="btn" @click="add">Заказать за 320 ₽</button>
      </template>
    </BaseCard>

    <h2 class="section">Меню</h2>

    <MenuList>
      <template #item="{ drink }">
        <BaseCard>
          <template #header>{{ drink.emoji }} {{ drink.name }}</template>

          {{ drink.desc }}

          <template #footer>
            <div class="row">
              <span class="price">{{ drink.price }} ₽</span>
              <button class="btn" @click="add">В корзину</button>
            </div>
          </template>
        </BaseCard>
      </template>
    </MenuList>

    <h2 class="section">О нас</h2>

    <BaseCard>
      Эта карточка без заголовка, в ней показывается контект по умолчанию. (fallback).
    </BaseCard>
  </div>
</template>

<style scoped>
.page {
  max-width: 900px;
  margin: 0 auto;
  padding: 24px 20px 48px;
}

.header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 20px;
}

.title {
  margin: 0;
  color: #4a3427;
}

.subtitle {
  margin: 4px 0 0;
  color: #8b7565;
}

.cart {
  font-weight: 700;
  color: #4a3427;
}

.section {
  color: #4a3427;
  margin: 28px 0 14px;
}

.featured {
  margin-bottom: 8px;
}

.badge {
  color: #6f4e37;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.price {
  font-weight: 700;
  color: #6f4e37;
}

.btn {
  padding: 8px 14px;
  background: #6f4e37;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}

.btn:hover {
  background: #593d2b;
}
</style>
