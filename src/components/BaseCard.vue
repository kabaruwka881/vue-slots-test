<script>
export default {
  name: 'BaseCard',
}
</script>

<template>
  <div class="card">
    <div class="card__header">
      <slot name="header">☕ Кофейня «Слоты»</slot>
    </div>

    <div class="card__body">
      <slot></slot>
    </div>

    <div class="card__footer">
      <slot name="footer">
        <span class="muted">Приятного дня ☕</span>
      </slot>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #ffffff;
  border: 1px solid #ece2d5;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(111, 78, 55, 0.08);
  display: flex;
  flex-direction: column;
  height: 100%;
}

.card__header {
  padding: 12px 16px;
  background: #f3ebe0;
  font-weight: 700;
  color: #4a3427;
}

.card__body {
  padding: 16px;
  color: #6b5647;
  flex: 1;
}

.card__footer {
  padding: 12px 16px;
  border-top: 1px solid #f0e7db;
}

.muted {
  color: #a3907f;
  font-size: 14px;
}
</style>
